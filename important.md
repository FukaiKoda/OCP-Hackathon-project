# NextAI - Manual Server Startup

## 1. Start FastAPI Server (Terminal 1)

```bash
cd /home/li/Desktop/NextAI/model/api
source ../venv/bin/activate
python server.py
```

## 2. Start Next.js Dev Server (Terminal 2)

```bash
cd /home/li/Desktop/NextAI
npm run dev
```

---

## Access Points

| Service  | URL                         |
|----------|------------------------------|
| Frontend | http://localhost:3000        |
| API Docs | http://localhost:8000/docs   |

---

## First Time Setup (if venv doesn't exist)

```bash
# Create virtual environment
cd /home/li/Desktop/NextAI/model
python3 -m venv venv
source venv/bin/activate
pip install -r api/requirements.txt

# Install Node.js dependencies
cd /home/li/Desktop/NextAI
npm install
```

---

## Kill Existing Servers

```bash
# Kill FastAPI (port 8000)
kill -9 $(lsof -ti:8000)

# Kill Next.js (port 3000)
kill -9 $(lsof -ti:3000)
```

