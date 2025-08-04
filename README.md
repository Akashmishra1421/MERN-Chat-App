# MERN-Chat-App

## 📝 Description

Engage in real-time conversations with the MERN-Chat-App! Built using the robust MERN stack (MongoDB, Express.js, React, Node.js), this application offers a seamless and intuitive web-based chat experience. Leverage the power of Express.js on the backend to manage database interactions and API endpoints, ensuring efficient and reliable communication. Experience the convenience of a fully functional chat application, designed for effortless connectivity and collaboration.

## ✨ Features

- 🗄️ Database
- 🕸️ Web


## 🛠️ Tech Stack

- 🚀 Express.js


## 📦 Key Dependencies

```
bcryptjs: ^2.4.3
cookie-parser: ^1.4.6
daisyui: ^4.12.22
dotenv: ^16.4.1
express: ^4.18.2
jsonwebtoken: ^9.0.2
mongoose: ^8.1.1
socket.io: ^4.7.4
tailwindcss: ^3.4.16
```

## 🚀 Run Commands

- **dev**: `npm run dev`
- **build**: `npm run build`
- **lint**: `npm run lint`
- **preview**: `npm run preview`


## 📁 Project Structure

```
.
├── LICENSE
├── backend
│   ├── controllers
│   │   ├── auth.controller.js
│   │   ├── message.controller.js
│   │   └── user.controller.js
│   ├── db
│   │   └── connectToMongoDB.js
│   ├── middleware
│   │   └── protectRoute.js
│   ├── models
│   │   ├── conversation.model.js
│   │   ├── message.model.js
│   │   └── user.model.js
│   ├── routes
│   │   ├── auth.routes.js
│   │   ├── message.routes.js
│   │   └── user.routes.js
│   ├── server.js
│   ├── socket
│   │   └── socket.js
│   └── utils
│       └── generateToken.js
├── frontend
│   ├── index.html
│   ├── package.json
│   ├── postcss.config.js
│   ├── public
│   │   ├── bg.png
│   │   └── vite.svg
│   ├── src
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── assets
│   │   │   ├── react.svg
│   │   │   └── sounds
│   │   │       └── notification.mp3
│   │   ├── components
│   │   │   ├── messages
│   │   │   │   ├── Message.jsx
│   │   │   │   ├── MessageContainer.jsx
│   │   │   │   ├── MessageInput.jsx
│   │   │   │   └── Messages.jsx
│   │   │   ├── sidebar
│   │   │   │   ├── Conversation.jsx
│   │   │   │   ├── Conversations.jsx
│   │   │   │   ├── LogoutButton.jsx
│   │   │   │   ├── SearchInput.jsx
│   │   │   │   └── Sidebar.jsx
│   │   │   └── skeletons
│   │   │       └── MessageSkeleton.jsx
│   │   ├── context
│   │   │   ├── AuthContext.jsx
│   │   │   └── SocketContext.jsx
│   │   ├── hooks
│   │   │   ├── useGetConversations.js
│   │   │   ├── useGetMessages.js
│   │   │   ├── useListenMessages.js
│   │   │   ├── useLogin.js
│   │   │   ├── useLogout.js
│   │   │   ├── useSendMessage.js
│   │   │   └── useSignup.js
│   │   ├── index.css
│   │   ├── main.jsx
│   │   ├── pages
│   │   │   ├── home
│   │   │   │   └── Home.jsx
│   │   │   ├── login
│   │   │   │   └── Login.jsx
│   │   │   └── signup
│   │   │       ├── GenderCheckbox.jsx
│   │   │       └── SignUp.jsx
│   │   ├── utils
│   │   │   ├── emojis.js
│   │   │   └── extractTime.js
│   │   └── zustand
│   │       └── useConversation.js
│   ├── tailwind.config.js
│   └── vite.config.js
└── package.json
```

## 👥 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/Akashmishra1421/MERN-Chat-App/blob/main/README.md.git`
3. **Create** a new branch: `git checkout -b feature/your-feature`
4. **Commit** your changes: `git commit -am 'Add some feature'`
5. **Push** to your branch: `git push origin feature/your-feature`
6. **Open** a pull request

Please ensure your code follows the project's style guidelines and includes tests where applicable.
