<h1 align="center">📧 SmartStock Email Gateway</h1>

<p align="center">
  <b>One secure email API for every SmartStock client server.</b><br/>
  Provider keys stay here. Client servers never touch them.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white" alt="Resend"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/Uvicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white" alt="Uvicorn"/>
  <img src="https://img.shields.io/badge/Tests-15%20passing-3ECF8E?style=for-the-badge&logo=pytest&logoColor=white" alt="Tests"/>
</p>

---

## 👋 About

**SmartStock Email Gateway** is a small central service that sends all email for the
SmartStock platform. Client servers (one per business) **never send email themselves and
never hold an email provider key**. They call this gateway, which checks who they are, builds
the email from its own templates, and sends it through [Resend](https://resend.com).

* 🔐 **Your Resend key lives in one place only**, safe even when other developers work on client projects
* 🎨 **One place to change** sender addresses, templates and the logo for every client
* 🏢 **Every client is identified**, limited, and can be disabled or given a new key in seconds
* 👀 **Inbox shows "SmartStock"**; the business name appears only **inside** the email

---

## 🏗️ How it works

```
 User's browser
      │  invite user / request passcode
      ▼
 CLIENT SERVER  (a business's SmartStock Server)
      │  sends data only: name, passcode, link
      │  + X-Client-Id + X-Api-Key
      ▼
 EMAIL GATEWAY  (this repo)
      │  1. checks both credentials
      │  2. validates data, links and limits
      │  3. builds the email, adds the business name
      │  4. sends with the Resend key
      ▼
   RESEND ───► inbox
      ▲
      └── {success, message_id} returned to the client
```

| | Client server | Email Gateway |
|---|---|---|
| Resend key | ❌ No | ✅ Yes |
| Email templates and logo | ❌ No | ✅ Yes |
| Sender addresses | ❌ No | ✅ Yes |
| Business name | ❌ No | ✅ Yes (`clients.json`) |
| Client id and key | Plain, in its `.env` | Only the **hash** |
| Users and database | ✅ Yes | ❌ No |

---

## ✨ Features

* 🔑 **Two-part client credentials** (`client id` + `API key`), keys stored hashed, compared in constant time
* 📨 **6 ready templates:** invitation, welcome, passcode, login alert, password changed, password reset
* 🎨 **Google-style design** with the SmartStock logo, centered card and pill button
* 🔗 **Link restrictions per client**, so a stolen key cannot send phishing links
* 🛡️ **Validated input**, HTML escaping, and no "send any HTML" endpoint
* 🚦 **Rate limits** per client (minute and day), per recipient, and for failed logins per IP
* 🧾 **Audit log** with masked recipients; passcodes and links are never logged
* 🔁 **Safe retries** with `Idempotency-Key`, so users never get a double email
* 🔌 **Provider layer**, so Resend can be swapped for another service later
* 🙈 **`/docs` hidden in production**

---

## 🚀 Quick start

```bash
git clone https://github.com/<your-username>/smartstock-email-gateway.git
cd smartstock-email-gateway

python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env              # then add your RESEND_API_KEY
python Main.py                    # http://localhost:8090
```

Check it works: open <http://localhost:8090/health>, which should return `{"status": "ok"}`.
In development, the interactive API docs are at <http://localhost:8090/docs>.

### Resend setup

1. Create an account at [resend.com](https://resend.com) → **Domains** → add `smartstock.rw`
2. Add the DNS records Resend shows (SPF, DKIM) and wait for **Verified**
3. **API Keys** → create a key with *Sending access* for that domain → put it in `RESEND_API_KEY`

---

## 🏢 Register a client server

Every client proves itself with **two values**. They must match a record in `Config/clients.json`.

```bash
python manage_clients.py add "RVHLTD" --hosts rvhltd.com   # create client, prints id + key ONCE
python manage_clients.py list                              # show clients
python manage_clients.py rotate rvhltd                     # new key, old one stops working
python manage_clients.py disable rvhltd                    # block instantly
python manage_clients.py enable rvhltd
```

Put the printed values in the **client server's** `.env`:

```env
EMAIL_GATEWAY_URL=https://your-gateway-address
EMAIL_CLIENT_ID=rvhltd
EMAIL_API_KEY=ssk_xxxxxxxxxxxxxxxx
```

* The key is shown **once**. Only its SHA-256 hash is stored.
* `clients.json` reloads automatically when it changes, with no restart.
* `--hosts` limits the domains allowed inside email links. `--ips` limits which servers can call the gateway.

---

## 📮 API

All requests need the headers `X-Client-Id` and `X-Api-Key`. Optional `Idempotency-Key` makes retries safe.

| Method | Path | Body |
|---|---|---|
| `GET` | `/v1/verify` | checks credentials, returns the business name |
| `POST` | `/v1/email/invitation` | `to_email, role, register_url, name?, branch_name?` |
| `POST` | `/v1/email/welcome` | `to_email, name, role?, login_url?` |
| `POST` | `/v1/email/passcode` | `to_email, name, passcode` (4-8 digits) |
| `POST` | `/v1/email/login-alert` | `to_email, name, login_time, ip_address, user_agent` |
| `POST` | `/v1/email/password-changed` | `to_email, name, change_time, ip_address?, user_agent?` |
| `POST` | `/v1/email/password-reset` | `to_email, name?, reset_url` |

Example:

```bash
curl -X POST http://localhost:8090/v1/email/invitation \
  -H "X-Client-Id: rvhltd" \
  -H "X-Api-Key: ssk_xxxxxxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"to_email":"user@example.com","role":"cashier","register_url":"https://app.rvhltd.com/register"}'
```

Success: `{"success": true, "message_id": "...", "business": "RVHLTD"}`

| Status | Meaning |
|---|---|
| `401` | wrong or missing credentials |
| `403` | IP not allowed for this client |
| `422` | invalid data, or link not allowed |
| `429` | rate limited (see `Retry-After`) |
| `502` | the email provider failed |
| `503` | the provider is not configured |

---

## 📬 Sender addresses

The sender name is always **SmartStock**. The address depends on the email type (all configurable in `.env`).

| Email | Sender |
|---|---|
| Invitation, welcome | `SmartStock <hello@smartstock.rw>` |
| Passcode, login alert, password changed, password reset | `SmartStock <security@smartstock.rw>` |

Preview every template in your browser:

```bash
python preview.py "RVHLTD"      # then open the files in preview/
```

---

## ⚙️ Configuration

| Variable | Purpose | Default |
|---|---|---|
| `RESEND_API_KEY` | Resend key (**required**) | - |
| `EMAIL_DOMAIN` | verified sending domain | `smartstock.rw` |
| `SENDER_<TYPE>` | sender per email type | `hello@` / `security@` |
| `REPLY_TO` | where replies go | `hello@smartstock.rw` |
| `PRODUCT_NAME` | name shown in the inbox | `SmartStock` |
| `LOGO_URL` | logo inside emails | `https://www.smartstock.rw/favicon.png` |
| `CLIENTS_FILE` | clients registry | `Config/clients.json` |
| `RATE_PER_MINUTE` | emails per minute, per client | `60` |
| `RATE_PER_RECIPIENT` | emails per recipient per window | `5` |
| `RATE_FAILED_AUTH_PER_MINUTE` | failed logins per IP | `20` |
| `TRUST_PROXY` | trust `X-Forwarded-For` behind a proxy | `false` |
| `ENV` | set `production` to hide `/docs` | `development` |
| `PORT` | server port | `8090` |

---

## 🔒 Security

* Credentials need **both** the id and the key; keys are stored as hashes only
* Unknown clients and wrong keys look identical (no way to guess valid ids)
* Links are limited to each client's own domains; control characters are stripped
* Failed-login lockout per IP; per-client daily limit
* `.env` is git-ignored. **Never commit it.**

> ⚠️ Rate-limit counters are kept in memory and reset on restart. Run **one** gateway instance,
> or move the counters to Redis if you scale out.

---

## 🗂️ Project structure

```
EmailGateway/
├── Main.py                 # FastAPI app
├── manage_clients.py       # add / list / rotate / disable clients
├── preview.py              # render templates to HTML files
├── Config/                 # settings + clients registry (clients.json)
├── Middleware/             # client authentication + rate limits
├── Routes/Email.py         # the email endpoints
├── Templates/Render.py     # email design and text
├── Providers/Resend.py     # Resend provider (swappable)
├── Utils/AuditLog.py       # masked audit log
└── tests/                  # 15 tests
```

---

## 🧪 Tests

```bash
pip install pytest pytest-asyncio
python -m pytest
```

---

<h3 align="left">🌐 Connect, Support & Work With Me:</h3>

<p align="left">
<a href="https://github.com/theodevrwanda" target="_blank"><img align="center" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
<a href="https://www.linkedin.com/in/theogene-iradukunda-88b07a381/" target="_blank"><img align="center" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://x.com/theo_dev_rw" target="_blank"><img align="center" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
<a href="mailto:theodevrwanda@gmail.com" target="_blank"><img align="center" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://wa.me/250792734752" target="_blank"><img align="center" src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/></a>
<a href="https://neoscratch.com" target="_blank"><img align="center" src="https://img.shields.io/badge/NEOSCRATCH-0047AB?style=for-the-badge&logo=firefox&logoColor=white" alt="NEOSCRATCH"/></a>
</p>

<p align="center">Built with ❤️ in Kigali, Rwanda 🇷🇼 by <b>Theogene Iradukunda</b> · Founder & CEO of <b>NEOSCRATCH</b></p>
