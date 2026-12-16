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
| Windows 10/11 | `Hypervault-Setup.exe` (установщик) или `Hypervault-Portable.exe` (без установки) |
| Linux x64 | `Hypervault-Linux.tar.gz` (распакуйте и запустите `Hypervault-Linux/hypervault`) |
| iPhone, iPad, Mac | [finn013.github.io/Hypervault](https://finn013.github.io/Hypervault/) |

Windows-сборки не подписаны: если SmartScreen предупредит, нажмите «Подробнее» → «Выполнить в любом случае».

### ⚠️ Важно! Внимание!
- **Скачивайте Hypervault только отсюда** — из [релизов этого репозитория](https://github.com/Finn013/Hypervault/releases/latest) или с [finn013.github.io/Hypervault](https://finn013.github.io/Hypervault/). Подделка может выглядеть и работать как настоящая программа, но тайком передавать ваш пароль и файлы чужим.
- **Отпечаток кода оригинала: `4102-6DF6-EC74-E321`** (версия 1.0). Он вычисляется заново при каждом запуске из кода программы и показан внизу страницы. Если он другой или появилось предупреждение о коде — не вводите пароль.
- Отпечаток ловит случайные и неумелые правки, но умелая подделка может нарисовать правильное число. Поэтому главное правило — источник загрузки.
- Отпечаток не участвует в шифровании: файлы откроет любая честная версия Hypervault.
- Пароль не восстановить. Забыли пароль — данные потеряны.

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
| Windows 10/11 | `Hypervault-Setup.exe` (installer) or `Hypervault-Portable.exe` (no install) |
| Linux x64 | `Hypervault-Linux.tar.gz` (unpack and run `Hypervault-Linux/hypervault`) |
| iPhone, iPad, Mac | [finn013.github.io/Hypervault](https://finn013.github.io/Hypervault/) |

Windows builds are unsigned: if SmartScreen warns, click “More info” → “Run anyway”.

### ⚠️ Important! Warning!
- **Download Hypervault only from here** — this repository's [releases](https://github.com/Finn013/Hypervault/releases/latest) or [finn013.github.io/Hypervault](https://finn013.github.io/Hypervault/). A fake copy can look and work like the real thing while secretly sending your password and files to someone else.
- **Original code fingerprint: `4102-6DF6-EC74-E321`** (version 1.0). It is recomputed from the program's code on every launch and shown at the bottom of the page. If it differs or a code warning appears, don't enter your password.
- The fingerprint catches accidental and clumsy changes, but a skilled fake can display the right number. So the main rule is where you download it from.
- The fingerprint plays no part in encryption: any genuine version of Hypervault opens your files.
- A lost password cannot be recovered.

---

Основано на идее [Hypervault](https://github.com/hypervault/hypervault.github.io) Калеба Мадригала (Caleb Madrigal).
Based on the idea of [Hypervault](https://github.com/hypervault/hypervault.github.io) by Caleb Madrigal.
