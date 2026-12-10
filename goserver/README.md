# goserver

Chi-based HTTP agent that runs on each VPN node. Module path: `github.com/LevanPro/server`.

See the [root README](../README.md) for topology and call direction (`vpnpro_main` → this agent on `:8080`).

## Runtime

- Entry: `cmd/server` → `http.ListenAndServe` on `http_server.address` (YAML default `:8080`).
- Config: set env **`CONFIG_PATH`** to a YAML file. Empty or missing file is a fatal startup error. Compose mounts host `prod.yml` as `/app/default.yml` and sets `CONFIG_PATH=/app/default.yml`.
- cleanenv **requires** `env`, `storage_path`, and `auth_password`. `http_server.address` uses `env-default:":8080"`, so omitting it still listens on `:8080`.
- `logfile_path` is on the struct, but the tag is misspelled `evn-required`, so a missing key does not fail load. Nothing in `cmd/server` reads that field. Logs are JSON on **stdout**.
- Sample committed file: `config/default.yml` (dev sample only — never use its secrets in production).
- Image: `Dockerfile` is `golang:1.24` then Alpine with `openssl` (password hashing shells out to `openssl passwd -1`). Root compose does **not** build it; it runs `lmobify/goserver:latest`.
- `internal/services/*_test.go` are empty packages.

## Auth middleware

- Header: `Authorization: Bearer <token>`.
- Token must equal YAML **`auth_password`**.
- Applied to **every** route (including `/api/v1/version`).
- **Quirk:** failures return **HTTP 400** (not 401/403), body `{"error":"<text>"}`.
- Missing header: `auth token is not provided`. Not exactly `Bearer <token>`: `token is not valid`. Mismatch: `provided token is not valid`, and the middleware logs the **provided** token string.
- `serverErrorResponse` is always HTTP 500 with `the server encountered a problem and could not process your request`. The underlying error is logged, not returned.

## Routes (`master`)

| Method | Path | Purpose | Risk |
| -- | -- | -- | -- |
| GET | `/api/v1/users` | Read usernames from `{storage_path}/ppp/chap-secrets`; attach PSK from `{storage_path}/ipsec.secrets` | Medium |
| POST | `/api/v1/users` | JSON array of users; generate passwords; append chap-secrets + `{storage_path}/ipsec.d/passwd` | High |
| POST | `/api/v1/restart/container` | Docker restart of hard-coded container `ipsec-mobify-server` | High |
| POST | `/api/v1/restart/service` | Privileged docker exec: `ipsec restart` in that container | High |
| POST | `/api/v1/exec` | Body `{"container","command"}` — arbitrary docker exec | **Critical** |
| GET | `/api/v1/version` | `{"data":{"version":1}}` | Low |
| GET | `/api/v1/openvpn/profiles` | List `/root/*.ovpn`; `?include_content=true` includes file bodies | High |
| POST | `/api/v1/openvpn/profiles` | Body `{"client_name"}` → `bash /root/openvpn.sh --addclient …` | High |
| DELETE | `/api/v1/openvpn/profiles` | Body `{"client_name"}` → `--revoke` + delete `.ovpn` (blocks deleting default `client`) | High |

### Not in this tree

No UDP `:8081` service, no `/api/v1/bandwidth/*` handlers, and no user-delete route. Sibling / `lmobify/goserver:bw-*` images may differ — see [root README](../README.md).

## Call shapes

`models.User` has no `json` tags and no `omitempty`. Marshal uses `Username`, `Password`, `PasswordHashed`, `PSKSecret`. Unmarshal matches those names case-insensitively, so an inbound `"username"` is accepted. Empty strings are present in responses.

### `GET /api/v1/users`

`{"data":[...]}`. Each object has `Username` and `PSKSecret`. `Password` and `PasswordHashed` are empty. The chap-secrets password is not returned. Lines whose trim starts with `#` are skipped. PSK is the first `PSK "<value>"` in `{storage_path}/ipsec.secrets`. Any `ReadFile` error (open, a shared lock that still fails after 3 tries 100ms apart, or no PSK match) is the generic HTTP 500.

### `POST /api/v1/users`

Body is a JSON array. A caller may send only the name:

```json
[{"Username":"alice"}]
```

The server sets a 20-character password from `math/rand` (ambiguous characters omitted) and an `openssl passwd -1` hash. Success uses the key **`users`**, not `data`, and includes plaintext `Password`, `PasswordHashed`, and `PSKSecret`.

HTTP 400 before any write:

| Condition | `error` |
| -- | -- |
| Body is not a JSON array of users | `invalid request body` |
| Empty username | `user username is not provided` |
| Name already in chap-secrets | `user with that username already exists <name>` |
| `ReadFile` failed (open, lock, or no PSK) | `error reading existing users` |

Writes, in order: append `"<user>" l2tpd "<password>" *` to chap-secrets, then `<user>:<hash>:xauth-psk` to `ipsec.d/passwd`. If the passwd append fails, the chap-secrets line is already there and a retry hits the duplicate check. The PSK file is not rewritten. **This handler does not restart IPsec.** A new user is not live for authentication until something restarts the daemon (`POST /api/v1/restart/service` or the container restart).

### Restart and exec

Both restart handlers pin Docker API version **1.47** (`WithVersion`). `/api/v1/exec` negotiates the API version instead. A daemon that rejects 1.47 fails the restart routes with the generic HTTP 500.

| Route | Success body | What HTTP 200 means |
| -- | -- | -- |
| `POST /api/v1/restart/container` | `{"message":"success restarting container"}` | `ContainerRestart` of `ipsec-mobify-server` returned. Stop timeout is 5 seconds. |
| `POST /api/v1/restart/service` | `{"message":"success restarting service"}` | A **privileged** exec of `ipsec restart` was attached. The handler does not read output, wait for exit, or check the exit code. |
| `POST /api/v1/exec` | `{"data":"<stdout>"}` | Stdout was copied from the attach stream. **Stderr is discarded** and the exit code is not checked. The exec is not privileged. No container or argv allowlist. Bad JSON is HTTP 400 `bad request`. |

### OpenVPN

`client_name` is 1–64 characters from ASCII letters, digits, `-`, and `_`.

`POST` body is `{"client_name":"alice"}`. The helper is a new privileged `ubuntu:latest` container (60s timeout, `PidMode=host`, binds `/root` and `/etc/openvpn`) running `bash /root/openvpn.sh --addclient <name>`. The handler then sleeps 1 second and `os.Stat`s `/root/<name>.ovpn` **inside the goserver process**. Missing file → HTTP 500 `profile creation failed: file not found`. Success includes `message`, `profile` (content always), and `output`.

`DELETE` uses the same JSON body, not a path parameter. `client_name` `client` → HTTP 400 `cannot delete default 'client' profile`. Revoke (`--revoke`) runs before `os.Remove`.

`GET` returns `{"data":{"profiles":[...],"count":N}}`. Only the query value `include_content=true` adds file text.

Stock compose does not mount `/root` into `goserver`. See [`docs/DEPLOY.md`](../docs/DEPLOY.md).

## Side effects

| Area | Behavior |
| -- | -- |
| Credential files | Read/append under `storage_path` (`ppp/chap-secrets`, `ipsec.d/passwd`, read-only use of `ipsec.secrets` for PSK) |
| Password hashing | Host/container `openssl passwd -1` for IPsec passwd entries |
| Docker | Engine API via env/socket; hard-coded container name `ipsec-mobify-server` for restart paths |
| OpenVPN helpers | Creates privileged `ubuntu:latest` with binds `/root:/root`, `/etc/openvpn:/etc/openvpn`, `PidMode=host`, then runs `/root/openvpn.sh` |
| OpenVPN file IO | `os.Stat` / `ReadFile` / `Remove` / `Glob` against `/root` **inside the goserver process** |

Compose binds chap-secrets / passwd / secrets under `/etc/...`. Production `storage_path` must match those mounts (typically `/etc` in host `prod.yml`).

OpenVPN: root compose does not mount `/root` into `goserver`, so host profile create/list/delete can fail or see the wrong filesystem when the agent runs as a container. Details: [`docs/DEPLOY.md`](../docs/DEPLOY.md).

## Propose-only hardenings

Documentation only — not implemented here:

1. **Remove or gate `/api/v1/exec`** (allowlist container + argv, or delete from production builds).
2. **Harden auth:** return 401 on failure; never log Bearer material; rotate `auth_password` via a secret store; prefer mTLS or IP allowlist from `vpnpro_main`.
3. **TLS / network:** do not expose plain `:8080` on the public internet; terminate TLS at a proxy or private management network.
4. **Docker socket:** replace raw `docker.sock` with a restricted socket proxy where possible.
5. **OpenVPN path:** run helpers without privileged ephemeral containers, or mount the needed host paths deliberately and document them in compose.
