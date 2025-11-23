# 📸 Immich — Docker Compose Deployment

This repository contains a clean and minimal Docker Compose setup for running **Immich**, a self-hosted photo and video backup solution.

The setup includes:
- Immich server  
- PostgreSQL  
- Redis  
- Watchtower (optional)  
- Clean directory structure  
- Easy reverse proxy integration with Nginx/Cloudflare  

---

## 🚀 How to Deploy

### 1️⃣ Clone the repository
```bash
git clone https://github.com/go1den31/docker-compose-immich
cd docker-compose-immich
```

---

### 2️⃣ Create the environment file
```bash
cp .env.example .env
```

Then open `.env` and edit the required values:
- database password  
- timezone  
- storage directories  

---

### 3️⃣ Start Immich
```bash
docker compose up -d
```

---

### 4️⃣ Check container status
```bash
docker ps
```

---

## 📁 File Structure

```
docker-compose-immich/
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🔐 Reverse Proxy (Nginx example)

```nginx
location / {
    proxy_pass http://127.0.0.1:2283;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

---

## 📬 Notes

This setup matches my own homelab environment based on Debian.  
Optimized for performance, simple installation, and easy maintenance.

