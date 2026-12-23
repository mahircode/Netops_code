# SDWAN Lab-as-a-Service

A web portal for NOC engineers (Tata Communications). People sign in with a company email, open a lab (Versa SD-WAN, FortiGate SD-WAN, Cisco routing), launch a real SSH terminal to a lab device inside the browser, save their sessions (terminal log and device config), and read step-by-step lab guides. Admins manage users and live sessions.

- **Frontend:** plain HTML, CSS and JavaScript (no build step). Apple-store inspired light design. Terminal by xterm.js.
- **Backend:** Python 3.12, FastAPI, SQLAlchemy, asyncssh. Cookie-based sign-in, email verification, admin role.
- **Database:** PostgreSQL (Docker) or SQLite (running from source).
- **Run it:** locally in VS Code, or with Docker Compose on AWS, Azure or Google Cloud.

```
sdwan/
├── backend/                 FastAPI application
│   ├── app/                 main.py (API + terminal), config.py, models.py, security.py, labs.json
│   ├── tools/               ssh_probe.py (diagnose a device), fake_device.py (practice device)
│   ├── tests/smoke_test.py  automatic tests
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/                web interface, served as static files
│   ├── index.html, css/styles.css, js/app.js
│   ├── vendor/              xterm.js (bundled, no internet needed)
│   ├── assets/              logo, icon
│   ├── Caddyfile            web server + proxy to the backend (used in Docker)
│   └── Dockerfile
├── docs/                    API.md, DEPLOYMENT.md, WIREGUARD.md, postman/
├── scripts/backup.sh        database backup
├── docker-compose.yml       PostgreSQL + backend + frontend
├── docker-compose.lite.yml  budget variant with SQLite
├── .env.example             every setting, documented
└── .vscode/                 debug and task shortcuts for VS Code
```

## 1. Quickest start: Docker (everything together)
Needs Docker Desktop (Windows, macOS) or Docker Engine (Linux).
```bash
cp .env.example .env        # Windows: copy .env.example .env
# edit .env: set SECRET_KEY and POSTGRES_PASSWORD (letters and numbers only)
docker compose up -d --build
```
Open http://localhost (set `BASE_URL=http://localhost` in `.env` for this mode). `docker compose logs -f backend` shows the backend log, including verification links while email is not configured. `docker compose down` stops everything and keeps your data.

## 2. Run in Visual Studio Code (without Docker)
**What you need:** [VS Code](https://code.visualstudio.com/), [Python 3.11 or newer](https://www.python.org/downloads/) (on Windows tick "Add python.exe to PATH"), and optionally Docker Desktop. Install VS Code's Python extension when it offers (the folder recommends the right ones).

**Step 1: Open the project.** Unzip or clone it. In VS Code choose *File → Open Folder* and pick the `sdwan` folder.

**Step 2: Install the dependencies.** Open a terminal (*Terminal → New Terminal*):

| Windows (PowerShell) | macOS / Linux |
|---|---|
| `cd backend` | `cd backend` |
| `py -3 -m venv .venv` | `python3 -m venv .venv` |
| `.\.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |
| `pip install -r requirements.txt` | `pip install -r requirements.txt` |

If PowerShell refuses to run the activate script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and retry. Then press `Ctrl+Shift+P`, choose **Python: Select Interpreter**, and pick the one inside `backend/.venv`.

**Step 3: Configure the settings.** In the project root copy `.env.example` to `.env` (VS Code: right-click it in the Explorer, Copy, Paste, rename). Edit these:
- `SECRET_KEY`: any long random text (at least 32 characters). Generate one with `python -c "import secrets;print(secrets.token_urlsafe(48))"`.
- `ALLOWED_EMAILS` / `ADMIN_EMAILS`: your own email address, so you can register and be an admin.
- Leave `DATABASE_URL=sqlite:///./sdwan.db` and `SMTP_HOST` empty for now.

**Step 4: Start the live website in VS Code.** Press **F5** and choose **SDWAN: live website (auto-reload)**. VS Code starts the backend, opens **http://localhost:8000** in your browser, and restarts the backend when Python or frontend files change. Refresh the browser to see frontend edits. You can also run `uvicorn app.main:app --reload` from the `backend` terminal. There is no separate frontend build: the backend serves the files in `frontend/`. (In Docker, the frontend runs as its own container.)

**Step 5: Database.** Nothing to install: a SQLite file `backend/sdwan.db` is created on first start. To use PostgreSQL locally instead, start one and point `DATABASE_URL` at it:
```bash
docker run --name sdwan-db -e POSTGRES_USER=sdwan -e POSTGRES_PASSWORD=devpass123 -e POSTGRES_DB=sdwan -p 5432:5432 -d postgres:16-alpine
# in .env:
DATABASE_URL=postgresql+psycopg://sdwan:devpass123@localhost:5432/sdwan
```
The tables are created automatically at startup.

**Step 6: Create your account.** Open http://localhost:8000, choose Register, and use an approved email. With no email server configured, the backend terminal prints a line `Verification link for ...: http://...`. Open that link, then sign in. If you used an address from `ADMIN_EMAILS` you are an admin and see the Admin menu.

**Step 7: Try the terminal without real lab equipment.** Start the practice device in a second terminal (or press F5 and choose **SDWAN: practice device**):
```bash
cd backend
python tools/fake_device.py
```
Add these lines to `.env`, then restart the backend:
```
LABS_FILE=app/labs.demo.json
DEMO_SSH_USER=lab
DEMO_SSH_PASS=labpass
```
Open the "Practice Lab", choose **Launch CLI**, type `help`, `show version` or `show running-config`, choose **Save session**, and look in **History**. To use real devices, set the device logins in `.env` and put their IP addresses in `backend/app/labs.json` (the server must be able to reach them).

## 3. Testing
- **Automatic tests:** `python backend/tests/smoke_test.py` (or F5 → *SDWAN: automatic tests*). It checks sign-up rules, verification, login, the terminal, saving, history, limits and every admin action, using a simulated device.
- **API by hand:** Swagger at http://localhost:8000/docs, the Postman collection in `docs/postman/`, or curl. See `docs/API.md` for every endpoint and a Postman walkthrough.
- **Health:** http://localhost:8000/api/health should answer `{"status":"ok",...}`.

## 4. Troubleshooting
| Problem | What to do |
|---|---|
| `python` or `py` not found | Reinstall Python and tick "Add to PATH", then open a new terminal |
| PowerShell blocks `Activate.ps1` | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `ModuleNotFoundError` | The virtual environment is not active or the wrong interpreter is selected. Activate `.venv`, run `pip install -r requirements.txt` again |
| `RuntimeError: Set SECRET_KEY...` | `.env` is missing in the project root, or `SECRET_KEY` is shorter than 32 characters |
| Port 8000 already in use | Stop the other program, or start with `--port 8001` and update `BASE_URL` |
| Register says "Use an approved company email address" | Add the address to `ALLOWED_EMAILS` (or its domain to `ALLOWED_DOMAINS`) in `.env`, then restart |
| No verification email arrives | Without `SMTP_HOST` the link is printed in the backend log. As an admin you can click **Verify email** in Admin |
| Terminal says it cannot connect or shows "Sign in required" right away | `BASE_URL` must be exactly the address in the browser bar (including `http://localhost:8000`). Restart after changing it |
| Terminal: "Lab credentials are not configured" | Set the `*_SSH_USER` and `*_SSH_PASS` values for that lab in `.env` |
| Terminal: "Could not connect: ..." | The message gives the reason: no network path (firewall, tunnel), wrong login, or an old device needing `ssh_options` (see section 6) |
| Terminal blank | See the device settings table in section 6 and run `tools/ssh_probe.py` |
| `docker compose` complains about `POSTGRES_PASSWORD` | Set it in `.env` |
| Backend cannot reach the database in Docker | `docker compose ps` (the db must be healthy) and `docker compose logs db`. Use only letters and numbers in the password: other characters break the connection address |
| Changes to `frontend/` do not show | Hard refresh (Ctrl+F5). In Docker, rebuild: `docker compose up -d --build` |
| Browser shows 502 in Docker | The backend is still starting or crashed: `docker compose logs backend` |

## 5. Configuration
All settings are environment variables, documented line by line in `.env.example`. Real environment variables override `.env`.

Key behaviours: sign-up only for approved emails with mandatory email verification; passwords stored as bcrypt hashes; 5 failed logins lock that email and address for 15 minutes; cookie is HttpOnly and valid for 8 hours; terminals auto-disconnect after `IDLE_MINUTES` (60); at most `MAX_SESSIONS` (50) live terminals and `MAX_SESSIONS_PER_USER` (3) each; saved sessions deleted after `RETENTION_DAYS` (30).

## 6. Lab devices: `backend/app/labs.json`
Each lab has `id`, `name`, `guide` (title and steps) and `nodes`. Each node:

| Key | Meaning |
|---|---|
| `name`, `host`, `port` | Label, IP address, SSH port (default 22) |
| `type` | `cli` (default) or `desktop` (shown, screenshots not built) |
| `row` | Position in the topology picture (0 is the top row) |
| `user_env`, `pass_env` | Names of the `.env` variables holding this device's login |
| `snapshot_cmds` | Commands typed to capture the config when a user clicks Save session |
| `snapshot_mode` | `auto` (default: interactive shell first, then one-shot command), `shell`, or `exec` |
| `snapshot_quiet` | Seconds of silence that mean "output finished" (default 3) |
| `term_type` | Terminal type to request (default `xterm-256color`; try `xterm` or `vt100`) |
| `line_ending` | Replace the Enter key with `"\r"`, `"\n"` or `"\r\n"` if a device needs it |
| `init_send` | Text typed automatically after login, e.g. `"\r"` or `"cli\r"` |
| `keepalive` | `false` if a device drops the connection after about 30 seconds |
| `ssh_options` | Extra algorithms for old devices, e.g. `{"kex_algs": ["diffie-hellman-group14-sha1"]}` |

**A device shows no output or the wrong output?** Run the probe from the machine running the backend. It tries several terminal types and line endings and prints what the device sends back:
```bash
python backend/tools/ssh_probe.py <device-ip> --user <login> --cmd "show version"
# in Docker:  docker compose exec backend python tools/ssh_probe.py <device-ip> --user <login>
```
| What you see | Try |
|---|---|
| "No matching key exchange" error | `ssh_options` with the older algorithms the error names |
| Blank screen, no prompt | `"init_send": "\r"`; for a Versa device that opens a Linux shell, `"init_send": "cli\r"` |
| Prompt appears but Enter does nothing | `"line_ending": "\n"` or `"\r\n"` |
| Works only with another terminal type | set `term_type` to it |
| Session drops after about 30 seconds | `"keepalive": false` |
| Terminal works but the saved config is empty | check `snapshot_cmds` by hand, or set `snapshot_mode` to `exec` or `shell` |

Set `SSH_DEBUG=true` to log the first bytes each device sends (never what users type). The Versa and FortiGate `snapshot_cmds` are best guesses and need confirming on your devices.

## 7. Email
- **Real email:** set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`. For AWS SES: SMTP credentials plus a verified sender (new SES accounts only send to verified recipients until you request production access). Any SMTP service works.
- **No email:** the link is printed in the backend log, and admins can verify users by hand.

## 8. Deploying to the cloud
See **`docs/DEPLOYMENT.md`** (AWS, Azure, Google Cloud, production settings, security checklist) and **`docs/WIREGUARD.md`** (private tunnel from the cloud to your office lab network).

## 9. Not built yet
VMware power on/off and desktop screenshots (the buttons are shown disabled), a separate virtual device per user on shared devices, 2FA, database migrations (tables are created at startup), and automatic failover (one server).
