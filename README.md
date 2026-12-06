🇬🇧 English | [🇷🇺 Русский](README.ru.md)
# 📸 ImageFeed — Photo Gallery

**ImageFeed** is an iOS application for browsing photos using the Unsplash API.

The app allows users to sign in with their Unsplash account, browse a photo feed, like and unlike photos, view images in full-screen mode, and manage their profile.

## 📱 Features

### Authentication
- Sign in with an Unsplash account using OAuth 2.0.
- Display the authentication page in an embedded WebView.
- Securely store the authentication token in Keychain.
- Automatically sign users in on subsequent app launches.
- Log out with a confirmation dialog.

### Photo Feed
- Fetch photos using the Unsplash API.
- Load photos incrementally with pagination as users scroll through the feed.
- Display photos along with their publication dates.
- Like and unlike photos.
- Animate updates to the photo list when new data is loaded.

### Photo Viewing
- Open photos in full-screen mode.
- Zoom in and out using pinch gestures.
- Pan around zoomed-in images.
- Display a loading indicator while fetching photos.

### User Profile
- Display the user's avatar, name, username, and bio.
- Fetch profile information from the Unsplash API.
- Log out of the account.

## 🛠 Tech Stack

- **Programming Language:** Swift
- **UI:** UIKit, Storyboard, Auto Layout, programmatic UI
- **Architecture:** MVC, MVP (authentication module)
- **Networking:** REST API, Unsplash API, URLSession, URLRequest, JSONDecoder
- **Authentication:** OAuth 2.0, WebKit
- **Token Storage:** SwiftKeychainWrapper (Keychain)
- **Image Loading:** Kingfisher
- **Loading Indicators:** ProgressHUD
- **Component Communication:** Delegate Pattern, NotificationCenter, KVO
- **Testing:** Unit Tests, UI Tests
- **Dependency Management:** Swift Package Manager
- **Minimum iOS Version:** 17.6

<h2 align="center">📱 Screenshots </h2>

<p align="center">
  <img src="https://github.com/user-attachments/assets/d1600808-d8fa-486f-b576-e54384e4b368" width="29%" alt="Экран авторизации Unsplash" />
  <img src="https://github.com/user-attachments/assets/6538e46d-fdfc-4b88-bcef-f67005a019f9" width="29%" alt="Лента фотографий" />
  <img src="https://github.com/user-attachments/assets/9c870a0a-a2e9-4d73-a951-1f3af302445c" width="29%" alt="Фотография с лайком" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/11debe0a-7f6c-4885-aba4-339452ceb4a0" width="29%" alt="Поделиться фотографией" />
  <img src="https://github.com/user-attachments/assets/32ef4362-256f-4354-9897-eec57031d7c3" width="29%" alt="Полноэкранный просмотр фотографии" />
  <img src="https://github.com/user-attachments/assets/f530a04b-5faa-40c9-844e-7ee14b2c9345" width="29%" alt="Профиль пользователя" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/b1e25296-1be9-4f0f-b19b-37cd53235fba" width="29%" alt="Экран входа" />
  <img src="https://github.com/user-attachments/assets/26085e36-b52b-41e9-b1c1-400090d4179a" width="29%" alt="Подтверждение выхода из аккаунта" />
</p>
