# Shopping Application — iOS

An iOS shopping sample demonstrating a product catalogue, product details, account and order screens, plus remote image loading and caching.

## Features

- Browse a product list.
- Open product details.
- Display account and order-related screens.
- Use sample product data for development.
- Load remote product images through a reusable image component.
- Cache image data using `NSCache`.

## Built With

- Swift
- SwiftUI-based screen composition
- URLSession networking
- NSCache
- Reusable view and view-model components

## Project Structure

```text
ShoppingApplication/
├── Account/        # Account screen and view model
├── Model/          # User, order and sample product data
├── Managers/       # Network manager
├── RemoteImage/    # Remote image view
└── SCREENS/        # Product list, product detail and tabs
```

## Run Locally

1. Clone this repository.
2. Open `ShoppingApplication.xcodeproj` in Xcode.
3. Select the app scheme and an available iOS simulator.
4. Build and run.

## Engineering Follow-ups

- Consider async/await APIs and request cancellation.
- Make network and image-loading failures visible in the UI.
- Add tests for product data, view-model behaviour and cache handling.
- Keep sample data clearly separated from production service data.

## Screenshots

Screenshots are not included yet. Add captures from a real simulator run here when available.

## Repository

[Browse the source code](https://github.com/bharadwaj23456/ShoppingApplication)
