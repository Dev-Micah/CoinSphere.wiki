# CoinSphere - Cryptocurrency Tracker App

**CoinSphere** is a modern Android mobile app built using **Kotlin** and **Jetpack Compose**. It allows users to view **real-time cryptocurrency prices**, explore detailed coin information, and manage a list of their **favorite coins**. Designed with a clean UI and powered by reactive architecture, CoinSphere delivers a fast and smooth crypto tracking experience.

---

## Core Features

- **Live Market Data** — Displays real-time prices, ranks, and change percentages of popular cryptocurrencies
- **Coin Details View** — See in-depth info about each coin, including price, change, symbol, and image
- **Favorites** — Users can mark coins they want to track closely
- **Pull-to-Refresh** — Easily refresh market data with a swipe
- **Error/Empty State Handling** — UI reacts gracefully to no internet or failed API calls
- **Dark/Light Mode Support** — Follows system theme preferences

---

## Tech Stack

| Layer             | Tool / Library        |
|------------------|------------------------|
| **Language**     | Kotlin                 |
| **UI Toolkit**   | Jetpack Compose        |
| **Architecture** | MVVM                   |
| **DI**           | Hilt                   |
| **Networking**   | Retrofit + OkHttp      |
| **Async/Reactive**| Coroutines + Flow     |
| **Image Loading**| Coil                   |
| **Navigation**   | Jetpack Compose Navigation |
| **Local Storage**| Room (for favorites)   |
| **State Handling**| StateFlow, ViewModel  |
| **API Provider** | CoinGecko (public API) |

---

## Project Structure
com.coinsphere
│
├── data
│ ├── remote (Retrofit API services, DTOs)
│ ├── local (Room DB, DAOs, entities)
│ └── repository (Interface + Implementation)
│
├── di (Hilt modules)
│
├── ui
│ ├── screens
│ │ ├── market (coin list screen)
│ │ ├── details (coin details screen)
│ │ └── favorites (saved coins)
│ └── components (reusable composables)
│
├── navigation (screen routes and navigation setup)
│
├── utils (constants, extensions, formatters)
│
└── MainActivity.kt (entry point)


---

 How to Run the App

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-username/coinsphere.git
   cd coinsphere
Open the project in Android Studio

Build the app using Gradle

Run on an emulator or physical Android device (API 24+)

No API key needed — CoinGecko’s public API is used.

Want to make CoinSphere even better?

Fork the repo

Create your feature branch:

bash
Copy
Edit
git checkout -b feature/amazing-feature
Commit your changes:

bash
Copy
Edit
git commit -m "Add amazing feature"
Push and create a pull request

📄 License
This project is licensed under the MIT License — see the LICENSE file for details.

Author
Micah Nyabuto
Android Developer | Kotlin Enthusiast | Jetpack Compose Explorer
[GitHub Profile](https://github.com/Dev-Micah)

If you like this project, don’t forget to ⭐️ the repo and share it with fellow devs!

