# Авторство VoskF9 / VoskF9 authorship

[Русский](#русский) | [English](#english)

---

<a id="русский"></a>

## Русский

### Статус проекта

VoskF9 — неофициальная модификация WinVosk 2.2.0 для Windows.
Проект не связан с автором оригинального WinVosk (PAV) и не
одобрен им. Оригинальный WinVosk распространяется по Apache
License 2.0; его авторство остаётся за первоначальным
разработчиком.

Официальный репозиторий VoskF9:
<https://github.com/Adgjm777/VoskF9>

### Автор доработок

Доработки VoskF9 выполнены Виталием Москалёвым
(Vitalii Moskalev), GitHub: <https://github.com/Adgjm777>.

### Что сделано в VoskF9

- горячая клавиша F9 для голосового ввода: удержание записывает
  речь, отпускание останавливает запись;
- автоматическая расстановка знаков препинания локальными
  правилами, без сетевых запросов;
- обработка заглавных букв в начале фразы и после знаков конца
  предложения;
- исправление механизма обновления и вставки текста, чтобы
  добавление пунктуации не вызывало перепечатывание всей фразы;
- интеграция перечисленных изменений в сборку VoskF9;
- в версии 1.0.0 — замена библиотеки трея pystray (LGPL-3.0) на
  собственную реализацию системного трея на Win32, чтобы убрать
  LGPL-компонент из распространяемого бинарного архива.

### Границы авторства

Автор VoskF9 не заявляет исключительных прав на оригинальный
WinVosk, движок Vosk, модель Vosk, Kaldi, OpenFst, CLDR, PortAudio,
Python, Tcl/Tk, OpenSSL, PyInstaller, Pillow, sounddevice и другие
сторонние компоненты. Права на них принадлежат их
правообладателям. Сведения об авторстве и лицензиях сторонних
компонентов сохранены в `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`
и папке `licenses/`.

Изменения VoskF9 распространяются на условиях Apache License 2.0
как часть проекта. При копировании, распространении или создании
производных сборок необходимо сохранять сведения об авторстве
оригинального WinVosk, автора доработок VoskF9 и сторонних
компонентов в объёме, требуемом применимыми лицензиями.

### Контакты

- Telegram: <https://t.me/vitaliihihi>
- MAX: <https://web.max.ru/185928562>

Telegram и MAX — основные каналы связи по вопросам проекта,
сообщениям об ошибках и предложениям о сотрудничестве.

---

<a id="english"></a>

## English

### Project status

VoskF9 is an unofficial modification of WinVosk 2.2.0 for Windows.
It is not affiliated with or endorsed by the author of the original
WinVosk (PAV). The original WinVosk is distributed under the Apache
License 2.0, and its authorship remains with the original developer.

Official VoskF9 repository:
<https://github.com/Adgjm777/VoskF9>

### Author of the VoskF9 changes

The VoskF9 changes were made by Vitalii Moskalev, GitHub:
<https://github.com/Adgjm777>.

### What VoskF9 adds

- the F9 hotkey for voice input: hold to record, release to stop;
- automatic punctuation using local rules, with no network requests;
- capital letters at the start of a phrase and after sentence-ending
  punctuation;
- a fix for text updating and insertion so that adding punctuation no
  longer retypes the whole phrase;
- integration of these changes into the VoskF9 build;
- in version 1.0.0, replacement of the pystray tray library
  (LGPL-3.0) with an original Win32 system-tray implementation, so the
  distributed binary archive contains no LGPL component.

### Scope of authorship

The VoskF9 author claims no exclusive rights to the original WinVosk,
the Vosk engine, the Vosk model, Kaldi, OpenFst, CLDR, PortAudio,
Python, Tcl/Tk, OpenSSL, PyInstaller, Pillow, sounddevice or any
other third-party component. Their rights belong to their respective
owners. Third-party authorship and licence information is preserved
in `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md` and the `licenses/`
folder.

The VoskF9 changes are distributed under the Apache License 2.0 as
part of this project. When copying, redistributing or creating
derivative builds, the authorship notices for the original WinVosk,
the VoskF9 author and third-party components must be retained to the
extent required by the applicable licences.

### Contact

- Telegram: <https://t.me/vitaliihihi>
- MAX: <https://web.max.ru/185928562>

Telegram and MAX are the primary channels for project questions, bug
reports and collaboration proposals.