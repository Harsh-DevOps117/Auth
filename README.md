# 🔐 Node.js Authentication System (JWT + 2FA)

A **production-oriented authentication system** built with Node.js that implements **JWT-based authentication**, **email workflows**, and **TOTP-based two-factor authentication (2FA)**.  
The project focuses on **security correctness**, **clear trust boundaries**, and **real-world auth flows** rather than demo-level shortcuts.

---

## 🚀 Features

### Core Authentication
- User registration & login
- Password hashing with bcrypt
- Stateless authentication using **JWT**
- Access & refresh token support

### Email Workflows (Nodemailer)
- Email verification after signup
- Forgot password flow
- Secure password reset with time-bound tokens

### Two-Factor Authentication (2FA)
- TOTP-based 2FA using **otplib**
- QR code provisioning (Google Authenticator, Authy, etc.)
- Step-up authentication during login
- Enable / disable 2FA per user

### Security & Hardening
- Token expiration & rotation
- Rate limiting on auth endpoints
- Secure cookie / header-based token handling
- Environment-based configuration

---

## 🧱 Tech Stack

- **Backend:** Node.js, Express
- **Auth:** JWT
- **2FA:** otplib (TOTP)
- **Email:** Nodemailer
- **Database:** MongoDB (or any supported DB)
- **Security:** bcrypt, crypto

---

## 📐 System Design (High-Level)

