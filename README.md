<h1 align="center">📦 SmartStock</h1>
<p align="center">
  <b>Run your whole business from one simple, smart system.</b><br/>
  Digitizing how business owners and their staff manage stock, sales and people.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white" alt="Resend"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/Built%20for-Small%20%26%20Growing%20Businesses-3ECF8E?style=for-the-badge" alt="Built for businesses"/>
</p>

---

## 👋 About SmartStock

**SmartStock** is a business management platform that helps **business owners and their staff** manage their business easily, by moving everyday work from paper, notebooks and scattered spreadsheets into one secure digital system.

We believe every business, from a small shop to a growing company, deserves professional tools that are simple to learn, fast to use and affordable to run.

* 🏪 **Made for business owners:** see your stock, sales and team clearly, from anywhere
* 👥 **Made for staff:** simple daily tools, with access matched to each person's role
* 🔐 **Secure by design:** every business has its own server and its own data
* 🚀 **Easy digitization:** start small, go digital step by step, without the headache

---

## 🎯 Our Mission

> **Make business management easy for everyone.**
> Replace guesswork and paperwork with clear, reliable, real-time information.

---

## ✨ What SmartStock helps you do

| | Capability | What it means for you |
|---|---|---|
| 📦 | **Stock management** | Know what you have, what is running low and what needs reordering |
| 🧾 | **Sales tracking** | Record sales quickly and review how the business is performing |
| 👥 | **Staff and roles** | Invite your team and control who can see and do what |
| 📊 | **Clear overview** | Understand your business at a glance, without complicated reports |
| 📧 | **Email notifications** | Invitations, welcome messages, passcodes and security alerts |
| 🔐 | **Secure access** | Protected logins, passcodes and password reset flows |

---

## 🏗️ How the platform fits together

```
 Business owner / Staff
      │  uses SmartStock in the browser
      ▼
 CLIENT SERVER  (one SmartStock Server per business)
      │  keeps that business's users and data
      │  asks the gateway to send emails
      ▼
 EMAIL GATEWAY  (central, secure)
      │  verifies the client, builds the email, sends it
      ▼
   RESEND ───► the user's inbox
```

* 🏢 **One server per business:** each client's data stays separate and safe
* 📨 **One central Email Gateway:** the email provider key lives in a single place, so client projects never hold secrets
* 🎨 **Consistent branding:** emails come from "SmartStock", with the business name shown inside the message

---

## 🧰 Repositories

| Project | Description |
|---|---|
| 📧 **[Email Gateway](https://github.com/smartstockteam)** | One secure email API for every SmartStock client server (FastAPI + Resend) |
| 🖥️ **SmartStock Server** | The per-business backend: users, stock, sales and data |
| 🌐 **SmartStock Web App** | The interface used by owners and staff |

> 🔧 *More projects will be added here as the platform grows.*

---

## 🛡️ Security and trust

* 🔑 Two-part client credentials (client id + API key), with keys stored **hashed**
* 🔗 Link restrictions per client, so a stolen key cannot be used for phishing
* 🛡️ Validated input and HTML escaping on every email
* 🚫 No "send any HTML" endpoint, only approved templates
* ⛔ Any client can be disabled or given a new key in seconds

---

## 🛠️ Tech we work with

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Uvicorn-499848?style=flat-square&logo=gunicorn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
</p>

---

## 🌍 Who SmartStock is for

* 🛒 Shops and retail businesses
* 🏬 Wholesalers and distributors
* 🍽️ Restaurants, cafés and small hospitality businesses
* 🏢 Any growing business that wants to stop managing on paper

---

## 🤝 Get in touch

Want SmartStock for your business, or want to work with us?

* 📬 Email: **your-email@example.com**
* 🌐 Website: **https://your-website.com**
* 💼 LinkedIn: **https://linkedin.com/company/your-page**

---

<p align="center">
  <b>SmartStock</b>: smart tools for smarter businesses. 📦✨
</p>
