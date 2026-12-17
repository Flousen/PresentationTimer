# SeminarTimer

A minimal countdown timer for seminars and presentations. It renders as a slim always-on-top progress bar across **all connected monitors** and can be controlled locally (buttons in the bar) or remotely from any phone or browser on the same network.


The bar is green while time remains. Once the time is up it stays full and the color fades gradually from green to red over a configurable overtime window.

---

## Requirements

```bash
pip install flask screeninfo requests
```

---

## Usage

### 1 — Timer only (local control)

```bash
python3 timerbar.py --duration-seconds 600
```

A 25 px bar appears at the top of every monitor. Use the three buttons on the left:

| Button | Action |
|--------|--------|
| ▶ / ⏸ | Start / Pause |
| ↺      | Reset to full duration |
| ✕      | Quit |

### 2 — Timer + remote control

Run the Flask server on the presenter machine (or any reachable host):

```bash
python3 server.py --host 0.0.0.0 --port 5000
```

Then start the timer and point it at the server:

```bash
python3 timerbar.py --duration-seconds 600 --server-url http://<host>:5000
```

Open `http://<host>:5000/` on any device on the network to get a mobile-friendly control page with **START / PAUSE** and **RESET** buttons.

> **Security note:** The server has no built-in TLS or authentication. For anything beyond a trusted local network, run it behind nginx to handle HTTPS and access control (see [Running behind nginx](#running-behind-nginx-https--basic-auth)).

---

## Options

### `timerbar.py`

| Flag | Default | Description |
|------|---------|-------------|
| `--duration-seconds` | `600` | Countdown duration in seconds |
| `--server-url` | _(none)_ | Base URL of the control server; enables remote polling |
| `--start-fade` | `15` | Seconds into overtime when color transition begins |
| `--end-fade` | `45` | Seconds into overtime when color transition ends (full red) |

### `server.py`

| Flag | Default | Description |
|------|---------|-------------|
| `--host` | `0.0.0.0` | Interface to bind to |
| `--port` | `5000` | Port to listen on |

---

## Running behind nginx (HTTPS + basic auth)

For use outside a trusted local network, run the Flask server bound to localhost and put [nginx](https://nginx.org/) in front of it to handle TLS and password protection.

### 1 — Install nginx, certbot and the htpasswd tool

```bash
sudo apt install nginx certbot python3-certbot-nginx apache2-utils
```

### 2 — Create a password file

```bash
sudo htpasswd -c /etc/nginx/.htpasswd-timer <username>
```

(Omit `-c` when adding further users to an existing file.)

### 3 — nginx site config

Create `/etc/nginx/sites-available/timer`:

```nginx
server {
    listen 80;
    server_name timer.example.com;

    location / {
        auth_basic           "Timer Remote";
        auth_basic_user_file /etc/nginx/.htpasswd-timer;

        proxy_pass         http://127.0.0.1:5000;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

Enable the site and reload nginx:

```bash
sudo ln -s /etc/nginx/sites-available/timer /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 4 — Obtain a TLS certificate

```bash
sudo certbot --nginx -d timer.example.com
```

Certbot obtains a Let's Encrypt certificate, adds the `listen 443 ssl` block to the site config, sets up the HTTP → HTTPS redirect and installs a renewal timer.

### 5 — Start the server and the timer

```bash
python3 server.py --host 127.0.0.1 --port 5000   # bind only to localhost
python3 timerbar.py --duration-seconds 600 --server-url https://<username>:<password>@timer.example.com
```

The timer polls `/status` through nginx as well, so it needs the basic-auth credentials; `requests` picks them up from the URL. The mobile control page is available at `https://timer.example.com/` (password-protected).

---

## How it works

- `timerbar.py` opens a borderless, always-on-top tkinter window at the top of each monitor detected by `screeninfo`.
- When `--server-url` is provided, a background thread polls `GET /status` every 500 ms. The server resets `last_command` to `null` after each read so commands are only applied once.
- `server.py` is a tiny Flask app that exposes `/toggle` and `/reset` (POST from the web page) and `/status` (GET for the timer to poll).

