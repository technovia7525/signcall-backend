# SignCall Backend Server

Production-grade FastAPI backend for the SignCall application.

## Features

- WebRTC signaling server for video calls
- WebSocket server for real-time communication
- MediaPipe Hands gesture detection pipeline
- Gesture-to-text classification module
- Speech-to-text service (Whisper/Vosk)
- Text-to-speech service (Coqui TTS)
- User authentication and session management

## Quick Start

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

## Environment Variables

Copy `.env.example` to `.env` and configure:

```
DATABASE_URL=sqlite:///./signcall.db
JWT_SECRET=your-secret-key
REDIS_URL=redis://localhost:6379
```

## API Documentation

Once running, visit:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
