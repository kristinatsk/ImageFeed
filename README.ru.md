[🇬🇧 English](README.md) | 🇷🇺 Русский
# 📸 ImageFeed — Галерея фотографий

**ImageFeed** — iOS-приложение для просмотра фотографий с использованием API Unsplash.

Приложение позволяет авторизоваться через Unsplash, просматривать ленту изображений, добавлять фотографии в избранное, открывать их в полноэкранном режиме и управлять профилем пользователя.


## 📱 Основные возможности

### Авторизация
- Авторизация через Unsplash с использованием OAuth 2.0.
- Отображение страницы авторизации во встроенном WebView.
- Сохранение токена авторизации в Keychain.
- Автоматический вход при повторном запуске приложения.
- Выход из аккаунта с подтверждением действия.

### Лента фотографий
- Загрузка изображений через API Unsplash.
- Постраничная загрузка фотографий при прокрутке ленты.
- Отображение изображений и дат публикации.
- Возможность поставить или убрать лайк.
- Анимированное обновление списка фотографий при загрузке новых данных.

### Просмотр фотографий
- Открытие изображения в полноэкранном режиме.
- Масштабирование фотографии с помощью жестов.
- Перемещение увеличенного изображения.
- Отображение индикатора во время загрузки фотографии.

### Профиль пользователя
- Отображение аватара, имени, логина и описания пользователя.
- Загрузка информации профиля через API Unsplash.
- Возможность выхода из учётной записи.

## 🛠 Технологический стек

- **Язык программирования:** Swift
- **UI:** UIKit, Storyboard, Auto Layout, программная вёрстка
- **Архитектура:** MVC, MVP (модуль авторизации)
- **Работа с сетью:** REST API, Unsplash API, URLSession, URLRequest, JSONDecoder
- **Авторизация:** OAuth 2.0, WebKit
- **Хранение токена:** SwiftKeychainWrapper (Keychain)
- **Загрузка изображений:** Kingfisher
- **Индикаторы загрузки:** ProgressHUD
- **Взаимодействие компонентов:** Delegate Pattern, NotificationCenter, KVO
- **Тестирование:** Unit-тесты, UI-тесты
- **Управление зависимостями:** Swift Package Manager
- **Минимальная версия iOS:** 17.6


<h2 align="center">📱 Скриншоты приложения</h2>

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


