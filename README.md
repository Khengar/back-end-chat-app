# Steganography API

A secure API for embedding and extracting hidden messages in various media types using cryptographic techniques.

## Features

- Embed secret messages in images, audio, and video files
- Extract hidden messages from supported media
- Multiple encryption algorithms (AES, Blowfish, ChaCha20, etc.)
- JWT authentication for secure API access
- Real-time messaging with Socket.IO

## Installation

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Set up environment variables (.env file)
4. Run the application with `gunicorn -b 0.0.0.0:8000 api:app`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | /embed   | Embed secret message in media |
| POST   | /extract | Extract hidden message from media |
| POST   | /api/register | User registration |
| POST   | /api/login | User authentication |
| POST   | /api/friend_requests/send | Send friend request |
| POST   | /api/friend_requests/accept | Accept friend request |
| GET    | /api/friend_requests/pending | Get pending friend requests |
| GET    | /api/friends | Get list of friends |
| GET    | /api/users/search | Search for users |
| GET    | /api/messages/<int:friend_id> | Get message history |

## Dependencies

- Python 3.13+
- Flask 3.1.1
- SQLAlchemy 2.0.41
- PyCryptodome 3.23.0
- Various steganography and encryption libraries

## Usage

1. Register a new user via `/api/register`
2. Login to obtain JWT token
3. Use token to access protected endpoints
4. Send media files to `/embed` with message payload

## License

MIT License
