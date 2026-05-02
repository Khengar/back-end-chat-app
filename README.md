# Steganography API

A secure steganography application that allows embedding and extracting hidden messages from various media files (images, audio, video) with multiple encryption algorithms.

## Features

- **Message Embedding**: Hide secret messages within media files
- **Message Extraction**: Extract hidden messages from media files
- **Multiple Encryption Algorithms**:
  - AES (Advanced Encryption Standard)
  - Blowfish
  - CAST128
  - ChaCha20
  - Salsa20
- **User Authentication**: Register, login, JWT-based authentication
- **Friend System**: Send and accept friend requests
- **Real-time Messaging**: WebSocket support for live messaging
- **Media Support**: Images, Audio, and Video files
- **LSB Analysis**: Chi-squared test for steganography detection

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   pip install -r requirementsAPI.txt
   ```

3. Configure environment variables:
   ```bash
   export SECRET_KEY=<your-secret-key>
   export JWT_SECRET=<your-jwt-secret>
   export DATABASE_URL=<your-database-connection-string>
   ```

4. Run the application:
   ```bash
   python api.py
   ```

5. For production deployment:
   ```bash
   gunicorn --worker-class eventlet -w 1 api:app
   ```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/register` | Register a new user |
| POST | `/api/login` | Login and get JWT token |

### Friend Requests

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/friend_requests/send` | Send a friend request |
| POST | `/api/friend_requests/accept` | Accept a friend request |
| GET | `/api/friend_requests/pending` | Get pending friend requests |
| GET | `/api/friends` | Get list of friends |

### Message Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/embed` | Embed message in media file |
| POST | `/extract` | Extract message from media file |
| GET | `/api/messages/<friend_id>` | Get message history |

### User Search

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/search` | Search for users |

### WebSocket Events

| Event | Description |
|-------|-------------|
| `connect` | Client connects to socket |
| `disconnect` | Client disconnects from socket |
| `send_message` | Send a message to a friend |
| `receive_message` | Receive a message from a friend |

## Encryption Handlers

Located in `encryption/` directory:

- `aes_handler.py` - AES-GCM encryption
- `blowfish_handler.py` - Blowfish CBC encryption
- `cast128_handler.py` - CAST-128 CBC encryption
- `chacha_handler.py` - ChaCha20-Poly1305 encryption
- `salsa20_handler.py` - Salsa20 stream cipher

## Steganography Handlers

Located in `steganography/` directory:

- `image_handler.py` - Image LSB steganography
- `audio_handler.py` - Audio LSB steganography
- `video_handler.py` - Video steganography (via audio track)
- `checker_handler.py` - LSB analysis with Chi-squared test

## Usage Examples

### Embed a message in an image

