# 🌐 Community Cloud E-Learning Platform

A secure, community cloud–based e-learning platform built with **FastAPI**, **SQLite**, and **WebSocket**.  
It enables students and instructors to interact in real time with **JWT authentication** and **HTTPS** security.

## ✨ Features
- Secure login & registration system  
- Real-time chat using WebSockets  
- Role-based user control  
- Deployed with Docker  
- CI/CD with GitHub Actions  

## 🛠️ Installation
```bash
git clone https://github.com/<your-username>/community-cloud-elearning-platform.git
cd community-cloud-elearning-platform
pip install -r requirements.txt
uvicorn main:app --reload
