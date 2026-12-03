# VoskF9

[Русский](#русский) | [English](#english)

---

<a id="русский"></a>

## Русский

**VoskF9 — офлайн-голосовой ввод для Windows.** Неофициальная
модификация WinVosk 2.2.0: удержание F9 записывает речь, отпускание
останавливает запись, распознанный русский текст автоматически
вставляется в активное окно.

Распознавание выполняется локально движком Vosk. Аудио не
отправляется в облачные сервисы, приложение не открывает сетевых
соединений.

> **Это неофициальная сборка.** Она не связана с автором
> оригинального WinVosk (PAV) и не одобрена им. Оригинальный
> WinVosk распространяется по Apache License 2.0; авторство
> оригинального проекта не присваивается.

### Скачать

Последний релиз: [VoskF9 v1.0.0 для Windows 10 (64-бит)](https://github.com/Adgjm777/VoskF9/releases/tag/v1.0.0). Прямая ссылка на ZIP: <https://github.com/Adgjm777/VoskF9/releases/download/v1.0.0/VoskF9-v1.0.0-win64.zip>. В ZIP входят программа, русская модель Vosk, необходимые DLL, лицензии и инструкция по запуску. SHA-256 архива: `3830DDCBF03C8A3D81316E3D297459C6740CE7BE8D329C75726EBA25DE8C8E41`.

VoskF9 подходит для голосового ввода Windows 10, голосового набора текста и диктовки в браузере, ChatGPT, Блокноте и других приложениях. Распознавание русской речи выполняется офлайн.

### Возможности

Реализовано и проверено:

- локальное распознавание русской речи через Vosk, без облака;
- Windows 10 (64-бит), микрофон;
- удержание F9 — запись, отпускание F9 — остановка и вставка;
- автоматическая вставка текста в активное окно;
- работа с разными Windows-приложениями;
- заглавная буква в начале фразы;
- автоматическая пунктуация: точка в конце, запятые в типовых
  конструкциях, вопросительный знак для вопросительных фраз,
  восклицательный знак в очевидных случаях;
- фоновый режим через системный трей;
- сохранение пользовательских настроек (`settings.json`) и
  словаря собственных слов (`phrases.txt`);
- защита от вставки пустого текста и от дублирования предыдущей
  фразы механизмом вставки.

### Пунктуация

Пунктуация выполняется локально, без сетевых вызовов и сторонних
библиотек. Правила намеренно осторожные:

- заглавная буква в начале фразы и после `.`, `!`, `?`;
- точка в конце обычной фразы;
- вопросительный знак, если фраза начинается с вопросительного
  слова (что, кто, где, когда, куда, откуда, почему, зачем, как,
  сколько, какой, разве, неужели) или содержит явный вопрос;
- восклицательный знак только для очевидных случаев (привет,
  здравствуйте, спасибо, ура и т. п.);
- запятые в типовых конструкциях: после вводного слова в начале,
  перед «пожалуйста», «но», «а», «чтобы», «если», перед
  «который/которая/которые», перед «потому что», «так как», перед
  «как» и «что» после глаголов речи и мысли, перед «можно ли» и
  подобными.

Слова не меняются, текст не сокращается и не перефразируется.
Отдельное исключение — имя в контексте «зовут …»: формы «витали»,
«виталии», «виталия», «виталию», «виталий» приводятся к «Виталий»
только сразу после слова «зовут».

Пунктуацию можно выключить файлом `punct.json` рядом с EXE:

```json
{"enabled": false}
```

Если файла нет, пунктуация включена. Переменная окружения
`VOSKF9_PUNCT=0` выключает её независимо от файла.

Автоматическая пунктуация — это правила обработки текста, а не
грамматический анализатор: идеальная расстановка знаков не
гарантируется.

### Системные требования

- Windows 10 (64-бит); другие версии Windows не проверялись;
- рабочий микрофон;
- русская модель Vosk `vosk-model-small-ru-0.22` (входит в релизный
  ZIP; в Git-репозитории модели нет);
- свободное место под модель и журналы.

### Установка и запуск

1. Скачайте `VoskF9-v1.0.0-win64.zip` со страницы Releases.
2. Распакуйте архив целиком: `WinVosk.exe` ищет модель и пишет
   журналы рядом с собой.
3. Запустите `WinVosk.exe` из распакованной папки.
4. Значок появится в системном трее.
5. Удерживайте F9, говорите, отпустите F9 — текст вставится в
   активное окно.
6. Настройки хранятся в `settings.json`, собственные слова — в
   `phrases.txt` (пример: `phrases.example.txt`).

В Git-репозитории бинарных файлов нет. Готовая сборка с EXE, DLL
и моделью Vosk публикуется отдельно в разделе Releases.

### Известные ограничения

- Качество распознавания зависит от микрофона, дикции, фонового
  шума и словаря; отдельные слова могут распознаваться неправильно.
- Автоматическая пунктуация не гарантирует идеальную грамматику:
  сложные конструкции и имена собственные могут размечаться
  неверно.
- Vosk иногда делит одну фразу на несколько сегментов; из-за этого
  в тексте возможны повторы отдельных слов.
- Проект находится в стадии доработки; идеальное распознавание не
  обещается.
- Это неофициальная модификация WinVosk 2.2.0, а не оригинальный
  WinVosk.
- Модель Vosk в репозиторий не включена.

### Происхождение проекта и лицензии

- Оригинальный WinVosk 2.2.0: copyright 2026 PAV, Apache License 2.0.
- Vosk API и модель Vosk: Apache License 2.0.
- Изменения VoskF9: горячая клавиша F9 по умолчанию, поддержка
  одиночной клавиши, модуль локальной пунктуации и правки механизма
  живой вставки.
- Полный текст лицензии: [LICENSE](LICENSE).
- Уведомления об изменениях: [NOTICE](NOTICE).
- Сторонние компоненты: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Аудит лицензий и состав компонентов: [docs/LICENSE_AUDIT.md](docs/LICENSE_AUDIT.md).
- Заметки об исходном коде: [docs/SOURCE_NOTES.md](docs/SOURCE_NOTES.md).

В версии 1.0.0 LGPL-компонент `pystray` удалён из сборки и заменён
собственной реализацией системного трея на Win32. Лицензионный
аудит, состав компонентов и полные тексты лицензий приведены в
[docs/LICENSE_AUDIT.md](docs/LICENSE_AUDIT.md), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
и папке [licenses/](licenses/). Это техническая проверка, а не
юридическая консультация. Извлечённый из `WinVosk.exe` байткод
не выдаётся за оригинальные исходники.

### Об авторе

Я занимаюсь созданием собственных программных решений, автоматизацией
задач и разработкой инструментов с использованием современных
ИИ-технологий.

В работе использую ИИ-инструменты для анализа, написания и доработки
кода, но самостоятельно определяю задачи, архитектурные требования,
проверяю результаты и тестирую готовые решения.

### Сотрудничество и предложения о работе

Открыт к сотрудничеству, совместным проектам и предложениям о
работе в сфере разработки программного обеспечения.

Интересуют направления:

- разработка Windows-приложений и полезных утилит;
- автоматизация задач и рабочих процессов;
- создание инструментов на основе искусственного интеллекта;
- интеграция API и разработка ботов;
- разработка и доработка веб-приложений;
- поиск практических решений для реальных задач бизнеса и
  пользователей;
- интересные технические задачи и совместные проекты.

### Контакты

- Telegram: <https://t.me/vitaliihihi>
- MAX: <https://web.max.ru/185928562>
- GitHub: <https://github.com/Adgjm777>

Telegram и MAX — основные каналы связи по вопросам проекта,
сообщениям об ошибках и предложениям о сотрудничестве. WhatsApp
в проекте не используется.

### Отличия от WinVosk 2.2.0

| Что | WinVosk 2.2.0 | VoskF9 |
| --- | --- | --- |
| Горячая клавиша по умолчанию | `Win+Ctrl+Right` или `Alt+Win` | `F9` |
| Одиночная клавиша без модификатора | не поддерживалась | поддерживается |
| Автоматическая пунктуация | нет | локальные правила, отключаются |
| Заглавная буква в начале фразы | нет | есть |
| Перепечатывание фразы при вставке | при коррекции слов | сведено к минимуму |
| Трей, live typing, Unicode-вставка | есть | сохранены |
| Движок и русская модель Vosk | Vosk | те же, без замены |

Подробности: [docs/CHANGES.md](docs/CHANGES.md).

### Статус репозитория

В Git-репозитории только документация, авторские сведения и
лицензионные материалы. Бинарные файлы публикуются в GitHub
Releases. В репозитории нет:

- `WinVosk.exe` и других исполняемых файлов;
- модели Vosk;
- DLL и прочих бинарных артефактов;
- пользовательских настроек, словарей и журналов.

---

<a id="english"></a>

## English

**VoskF9 is offline voice input for Windows.** It is an unofficial
modification of WinVosk 2.2.0: hold F9 to record, release F9 to stop,
and the recognised Russian text is typed into the active window
automatically.

Recognition runs locally on the Vosk engine. Audio is never sent to
cloud services and the application opens no network connections.

> **This is an unofficial build.** It is not affiliated with, or
> endorsed by, the author of the original WinVosk (PAV). The original
> WinVosk is distributed under the Apache License 2.0, and authorship
> of the original project is not claimed here.

### Download

Latest release: [VoskF9 v1.0.0 for Windows 10 (64-bit)](https://github.com/Adgjm777/VoskF9/releases/tag/v1.0.0). Direct ZIP link: <https://github.com/Adgjm777/VoskF9/releases/download/v1.0.0/VoskF9-v1.0.0-win64.zip>. The ZIP includes the application, the Russian Vosk model, the required DLLs, licence texts and a first-run guide. Archive SHA-256: `3830DDCBF03C8A3D81316E3D297459C6740CE7BE8D329C75726EBA25DE8C8E41`.

VoskF9 is intended for offline voice typing for Windows, Russian speech recognition, speech-to-text and voice dictation in browsers, ChatGPT, Notepad and other applications.

### Features

Implemented and verified:

- local Russian speech recognition with Vosk, no cloud;
- Windows 10 (64-bit) and a microphone;
- hold F9 to record, release F9 to stop and insert;
- automatic insertion of the text into the active window;
- works with different Windows applications;
- a capital letter at the start of a phrase;
- automatic punctuation: a full stop at the end, commas in typical
  constructions, a question mark for questions, an exclamation mark
  in obvious cases;
- background operation through the system tray;
- user settings (`settings.json`) and a custom word list
  (`phrases.txt`) are preserved;
- protection against empty text and against the insertion mechanism
  duplicating the previous phrase.

### Punctuation

Punctuation is local: no network calls, no third-party libraries. The
rules are deliberately conservative:

- a capital letter at the start of a phrase and after `.`, `!`, `?`;
- a full stop at the end of an ordinary phrase;
- a question mark when the phrase starts with a question word
  (что, кто, где, когда, куда, откуда, почему, зачем, как, сколько,
  какой, разве, неужели) or clearly asks a question;
- an exclamation mark only in obvious cases (привет, здравствуйте,
  спасибо, ура and the like);
- commas in typical constructions: after an introductory word at the
  start, before «пожалуйста», «но», «а», «чтобы», «если», before
  «который/которая/которые», before «потому что», «так как», before
  «как» and «что» after verbs of speech and thought, before
  «можно ли» and similar.

Words are not changed, and the text is not shortened or rephrased.
The single exception is the name in the “зовут …” context: the forms
«витали», «виталии», «виталия», «виталию», «виталий» become
«Виталий» only immediately after the word «зовут».

Punctuation can be turned off with a `punct.json` file next to the
EXE:

```json
{"enabled": false}
```

If the file is absent, punctuation is enabled. The environment
variable `VOSKF9_PUNCT=0` disables it regardless of the file.

Automatic punctuation is text processing, not a grammar analyser:
perfect punctuation is not guaranteed.

### System requirements

- Windows 10 (64-bit); other Windows versions have not been tested;
- a working microphone;
- the Russian Vosk model `vosk-model-small-ru-0.22` (included in the
  release ZIP; not stored in the Git repository);
- free disk space for the model and logs.

### Installation and first run

1. Download `VoskF9-v1.0.0-win64.zip` from the Releases page.
2. Unpack the whole archive: `WinVosk.exe` looks for the model and
   writes its logs next to itself.
3. Start `WinVosk.exe` from the unpacked folder.
4. The icon appears in the system tray.
5. Hold F9, speak, release F9 — the text is inserted into the active
   window.
6. Settings live in `settings.json`, custom words in `phrases.txt`
   (example: `phrases.example.txt`).

The Git repository contains no binary files. The ready-to-use build
with the EXE, DLLs and Vosk model is published separately in GitHub
Releases.

### Known limitations

- Recognition quality depends on the microphone, pronunciation,
  background noise and vocabulary; individual words may be
  recognised incorrectly.
- Automatic punctuation does not guarantee perfect grammar: complex
  sentences and proper names may be punctuated incorrectly.
- Vosk sometimes splits one phrase into several segments, which may
  produce repeated words in the text.
- The project is a work in progress; perfect recognition is not
  promised.
- This is an unofficial modification of WinVosk 2.2.0, not the
  original WinVosk.
- The Vosk model is not included in the repository.

### Project origin and licences

- Original WinVosk 2.2.0: copyright 2026 PAV, Apache License 2.0.
- Vosk API and the Vosk model: Apache License 2.0.
- VoskF9 changes: F9 as the default hotkey, single-key support, the
  local punctuation module and fixes to the live typing mechanism.
- Full licence text: [LICENSE](LICENSE).
- Change notices: [NOTICE](NOTICE).
- Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Licence audit and component inventory: [docs/LICENSE_AUDIT.md](docs/LICENSE_AUDIT.md).
- Notes on the source code: [docs/SOURCE_NOTES.md](docs/SOURCE_NOTES.md).

In version 1.0.0 the LGPL-licensed `pystray` component was removed
from the build and replaced with an original Win32 system-tray
implementation. The licence audit, component inventory and full licence
texts are in [docs/LICENSE_AUDIT.md](docs/LICENSE_AUDIT.md),
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [licenses/](licenses/).
This is a technical review, not legal advice. Bytecode extracted from
`WinVosk.exe` is not presented as the original source code.

### About the author

The VoskF9 changes were made by Vitalii Moskalev, GitHub:
<https://github.com/Adgjm777>. See [AUTHORSHIP.md](AUTHORSHIP.md) for details.

I build my own software solutions, automate tasks and develop tools
using modern AI technologies.

I use AI tools for analysis, drafting and refining code, but I define
the tasks, set architectural requirements, verify the results and test
the finished solutions myself.

### Collaboration and job offers

I am open to collaboration, joint projects and job offers in software
development.

Areas of interest:

- Windows applications and useful utilities;
- task and workflow automation;
- tools built on artificial intelligence;
- API integration and bot development;
- web application development and improvement;
- practical solutions for real business and user problems;
- interesting technical challenges and joint projects.

### Contact

- Telegram: <https://t.me/vitaliihihi>
- MAX: <https://web.max.ru/185928562>
- GitHub: <https://github.com/Adgjm777>

Telegram and MAX are the primary channels for project questions, bug
reports and collaboration proposals. WhatsApp is not used in this
project.

### Differences from WinVosk 2.2.0

| Item | WinVosk 2.2.0 | VoskF9 |
| --- | --- | --- |
| Default hotkey | `Win+Ctrl+Right` or `Alt+Win` | `F9` |
| Single key without a modifier | not supported | supported |
| Automatic punctuation | no | local rules, can be disabled |
| Capital letter at the start of a phrase | no | yes |
| Phrase retyping during insertion | on word corrections | reduced to a minimum |
| Tray, live typing, Unicode insertion | present | preserved |
| Engine and Russian Vosk model | Vosk | the same, not replaced |

Details: [docs/CHANGES.md](docs/CHANGES.md).

### Repository status

The Git repository contains documentation, authorship information and
licence materials only. Binary files are published in GitHub
Releases. The repository does not contain:

- `WinVosk.exe` or any other executables;
- the Vosk model;
- DLLs or other binary artefacts;
- user settings, dictionaries or logs.