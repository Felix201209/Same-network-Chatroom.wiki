# Same-network Chatroom Wiki

Welcome to the Same-network Chatroom documentation! This is a full-featured LAN (Local Area Network) chatroom application that allows users on the same network to communicate in real-time.

## 📚 Table of Contents

- [Installation Guide](https://github.com/Felix201209/Same-network-Chatroom/wiki/Installation) - How to set up and run the application
- [Features Overview](https://github.com/Felix201209/Same-network-Chatroom/wiki/Features) - Complete list of features
- [Architecture](https://github.com/Felix201209/Same-network-Chatroom/wiki/Architecture) - Technical architecture and design
- [User Guide](https://github.com/Felix201209/Same-network-Chatroom/wiki/User-Guide) - How to use the chatroom as a user
- [Admin Guide](https://github.com/Felix201209/Same-network-Chatroom/wiki/Admin-&-Moderation-Guide) - Administration and moderation guide



## 🚀 Quick Start

```bash
# Clone the repository (optional)
git clone https://github.com/Felix201209/Same-network-Chatroom

# Enter the project folder
cd your_path/Chatroom_Github

# Download Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Check Homebrew Version
brew -v

# Download Node.js
brew install node

# Check if Node.js is correctly downloaded
node -v
npm -v

# Clean Ports
npm run clean

# Start the server
npm start
```

Then access:
- **Users**: `http://<server-ip>:3000`
- **Admin Panel**: `http://127.0.0.1:8001` (local only)

## 🌟 Key Features

- **Real-time Messaging** - Private chats and group rooms
- **Friend System** - Add friends, send friend requests
- **Rich Media** - Send images, videos, audio, and files
- **Moments** - Social media-style posts with likes and comments
- **Admin System** - Role-based permissions, user management
- **Games** - Built-in games to play with friends
- **Profanity Filter** - Automatic content moderation
- **User Profiles** - Avatars, nicknames, signatures

## 🛠️ Technology Stack

- **Backend**: Node.js, Express, Socket.IO
- **Frontend**: Vanilla JavaScript, HTML5, CSS3
- **Data Storage**: JSON file-based storage
- **Real-time Communication**: WebSocket (Socket.IO)

## 📝 Language Support

Currently supports both **Chinese** and **English**!

## 🔐 Security Features

- Password hashing (SHA-256)
- Ban and mute system
- Warning system with auto-mute
- Local-only SuperAdmin access
- Content filtering and profanity detection

## 📞 Default Accounts

**SuperAdmin Account** (local access only):
- Username: `SuperAdmin`
- Password: `SuperAdmin@2024`
- Access: `http://127.0.0.1:3000`
- It cannot be logged in using devices other than the device on which the server is built.

## 🤝 Contributing

This is an open-source project. Contributions are welcome!
## 📄 License

This project is licensed under the terms specified in the LICENSE file.

## 🐛 Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.