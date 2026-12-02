# Лицензии зависимостей

В этой папке лежат тексты лицензий, перенесённые из оригинального
дистрибутива WinVosk 2.2.0. Они не переписаны и не заменены
сокращёнными формулировками.

## Уже добавлены

- `apache-2.0.txt` — Apache-2.0 (WinVosk, Vosk, Kaldi/OpenFst).
- `pyinstaller-COPYING.txt` — PyInstaller, GPL-2.0-or-later с
  исключением для сборки.
- `pyinstaller-hooks-contrib-LICENSE.txt`.
- `pystray-COPYING.txt`, `pystray-COPYING.LGPL.txt` — LGPL-3.0.
- `pillow-LICENSE.txt` — MIT-CMU.
- `sounddevice-LICENSE.txt` — MIT.
- `pyperclip-LICENSE.txt`, `pyperclip-AUTHORS.txt` — BSD.
- `pywin32-ctypes-LICENSE.txt` — PSF-2.0.
- `gcc-runtime-library-exception.txt` — GCC Runtime Library Exception.
- `python-LICENSE.txt` — PSF.
- `tcl-tk-license.terms` — Tcl/Tk.
- `spacegrotesk-OFL.txt`, `spacegrotesk-AUTHORS.txt` — OFL 1.1.
- `jetbrainsmono-OFL.txt`, `jetbrainsmono-AUTHORS.txt` — OFL 1.1.
- `altgraph-LICENSE.txt`, `pefile-LICENSE.txt` — MIT, build-time.

## Не хватает

Эти тексты нужно добавить перед публикацией бинарного релиза:

- PortAudio — MIT (отдельный `portaudio-LICENSE.txt`).
- Kaldi — полный текст/уведомление Apache-2.0.
- OpenFst — полный текст/уведомление Apache-2.0.
- CLDR — Unicode-3.0.
- `certifi` — MPL-2.0.
- `charset_normalizer` — MIT.
- `urllib3` — MIT.
- `idna` — BSD-3-Clause.
- `tqdm` — MPL-2.0/MIT.
- `colorama` — BSD-3-Clause.
- `six` — MIT.
- `srt` — MIT.
- `packaging` — Apache-2.0/BSD.
- `setuptools` — MIT.
- Модель Vosk — ссылка на Apache-2.0 и attribution
  `vosk-model-small-ru-0.22`.

Не добавляйте вымышленные тексты лицензий. Берите официальные
тексты из исходных пакетов или репозиториев.

## pystray

`pystray` распространяется по LGPL-3.0. Если библиотека остаётся
внутри PyInstaller-архива, нужно обеспечить доступ к её исходникам
и возможность замены/перекомпоновки. Практичный путь — заменить
pystray собственной реализацией трея на Win32. До решения этого
вопроса бинарный релиз не публиковать.