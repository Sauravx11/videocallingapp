# 🚀 EchoMeet - AI-Powered Real-Time Meeting Platform

A full-stack, production-ready meeting platform built with MERN stack, LiveKit, and AI capabilities.

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Video/Audio Calls** | Up to 25 participants via LiveKit SFU with adaptive quality |
| **Screen Sharing** | Host-controlled browser-based screen sharing |
| **Live Chat** | Real-time group & private messaging stored in MongoDB |
| **Hand Raise** | Button-based raise with real-time queue for host |
| **AI Summaries** | Speech-to-text → NLP processing → key points + action items |
| **Air Drawing** | MediaPipe hand tracking for gesture-based drawing |
| **Auto Attendance** | Join/leave timestamps with duration-based status |
| **Guest Mode** | Join via link without login, temporary session |
| **Security** | JWT authentication, host controls, screenshot prevention |

## 🏗️ Architecture

```
React Frontend ←→ Express Backend ←→ MongoDB
      ↕                ↕
   LiveKit SFU    Socket.io (Chat, Hand Raise, Drawing)
      ↕                ↕
  WebRTC Video    AI Pipeline (STT → NLP Summary)
```

## 📁 Project Structure

```
Echomeet/
├── server/                     # Backend
│   ├── src/
│   │   ├── index.js           # Express + Socket.io entry point
│   │   ├── middleware/
│   │   │   └── auth.js        # JWT auth middleware
│   │   ├── models/
│   │   │   ├── User.js        # User with password hashing
│   │   │   ├── Room.js        # Room with participants & settings
│   │   │   ├── Message.js     # Chat messages (group/private)
│   │   │   ├── Attendance.js  # Attendance tracking
│   │   │   └── Summary.js     # AI meeting summaries
│   │   ├── routes/
│   │   │   ├── auth.js        # Register, Login, Guest
│   │   │   ├── room.js        # Create, Join, Settings, LiveKit tokens
│   │   │   ├── meeting.js     # Meeting listing
│   │   │   ├── chat.js        # Chat history
│   │   │   ├── attendance.js  # Attendance records
│   │   │   └── summary.js     # AI summary generation
│   │   └── socket/
│   │       └── index.js       # Socket.io handlers
│   ├── .env
│   └── package.json
│
├── client/                     # Frontend
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx            # Routing & providers
│   │   ├── index.css          # Global styles + Tailwind
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── SocketContext.jsx
│   │   ├── services/
│   │   │   └── api.js         # Axios API service
│   │   ├── pages/
│   │   │   ├── LandingPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── JoinMeeting.jsx
│   │   │   └── MeetingRoom.jsx # Core meeting room with LiveKit
│   │   └── components/
│   │       ├── ChatPanel.jsx
│   │       ├── HandRaisePanel.jsx
│   │       ├── AttendancePanel.jsx
│   │       ├── SummaryPanel.jsx
│   │       └── AirDrawingOverlay.jsx # MediaPipe hand tracking
│   ├── .env
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
│
└── README.md
```

## 🛠️ Setup Instructions

### Prerequisites
- **Node.js** 18+ 
- **MongoDB** (local or Atlas)
- **LiveKit Server** (for video/audio)

### Step 1: Clone & Install

```bash
# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### Step 2: Configure Environment

**Server** (`server/.env`):
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/echomeet
JWT_SECRET=your_secret_key_here
JWT_EXPIRE=7d
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=secret
LIVEKIT_URL=ws://localhost:7880
CLIENT_URL=http://localhost:5173
```

**Client** (`client/.env`):
```env
VITE_LIVEKIT_URL=ws://localhost:7880
```

### Step 3: Start LiveKit Server

#### Option A: Docker (Recommended)
```bash
docker run --rm -p 7880:7880 -p 7881:7881 -p 7882:7882/udp \
  -e LIVEKIT_KEYS="devkey: secret" \
  livekit/livekit-server --dev
```

#### Option B: Download Binary
Download from [livekit.io/docs/getting-started](https://docs.livekit.io/home/self-hosting/local/) and run:
```bash
livekit-server --dev --keys "devkey: secret"
```

### Step 4: Start MongoDB

```bash
# If using local MongoDB
mongod

# Or use MongoDB Atlas connection string in .env
```

### Step 5: Run the Application

```bash
# Terminal 1: Start backend
cd server
npm run dev

# Terminal 2: Start frontend  
cd client
npm run dev
```

Open **http://localhost:5173** in your browser.

## 🔑 API Keys Explanation

| Key | Purpose | Where to Get |
|-----|---------|--------------|
| `JWT_SECRET` | Token signing for auth | Generate any strong random string |
| `LIVEKIT_API_KEY` | LiveKit server authentication | Use `devkey` for local dev |
| `LIVEKIT_API_SECRET` | LiveKit server secret | Use `secret` for local dev |
| `MONGODB_URI` | Database connection | Local MongoDB or [MongoDB Atlas](https://www.mongodb.com/atlas) |

## 🧪 Testing Guide

### Test Steps

1. **Open 3 browser windows** (or use incognito for different sessions)

2. **Register/Login** in Window 1 → Create a new meeting

3. **Copy meeting link** → Open in Window 2 & 3

4. **Join as Guest** in Window 2, **Login** in Window 3

5. **Verify each feature:**

| Test | How to Verify |
|------|---------------|
| **Audio/Video** | All participants see/hear each other |
| **Chat** | Send messages in group; select private messaging |
| **Hand Raise** | Click "Raise Hand" → appears in host queue → host acknowledges |
| **Attendance** | Open Attendance panel → see join times and status |
| **AI Summary** | Click "Start Rec" to transcribe → click "Generate AI Summary" |
| **Air Drawing** | Click "Air Draw" → extend index finger to draw on screen |
| **Screen Share** | Use LiveKit controls to share screen |
| **Guest Mode** | Window 2 joined without login |

## ⚡ Performance

- **Adaptive streaming** via LiveKit's dynacast + adaptive stream
- **Audio priority** — audio auto-gain, echo cancellation, noise suppression enabled
- **Video optimization** — 640x480 at 24fps default, auto-reduced on weak networks
- **Efficient WebSocket** — single Socket.io connection per client, room-based events
- **React optimization** — useCallback/useRef for stable references, minimal re-renders

## 🔒 Security

- JWT token-based authentication on all protected routes
- Host-only controls for ending meetings, managing screen share permissions
- Guest users get limited 24-hour tokens
- CSS-based screenshot/print prevention (best-effort browser-level)
- Room capacity enforcement (max 25 participants)

## 📝 License

MIT
