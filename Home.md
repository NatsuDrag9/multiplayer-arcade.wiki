Welcome to the multiplayer-arcade wiki!

## Introduction

The Multiplayer Arcade, coupled with [Handheld Console](https://github.com/NatsuDrag9/handheld-console/wiki), provides a fun cross-platform multiplayer gaming experience. This is a web-app with the frontend being a web-based gaming platform and the backend containing the game server developed using web-sockets.

Here, you'll find detailed documentation on the software architecture, and design helping players, developers, and recruiters/employers understand and work with the project.

## Key Features

- Real-time multiplayer gaming over WiFi
- Web based application as one of the gaming platform
- Cross-platform compatibility ecosystem
- Multiple classic games included

## Tech Stack

**Backend:**

- Node.js with Express framework
- WebSocket server for real-time communication
- TypeScript for type safety
- MessagePack for efficient binary serialization (handheld console client - embedded electronic device)
- JSON for web/mobile client communication

**Frontend:**

- Next.js React framework
- WebSocket client for real-time gameplay
- Responsive design for cross-platform compatibility

## Getting Started

- **Players**: Check out the [Player Guide](https://github.com/NatsuDrag9/multiplayer-arcade/wiki/Player-Guide) for setup instructions
- **Developers**: View the [Developer Documentation](https://github.com/NatsuDrag9/multiplayer-arcade/wiki/Developers) for technical details
- **Recruiters**: See the [Project Overview](https://github.com/NatsuDrag9/multiplayer-arcade/wiki/Recruiters) for a high-level summary

## Credits And References

Initially, this project began as an extension to my previous [Tetris Multiplayer Game](https://github.com/NatsuDrag9/tetris-multiplayer) project. As I progressed, this project turned into a full-fledged web-app comprising the web-based client (frontend) and the gaming server (backend) for the envisioned cross-platform gaming system.

Finally, this project was inspired by [Harishankar](https://github.com/codetiger) and [Ashish Patil](https://github.com/code2k13)'s [Game Tiger](https://github.com/codetiger/GameTiger).

<!-- Web-app
1. Home Page
    - Introduction:
        - Introduce the purpose of this guide
        - A brief description about the project
        - Extention to TetrisMultiplayer project
        - Links to other pages based on reader category -- players, developers and recruiters / potential employers
        - Link to https://github.com/NatsuDrag9/handheld-console/wiki
        - Any note
    - Credits and References
2. Developers
    - Software
        - Architecture
        - Design
        - Testing
    - Testing

3. Recruiters
    - TLDR
        - Technologies used in web-app and handheld console:
            - Web-App
                - Frontend
                    - NextJS due to its
                    - UI style
                    - Reusable components and Modular design
                - Backend
                    - web socket server
                    - http server
                - Deployment
                    -
    - Project Overview
    - Architecture
        - Core embedded -- A short description about the handheld console architecture. Paste the image of Handheld Console Architecture flow
        - Embedded + Fullstack -- A short description about full stack architecture. Paste the image of communication -- web-socket and web server server-client interaction where web-app and handheld console are clients. Game state computed on server
    - Challenges Faced - Pick 3-4 most difficult challenges from web-app wiki and handheld console wiki together

4. Challenges Faced
 -->
