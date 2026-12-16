# ⚙️ Video Platform Backend (Node.js + MongoDB)

> Backend for a YouTube-style video platform, built while following the **"Chai aur Code" backend with JavaScript** series.

**Status:** Learning project (2023) · [Data model diagram](https://app.eraser.io/workspace/YtPqZ1VogxGy1jzIDkzj?origin=share)

## ✨ What's covered

- Express app setup with CORS and cookie parsing
- MongoDB connection with Mongoose
- **User** and **Video** models, with aggregate pagination for videos
- Password hashing (`bcrypt`) and **JWT** access tokens
- Reusable utilities: async handler, API error and API response classes
- Prettier code formatting

## 🛠️ Tech stack

Node.js · Express · MongoDB · Mongoose · JWT · bcrypt

## ▶️ Run locally

```bash
git clone https://github.com/satyendraprajapati/backend_Satyendra.git
cd backend_Satyendra
npm install
# create a .env file with your own PORT, MONGODB_URI and token secrets
npm run dev
```

## 📁 Structure

```text
src/
├── app.js           # Express app and middleware
├── index.js         # entry point: connect DB, start server
├── constant.js
├── dbConnection/    # MongoDB connection
├── model/           # user and video models
└── utils/           # helpers
```

---

**Author:** [Satyendra Prajapati](https://github.com/satyendraprajapati)
