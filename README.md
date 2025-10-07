# Netflix Clone (React)

A responsive Netflix web application clone built with React.  
This project replicates the core features of Netflix, including user authentication, browsing movies/shows, and a modern UI.

## Live Demo

[netflix-clone-react-green-eight.vercel.app](https://netflix-clone-react-green-eight.vercel.app)

## Features

- User authentication (Sign up, Sign in, Sign out)
- Browse movies and TV shows
- Responsive design for all devices
- Firebase integration for authentication and data storage

## Screenshots

<!-- Add screenshots of your app here if available -->

## Getting Started

### 1. Clone the Repository

```sh
git clone https://github.com/jaysuryawanshi65/Netflix-Clone-React.git
cd Netflix-Clone-React
```

### 2. Install Dependencies

```sh
npm install
```

### 3. Firebase Configuration

This project requires a Firebase configuration file that contains sensitive information.

- Copy the file `@firebase.example.js` and rename it to `@firebase.js`.
- Fill in your actual Firebase project credentials in `@firebase.js`:

```js
export const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID",
};
```

**Do not share your real API keys publicly.**

### 4. Start the Project

```sh
npm start
```

The app will run locally at [http://localhost:3000](http://localhost:3000).

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## License

[MIT](LICENSE)