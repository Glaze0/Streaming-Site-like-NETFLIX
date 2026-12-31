```markdown
# 🎬  Streaming Site like NETFLIX (React + Vite + Firebase)

A Netflix-inspired web app built with ⚡ **Vite**, 🔥 **Firebase**, and 💅 styled components.

 Browse trending titles, stream trailers, authenticate users with a fast and modern UI.

## ✨ Features

- 🔐 Firebase Authentication (Email & Password)
- 🎥 Movie browsing with TMDB API integration
- 📽️ YouTube trailer popups
- 💻 Fully responsive across devices
- ⚡ Lightning-fast development with Vite

## 🛠️ Tech Stack

| Tech         | Description                        |
|--------------|------------------------------------|
| React + Vite | Frontend framework & bundler       |
| Firebase     | Authentication and Firestore DB    |
| TMDB API     | Movie/TV data                      |
| CSS / SCSS   | Styling                            |
```

## 🚀 Getting Started

### 1. Clone the Project

```
git clone https://github.com/Glaze0/Streaming-Site-like-NETFLIX.git
cd Streaming-Site-like-NETFLIX/net_c
```

### 2. Install Dependencies

```
npm install
```

### 3. Firebase Setup

- Create a new Firebase project
- Enable **Email/Password** authentication
- Set up **Firestore Database**
- Generate your web app credentials



### 4. TMDB Setup

Get a free API Read Access Token from [TMDB](https://www.themoviedb.org/settings/api). Copy `.env.example` to `.env` and put your token in it:

```
VITE_TMDB_TOKEN=your_tmdb_read_access_token
```

### 5. Run the App

```
npm run dev
```

Navigate to `http://localhost:5173` to see the app in action.

## 📁 Folder Structure (Example)

```
src/
├── components/
│   └── Footer
│   └── Navbar
│   └── TitleCards
├── pages/
│   └── Home
│   └── Login
│   └── Player
├── firebase.js
├── App.jsx
└── main.jsx
```

## 🧪 Deployment

The site is deployed on versel.ai, where the site can viewed: https://streaming-site-orcin.vercel.app/


## 🪪 License

This is a personal project built for educational and portfolio purposes.

---

Crafted with ❤️ by Glaze0
```
