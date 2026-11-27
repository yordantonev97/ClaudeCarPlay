# Кола – табло за iPhone

Уеб приложение за стар iPhone, закрепен в колата: **70% Waze** (жива карта с трафик и сигнали), **20% Spotify** (текуща песен и бутони), **10% време** (Open-Meteo) и часовник.

Адрес: https://yordantonev97.github.io/ClaudeCarPlay/

## Пускане
1. Settings → Pages → Source: **Deploy from a branch**, Branch: `main` / `(root)` → Save.
2. Отвори адреса в Safari на iPhone-а и разреши местоположението.
3. Share → **Add to Home Screen**.

## Spotify
1. https://developer.spotify.com/dashboard → Create app → Web API.
2. Redirect URI: `https://yordantonev97.github.io/ClaudeCarPlay/`
3. Копирай Client ID → в приложението ⚙ → Spotify Client ID → Запази → „Свържи Spotify“.
4. Бутоните за управление изискват Spotify Premium.

## Ограничения
- Вградената карта на Waze не дава гласова навигация. При въведен адрес се отваря приложението Waze, което продължава гласовите указания и във фонов режим.
- iOS не позволява друго приложение да показва истинския CarPlay на екрана на телефона.
