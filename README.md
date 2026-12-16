<p align="center">
  <img src="assets/icon.png" width="128" alt="Hypervault">
</p>

<h1 align="center">Hypervault</h1>

<p align="center">
  Шифрование любых файлов прямо в браузере — в один файл под паролем.<br>
  Encrypt any files right in the browser into one password-protected file.
</p>

<p align="center">
  <a href="https://github.com/Finn013/Hypervault/releases/latest">Скачать / Download</a> ·
  <a href="https://finn013.github.io/Hypervault/">Открыть онлайн / Open online</a>
</p>

---

## 🇷🇺 О приложении

Hypervault шифрует файлы и заметки и упаковывает их в одно хранилище под паролем. Вся программа — один файл `Hypervault.html`: ничего не нужно устанавливать, интернет не нужен, данные никуда не отправляются.

### Возможности
- **AES-256-GCM**, ключ из пароля через **PBKDF2-SHA256 (2 млн итераций)**, своя соль для каждого хранилища.
- Два формата: **HTML-хранилище** (открывается двойным щелчком в любом браузере, до ~500 МБ) и **файл .hvx** для гигабайтов (потоковое шифрование, память не растёт).
- Заметки: текст можно зашифровать без файла — он станет `.txt` внутри хранилища.
- Просмотр картинок и текста прямо на странице после расшифровки, кнопка «Заблокировать».
- **Защита от подмены кода**: Content-Security-Policy с хэшами и отпечаток кода — изменённая копия не запустится или предупредит.
- Русский и английский интерфейс, светлая и тёмная тема.

### Скачать
| Платформа | Файл |
|---|---|
| Любое устройство с браузером | `Hypervault.html` |
| Android 7+ | `Hypervault.apk` |
| iPhone, iPad, Mac | [finn013.github.io/Hypervault](https://finn013.github.io/Hypervault/) |

### Важно
- Пароль не восстановить. Забыли пароль — данные потеряны.
- Отпечаток кода виден внизу страницы. Если он отличается от оригинала, не вводите важные пароли.

---

## 🇬🇧 About

Hypervault encrypts files and notes and packs them into one password-protected vault. The whole program is a single `Hypervault.html` file: nothing to install, no internet needed, nothing is sent anywhere.

### Features
- **AES-256-GCM**, key derived from the password via **PBKDF2-SHA256 (2M iterations)**, unique salt per vault.
- Two formats: **HTML vault** (opens with a double click in any browser, up to ~500 MB) and **.hvx file** for gigabytes (streaming encryption, constant memory).
- Notes: encrypt text without a file — it becomes a `.txt` inside the vault.
- Preview images and text right on the page after decryption; a Lock button.
- **Tamper protection**: Content-Security-Policy with hashes and a code fingerprint — a modified copy won’t start or will warn you.
- Russian and English UI, light and dark theme.

### Download
| Platform | File |
|---|---|
| Any device with a browser | `Hypervault.html` |
| Android 7+ | `Hypervault.apk` |
| iPhone, iPad, Mac | [finn013.github.io/Hypervault](https://finn013.github.io/Hypervault/) |

### Important
- A lost password cannot be recovered.
- The code fingerprint is shown at the bottom of the page. If it differs from the original, don’t enter important passwords.

---

Основано на идее [Hypervault](https://github.com/hypervault/hypervault.github.io) Калеба Мадригала (Caleb Madrigal).
Based on the idea of [Hypervault](https://github.com/hypervault/hypervault.github.io) by Caleb Madrigal.
