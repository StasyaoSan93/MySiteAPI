# 🛠️ ISAProgAPI — Go Site Data Management API

<p align="center">
  <b>A Go REST API for managing website blocks (headers, texts, images, links) with JWT authentication.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Go-00ADD8?style=flat&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-Gin-00ADD8?style=flat" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white" />
</p>

---

# 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Features](#-features)
- [API Endpoints](#-api-endpoints)
- [Tech Stack](#-tech-stack)
- [License](#-license)

---

# 📌 Project Overview

**ISAProgAPI** is a high-performance Go backend application designed to manage website data blocks.  

It allows you to:

- Authenticate users via JWT (HS256, 1-hour TTL)
- Retrieve site data and info page blocks
- Create new site data blocks (protected endpoint)
- Easily extend for new site content types

The API is suitable for **portfolio projects, small websites, and learning Go with PostgreSQL**.

---

# 🔍 Features

- 🔐 JWT Authentication (`Bearer` token, `HS256`, `bcrypt` password verification)
- 📄 Read & create site data blocks, read info page blocks
- 🗄️ Automatic database schema migration via GORM (`AutoMigrate`)
- 🌐 RESTful API endpoints with CORS support
- ⚡ Fast backend powered by Go and Gin

---

# 🧩 API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/token` | `POST` | No | Authenticate user (`username`, `password`) and receive JWT token |
| `/sitedata` | `GET` | No | Retrieve all site data |
| `/sitedata/:id` | `GET` | No | Retrieve site data by ID |
| `/infopagedata` | `GET` | No | Retrieve all data for info page |
| `/sitedata` | `POST` | Bearer JWT | Create a new site data block (`headertext`, `bodytext`, `imageurl`, `siteurl`) |

---

# 🧩 Tech Stack

- **Backend:** Go 1.26+
- **Framework:** Gin (`gin-gonic/gin`, `gin-contrib/cors`)
- **Database:** PostgreSQL, GORM (`gorm.io/gorm`, `gorm.io/driver/postgres`)
- **Authentication:** JWT (`golang-jwt/jwt/v5`), `golang.org/x/crypto/bcrypt`
- **Environment management:** `godotenv`

---

# ⚙️ Configuration

Copy `.env.example` to `.env` and fill in your values:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DBNAME
SECRET_KEY=your_secret_key
PORT=8000 # optional, defaults to 8000
```

Run locally:

```bash
go run main.go
```

---

# 📄 License
This project is provided for educational and archival purposes only.
- You may reuse the code for learning or personal non-commercial projects.
- Commercial use by third parties is not allowed.
- Credit to the author is appreciated when used or modified.