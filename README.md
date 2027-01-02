# VideoMatch

VideoMatch is a Node.js and Socket.IO video-chat prototype with free text chat, reactions, and interest-based matching.

## Requirements

- Node.js 20 or newer
- npm

## Run locally

```bash
npm install
npm start
```

Open `http://localhost:3000` in a browser. Camera and microphone access require HTTPS in production (localhost is permitted for local development).

## Check JavaScript syntax

```bash
npm test
```

## Important production notes

- The current WebRTC configuration uses a public STUN server only. A TURN service is normally required for reliable calls across restrictive networks.
- This prototype does not yet include accounts, persistent moderation, abuse reporting, or a production-grade privacy and safety system.
- Do not deploy publicly until real multi-device video, audio, mobile, load, and security tests have passed.
- The repository version is not confirmed to be the version currently served at https://videomatch.me.
