<img src="docs/banner.svg" width="100%" alt="Go-Chat: realtime messaging for web and Android">

# Go-Chat

A realtime chat app that runs in the browser and as an Android app. The frontend is React and TypeScript, with PocketBase handling accounts, data and live updates.

## Features

- Direct messages and group chats
- Message editing, deleting and emoji reactions
- Typing indicators and online status
- Voice notes and media sharing
- Voice and video calls with screen sharing, over WebRTC
- Stories
- Weekly cleanup of messages older than seven days

## Tech stack

| Part | Built with |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Radix UI |
| Backend | PocketBase |
| Android | Capacitor |
| Hosting | Docker, Render |

## Run it locally

```bash
git clone https://github.com/surya9634/Go-Chat.git
cd Go-Chat
npm install
cp .env.example .env
```

Start PocketBase in one terminal. The first run downloads it for you.

```bash
npm run pb:setup
```

Start the app in a second terminal, then open http://localhost:3000.

```bash
npm run dev
```
