# AR Vision

AR Vision is a phone-first mixed-reality playground that runs in a modern browser. It layers interactive screens, hand tracking, drawing, and simple 3D forms over a live camera view.

## Run

Open the deployed HTTPS page on a phone, allow camera access, and tap **Start AR Vision**. Camera access is blocked on plain HTTP addresses opened from another device. The project is static HTML and JavaScript; `index.html` is the app entry point and there is no build step.

## Features

- Rear camera passthrough with motion-responsive screen placement
- MediaPipe hand tracking for pinch gestures and drawing
- Draggable YouTube and web screens
- Clock and local weather panels
- Market charts and music playlists
- 3D cube, air drawing, snapshots, and a short pop game
- Computer screen sharing through WebRTC
- Touch controls when hand tracking is unavailable

MediaPipe, YouTube, Open-Meteo, TradingView, Spotify, and PeerJS use external services, so those features need an internet connection and may be affected by browser permissions or third-party availability. For screen sharing, open `cast.html` on the computer and enter its four-digit code in the phone app.
