<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3500&pause=900&color=3B82F6&center=true&vCenter=true&width=760&height=80&lines=Email+OTP+Verification+System;Verify+users+with+one-time+passcodes;Node.js+%2B+Express+%2B+MongoDB" alt="Email OTP Verification System" />

### 🔐 A one-time-passcode email verification service

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=black)
![Nodemailer](https://img.shields.io/badge/Nodemailer-29B6F6?style=for-the-badge&logo=minutemailer&logoColor=white)

<a href="https://leetcode-yw2q.onrender.com/">
  <img src="https://img.shields.io/badge/Live_Demo-Render-3B82F6?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo" />
</a>

</div>

---

## 🧭 Overview

This is an **email OTP (one-time passcode) verification system** built with Node.js and Express. A user submits their email, receives a randomly generated passcode by email, and confirms their identity by entering it back. Verified users are stored in MongoDB, and scheduled jobs handle background tasks like cleanup.

## ✨ Features

- 📧 **Email OTP delivery** — sends a one-time passcode via Nodemailer (Gmail SMTP)
- ✅ **OTP verification** — confirm identity by entering the received code
- 👤 **User records** — verified users persisted in MongoDB
- 🗑️ **Account deletion** — users can remove their data
- ⏰ **Scheduled jobs** — background tasks powered by `node-cron`
- 🖥️ **Server-rendered UI** — clean EJS templates

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| Runtime | Node.js |
| Server | Express |
| Database | MongoDB, Mongoose |
| Views | EJS, ejs-mate |
| Email | Nodemailer |
| Scheduling | node-cron |

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm
- A MongoDB database (local or Atlas)
- A Gmail account with an **app password** for SMTP

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Keshavkumar04/leetcode.git
cd leetcode

# 2. Install dependencies
npm install

# 3. Configure environment variables (see below)

# 4. Start the server
npm start
```

The app runs on [http://localhost:3000](http://localhost:3000) by default.

### Environment Variables

> ⚠️ **Security note:** never hardcode database URLs or email passwords in source code. Move them into a `.env` file (and add `.env` to `.gitignore`). If credentials were ever committed, **rotate them immediately**.

Create a `.env` file in the project root:

```env
MONGO_URI="mongodb+srv://..."
EMAIL_USER="your-email@gmail.com"
EMAIL_PASS="your-gmail-app-password"
PORT=3000
```

## 📁 Project Structure

```
leetcode/
├── app.js          # Express app, routes, OTP & mail logic
├── models/
│   └── users.js    # Mongoose user schema
├── views/          # EJS templates: contact, otp, verified, delete
└── public/         # CSS & client-side JS
```

<div align="center">

---

Built with 💙 by [**Keshav Kumar**](https://github.com/Keshavkumar04)

</div>
