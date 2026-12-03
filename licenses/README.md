# Лицензии зависимостей

В этой папке лежат тексты лицензий, перенесённые из оригинального
дистрибутива WinVosk 2.2.0, официальных пакетов Python и
официальных репозиториев компонентов. Они не переписаны и не
заменены сокращёнными формулировками.

## Основные лицензии

- `apache-2.0.txt` — Apache-2.0: WinVosk, Vosk, Kaldi, OpenFst,
  OpenSSL, изменения VoskF9.
- `gpl-3.0.txt` — GPL-3.0: текст для GCC runtime.
- `gcc-runtime-library-exception.txt` — GCC Runtime Library Exception.
- `unicode-3.0.txt` — Unicode License v3 для CLDR.
- `python-LICENSE.txt` — PSF-2.0 и включённые уведомления CPython.
- `tcl-tk-license.terms` — Tcl/Tk.
- `openssl-LICENSE.txt`, `openssl-NOTICE.txt` — Apache-2.0 и
  attribution для OpenSSL 3.0.18.
- `microsoft-vcruntime-NOTICE.txt` — условия распространения
  Microsoft Visual C++ Runtime.
- `portaudio-LICENSE.txt` — MIT для PortAudio.
- `zlib-LICENSE.txt` — Zlib.
- `liblzma-COPYING.txt` — 0BSD для liblzma/XZ Utils.

## Python-пакеты

- `certifi-LICENSE.txt` — MPL-2.0.
- `charset_normalizer-LICENSE.txt` — MIT.
- `urllib3-LICENSE.txt` — MIT.
- `idna-LICENSE.md` — BSD-3-Clause.
- `tqdm-LICENCE` — MPL-2.0 AND MIT.
- `colorama-LICENSE.txt` — BSD-3-Clause.
- `six-LICENSE.txt` — MIT.
- `srt-LICENSE.txt` — MIT.
- `packaging-LICENSE`, `packaging-LICENSE.APACHE`,
  `packaging-LICENSE.BSD` — Apache-2.0/BSD-2-Clause.
- `setuptools-LICENSE.txt` — MIT.
- `cffi-LICENSE.txt` — MIT.
- `pillow-LICENSE.txt` — MIT-CMU.
- `sounddevice-LICENSE.txt` — MIT.
- `pyperclip-LICENSE.txt`, `pyperclip-AUTHORS.txt` — BSD.
- `pywin32-ctypes-LICENSE.txt` — PSF-2.0.
- `pyinstaller-COPYING.txt`,
  `pyinstaller-hooks-contrib-LICENSE.txt` — PyInstaller и hooks.
- `altgraph-LICENSE.txt`, `pefile-LICENSE.txt` — MIT, только
  инструменты сборки.

## Шрифты

- `spacegrotesk-OFL.txt`, `spacegrotesk-AUTHORS.txt` — OFL 1.1.
- `jetbrainsmono-OFL.txt`, `jetbrainsmono-AUTHORS.txt` — OFL 1.1.

## pystray

`pystray` 0.19.5 (LGPL-3.0) был частью оригинального WinVosk 2.2.0.
В VoskF9 1.0.0 он удалён из бинарной сборки и заменён собственной
реализацией системного трея на Win32. Файлы `pystray-COPYING.txt` и
`pystray-COPYING.LGPL.txt` сохранены как исторические материалы и
не относятся к составу релизного ZIP.

Полный разбор состава и условий распространения:
`docs/LICENSE_AUDIT.md` и `THIRD_PARTY_NOTICES.md`.