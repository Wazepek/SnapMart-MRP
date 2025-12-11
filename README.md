# SnapMart-MRP
SnapMart MRP
{
  "name": "snapmart-discord-rp",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "express-session": "^1.17.3",
    "axios": "^1.4.0",
    "multer": "^1.4.5-lts.1",
    "socket.io": "^4.7.1",
    "uuid": "^9.0.0",
    "dotenv": "^16.0.3"
  }
}
require('dotenv').config();
const express = require('express');
const session = require('express-session');
const multer = require('multer');
const fs = require('fs');
const path = require('path');
const { v4: uuidv4 } = require('uuid');
const axios = require('axios');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = new Server(server);

const UPLOAD_DIR = path.join(__dirname, 'uploads');
const DATA_DIR = path.join(__dirname, 'data');
const SNAPS_DB = path.join(DATA_DIR, 'snaps.json');
const FRIENDS_DB = path.join(DATA_DIR, 'friends.json');

if (!fs.existsSync(UPLOAD_DIR)) fs.mkdirSync(UPLOAD_DIR, { recursive: true });
if (!fs.existsSync(DATA_DIR)) fs.mkdirSync(DATA_DIR, { recursive: true });
if (!fs.existsSync(SNAPS_DB)) fs.writeFileSync(SNAPS_DB, '[]');
if (!fs.existsSync(FRIENDS_DB)) fs.writeFileSync(FRIENDS_DB, '{}');

function loadJson(p) { return JSON.parse(fs.readFileSync(p, 'utf8') || '[]'); }
function saveJson(p, v) { fs.writeFileSync(p, JSON.stringify(v, null, 2)); }

app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));
app.use('/uploads', express.static(UPLOAD_DIR));

app.use(session({
  secret: process.env.SESSION_SECRET || 'secret',
  resave: false,
  saveUninitialized: false
}));

// ---------- OAuth Discord ----------
const DISCORD_BASE_URL = 'https://discord.com/api/oauth2';
app.get('/auth/discord', (req, res) => {
  const params = new URLSearchParams({
    client_id: process.env.DISCORD_CLIENT_ID,
    redirect_uri: process.env.DISCORD_REDIRECT_URI,
    response_type: 'code',
    scope: 'identify'
  });
  res.redirect(`${DISCORD_BASE_URL}/authorize?${params.toString()}`);
});

app.get('/auth/discord/callback', async (req, res) => {
  const code = req.query.code;
  if (!code) return res.redirect('/');
  try {
    const tokenResp = await axios.post(`${DISCORD_BASE_URL}/token`, new URLSearchParams({
      client_id: process.env.DISCORD_CLIENT_ID,
      client_secret: process.env.DISCORD_CLIENT_SECRET,
      grant_type: 'authorization_code',
      code,
      redirect_uri: process.env.DISCORD_REDIRECT_URI
    }), { headers: { 'Content-Type': 'application/x-www-form-urlencoded' }});

    const access_token = tokenResp.data.access_token;
    const userResp = await axios.get(`${DISCORD_BASE_URL}/users/@me`, {
      headers: { Authorization: `Bearer ${access_token}` }
    });

    req.session.user = {
      id: userResp.data.id,
      username: userResp.data.username,
      avatar: userResp.data.avatar
    };
    res.redirect('/');
  } catch(e) {
    console.error(e);
    res.send('Erreur OAuth Discord');
  }
});

// ---------- Middleware auth ----------
function authRequired(req, res, next) {
  if (!req.session.user) return res.redirect('/auth/discord');
  next();
}

// ---------- Multer upload ----------
const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, UPLOAD_DIR),
  filename: (req, file, cb) => cb(null, `${uuidv4()}${path.extname(file.originalname)}`)
});
const upload = multer({ storage });

// ---------- Helper ----------
function scheduleDelete(snap) {
  const ttlMs = (snap.duration || 10) * 1000;
  setTimeout(() => {
    try { if(fs.existsSync(path.join(__dirname, snap.path))) fs.unlinkSync(path.join(__dirname, snap.path)); } catch{}
    let snaps = loadJson(SNAPS_DB);
    snaps = snaps.map(s => s.id===snap.id ? {...s, deleted:true} : s);
    saveJson(SNAPS_DB, snaps);
    if(snap.receiverId) io.to(`user_${snap.receiverId}`).emit('snap_deleted', {id: snap.id});
  }, ttlMs);
}

async function sendPoliceLog(snap) {
  if(!process.env.POLICE_WEBHOOK_URL) return;
  try {
    await axios.post(process.env.POLICE_WEBHOOK_URL, {
      content: `Snap reçu (mode enquête)\nAuteur: ${snap.senderName}\nDestinataire: ${snap.receiverId||'Public'}\nDurée: ${snap.duration}s`,
      embeds:[{image:{url:`${snap.path}`}}]
    });
  } catch(e){ console.error(e); }
}

// ---------- API upload snap ----------
app.post('/api/upload', authRequired, upload.single('snap'), async (req,res)=>{
  const { visibility='private', duration=8, receiverId } = req.body;
  if(!req.file) return res.status(400).json({error:'no file'});
  const snap = {
    id: uuidv4(),
    senderId: req.session.user.id,
    senderName: req.session.user.username,
    receiverId: receiverId||null,
    path:`/uploads/${req.file.filename}`,
    duration: parseInt(duration),
    visibility,
    createdAt: new Date().toISOString(),
    deleted:false
  };
  const snaps = loadJson(SNAPS_DB);
  snaps.push(snap);
  saveJson(SNAPS_DB, snaps);

  if(visibility==='public') io.emit('new_story', snap);
  else if(visibility==='private' && receiverId) io.to(`user_${receiverId}`).emit('new_snap', snap);

  scheduleDelete(snap);
  await sendPoliceLog(snap);

  res.json({ok:true, snap});
});

// ---------- API snaps list ----------
app.get('/api/snaps', authRequired, (req,res)=>{
  const uid = req.session.user.id;
  const snaps = loadJson(SNAPS_DB).filter(s=>{
    if(s.deleted) return false;
    if(s.visibility==='public') return true;
    if(s.visibility==='private') return s.receiverId===uid;
  });
  res.json(snaps);
});

// ---------- Socket.io ----------
io.on('connection', socket=>{
  const userId = socket.handshake.query.userId;
  if(userId) socket.join(`user_${userId}`);
});

// ---------- Start ----------
const PORT = process.env.PORT||3000;
server.listen(PORT,()=>console.log(`SnapMart server started on ${PORT}`));
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8"/>
<title>SnapMart RP</title>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<link rel="stylesheet" href="/style.css"/>
</head>
<body>
<div class="app">
<header><h1>SnapMart</h1></header>

<section id="main">
<button id="btn-login">Se connecter avec Discord</button>

<h3>Importer une image</h3>
<input type="file" id="fileInput" accept="image/*"/>
<label>Destinataire ID (laisser vide pour public)</label>
<input type="text" id="destid"/>
<label>Durée (s)</label>
<input type="number" id="duration" value="8"/>
<select id="visibility">
<option value="private">Privé</option>
<option value="public">Public</option>
</select>
<button id="btn-send">Envoyer Snap</button>

<h3>Feed / Notifications</h3>
<div id="snaps"></div>
</section>
</div>
<script src="/socket.io/socket.io.js"></script>
<script src="/app.js"></script>
</body>
</html>
body{font-family:Arial;background:#111;color:#eee;margin:0;padding:0;}
.app{max-width:500px;margin:20px auto;padding:10px;}
header h1{color:#ffd166;text-align:center;}
img{border-radius:6px;margin-top:6px;}
input, select, button{margin:4px 0;padding:6px;width:100%;}
button{background:#06d;font-weight:bold;color:#fff;border:none;border-radius:4px;}
