# ChatKaro Backend

Real-time chat application backend built with Node.js and Socket.IO.

## 🚀 Features
- Real-time messaging with Socket.IO
- 16 pre-configured chat rooms
- User session management
- URL-based session persistence
- CORS enabled for cross-origin requests
- Health monitoring endpoint

## 📁 Chat Rooms
- General Chat, Tech Talk, Gaming, Music, Sports
- Food & Cooking, Movies & TV, Books, Travel, Fitness
- Art & Design, Science, Business, Education, Random, Help & Support

## 🔧 Quick Deploy

### Render (Recommended)
1. Fork/clone this repo
2. Go to https://dashboard.render.com
3. "New +" → "Web Service" → Connect GitHub
4. **Build Command:** `npm install`
5. **Start Command:** `npm start`
6. Deploy!

### Railway
1. Go to https://railway.app
2. "Deploy from GitHub repo"
3. Select this repo
4. Auto-deploy!

### Replit
1. Go to https://replit.com
2. "Import from GitHub"
3. Enter repo URL
4. Click "Run"

## 💻 Local Development
```bash
npm install
npm start
```

Server runs on http://localhost:3000

## 🏥 Health Check
Visit `/health` endpoint:
```json
{
  "status": "ok",
  "timestamp": "2024-08-09T11:45:00.000Z",
  "users": 0,
  "rooms": 16
}
```

## 🌐 Frontend
Connect your frontend to this backend using Socket.IO client:
```javascript
import io from 'socket.io-client';
const socket = io('https://your-backend-url.com');
```

## 📜 License
MIT
