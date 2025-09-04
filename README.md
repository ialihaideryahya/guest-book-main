# Guest Book

A modern, interactive guest book web application built with React that allows users to register, login, and leave messages. This application provides a platform for visitors to share their thoughts and interact with each other's messages.

## Features

- **User Authentication**: Secure registration and login functionality
- **Message Management**: Create, read, update, and delete messages
- **Responsive Design**: Mobile-friendly interface that works across devices
- **Real-time Updates**: Messages appear instantly after submission
- **Persistent Sessions**: User sessions are maintained across browser refreshes

## Technology Stack

### Frontend
- **React 17**: Modern UI library for building interactive user interfaces
- **CSS Modules**: Scoped styling for components
- **Context API**: State management for authentication and messages

### Backend
- **Firebase Authentication**: Secure user authentication system
- **Firebase Realtime Database**: NoSQL cloud database for storing messages

### Development Tools
- **React Scripts**: Configuration and scripts for React applications
- **ESLint**: Code quality and style checking
- **Jest & React Testing Library**: Testing framework

## Project Structure

```
guest-book/
├── public/               # Static files
├── src/
│   ├── api/              # API integration with Firebase
│   │   └── guest-book.js      # API for authentication and messages
│   ├── components/       # React components
│   │   ├── AddMessageSection/
│   │   ├── Auth/
│   │   ├── Banner/
│   │   ├── Main/
│   │   ├── Message/
│   │   └── MessagesSection/
│   ├── context/          # React Context for state management
│   │   └── auth/
│   ├── helpers/          # Utility functions
│   └── App.js            # Root component
└── package.json          # Project dependencies and scripts
```

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
```
git clone https://github.com/your-username/guest-book.git
cd guest-book
```

2. Install dependencies
```
npm install
```

3. Start the development server
```
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Available Scripts

- `npm start`: Runs the app in development mode
- `npm test`: Launches the test runner
- `npm run build`: Builds the app for production
- `npm run eject`: Ejects from Create React App configuration

## License

This project is licensed under the MIT License.
 
