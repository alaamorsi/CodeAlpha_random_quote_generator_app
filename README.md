# Random Quote Generator

Get a new quote with one tap, save the ones you like, and share them. Built with Flutter during my internship at CodeAlpha.

## Features

- Load a random quote from the ZenQuotes API
- Save favorites on the device and read them offline
- Share any quote through other apps
- See a message when the internet connection drops, which clears when it returns

## Built with

| Area | Tools |
| :-- | :-- |
| App | Flutter, Dart |
| State management | Bloc / Cubit |
| Quotes | [ZenQuotes API](https://zenquotes.io/) through Dio |
| Local storage | Hive |
| Connection status | connectivity_plus, GetX |
| Sharing | share_plus |

## Project structure

```
lib/
├── core/               # API client, connectivity, colors and shared widgets
└── features/
    ├── view_models/    # Cubit and states
    └── views/          # Quote, favorites and splash screens
```

## Run it locally

You need a Flutter version that includes Dart 3.5.3 or later. No API key is required.

```bash
git clone https://github.com/alaamorsi/CodeAlpha_random_quote_generator_app.git
cd CodeAlpha_random_quote_generator_app
flutter pub get
flutter run
```

## Author

**Alaa Morsy Fathy**, Flutter Developer · [GitHub](https://github.com/alaamorsi) · [LinkedIn](https://www.linkedin.com/in/alaa-morsy-fathy)
