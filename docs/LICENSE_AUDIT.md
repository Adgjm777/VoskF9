# Аудит лицензий и состава бинарного релиза

Дата аудита: 03.12.2026. Проверка выполнена по фактическим файлам
основной сборки `C:\WinVosk\WinVosk-2.2.0-win64` и по релизной
сборке VoskF9 1.0.0. Это технический аудит, а не юридическая
консультация. Перед коммерческим распространением желательна
проверка юристом.

## Исходная и релизная сборка

- Исходный EXE: `WinVosk.exe`, SHA-256
  `85A2222063B85CED5F1440B68964A2C9AAB65372B90655655F54AACF40DDDF58`.
- Релизный EXE VoskF9 1.0.0: SHA-256
  `58B2365280D38FBE7488B6C4CEA4D8A57409397D846F13427FDCFBA660D0CD2A`.
- Отличие релизного EXE от исходного: из PyInstaller-архива удалён
  `pystray` (LGPL-3.0), вместо него добавлен собственный модуль
  системного трея на Win32. Остальные модули и модель не заменялись.
- Модель: `vosk-model-small-ru-0.22`, распространяется отдельно в
  релизном ZIP без изменений.

## Компоненты релизного ZIP

| Компонент | Версия | Правообладатель | Лицензия | Условия и уведомления |
| --- | --- | --- | --- | --- |
| WinVosk | 2.2.0 | PAV, copyright 2026 | Apache-2.0 | `LICENSE`, `NOTICE`; авторство оригинала сохранено |
| VoskF9 changes | 1.0.0 | Виталий Москалёв | Apache-2.0 | `AUTHORSHIP.md`, `NOTICE`; авторство оригинала не присваивается |
| Vosk API | 0.3.45 | Alpha Cephei Inc | Apache-2.0 | `licenses/apache-2.0.txt`; attribution в `NOTICE` |
| Vosk model `vosk-model-small-ru-0.22` | 0.22 | Alpha Cephei Inc | Apache-2.0 | отдельного LICENSE в архиве модели нет; ссылка на официальную страницу и текст Apache приложены |
| Kaldi | в составе `libvosk.dll` | Kaldi contributors | Apache-2.0 | статически связан upstream; текст Apache приложен |
| OpenFst | в составе `libvosk.dll` | OpenFst contributors | Apache-2.0 | статически связан upstream; текст Apache приложен |
| Unicode CLDR | в составе `libvosk.dll` | Unicode, Inc. | Unicode-3.0 | `licenses/unicode-3.0.txt`; attribution only |
| PortAudio | binaries из sounddevice 0.5.6 | Ross Bencina, Phil Burk | MIT | `licenses/portaudio-LICENSE.txt` |
| Python / CPython | 3.14.2 | Python Software Foundation | PSF-2.0 | `licenses/python-LICENSE.txt`; включает уведомления для bzip2, libffi и zstd |
| Tcl/Tk | 8.6.15 | Regents of the University of California и другие | Tcl/Tk terms | `licenses/tcl-tk-license.terms` |
| OpenSSL (`libcrypto-3.dll`, `libssl-3.dll`) | 3.0.18 | The OpenSSL Project Authors | Apache-2.0 | `licenses/openssl-LICENSE.txt`, `licenses/openssl-NOTICE.txt` |
| zlib (`zlib1.dll`) | 1.3.1 | Jean-loup Gailly, Mark Adler | Zlib | `licenses/zlib-LICENSE.txt` |
| libffi (`libffi-8.dll`) | версия в DLL не указана | Anthony Green, Red Hat и другие | MIT | текст включён в `licenses/python-LICENSE.txt` |
| cffi / `_cffi_backend` | 2.0.0 | Armin Rigo, Maciej Fijalkowski | MIT | `licenses/cffi-LICENSE.txt` |
| liblzma / `_lzma.pyd` | версия в DLL не указана | XZ Utils contributors | 0BSD | `licenses/liblzma-COPYING.txt` |
| bzip2 / `_bz2.pyd` | 1.0.8 | Julian R Seward | BSD-подобная | текст в `licenses/python-LICENSE.txt` |
| zstd / `_zstd.pyd` | версия в DLL не указана | Meta Platforms и участники | BSD-3-Clause | текст в `licenses/python-LICENSE.txt` |
| GCC runtime (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll`) | версия в DLL не указана | GCC contributors | GPL-3.0 + GCC Runtime Library Exception | `licenses/gpl-3.0.txt`, `licenses/gcc-runtime-library-exception.txt`; исключение разрешает распространение runtime с независимой программой |
| Microsoft Visual C++ Runtime (`VCRUNTIME140.dll`, `VCRUNTIME140_1.dll`) | 14.42.34438.0 | Microsoft Corporation | проприетарная лицензия Microsoft | распространяется как redistributable вместе с приложением; `licenses/microsoft-vcruntime-NOTICE.txt`; отдельный открытый текст лицензии не применяется |
| PyInstaller bootloader | 6.22.3 | PyInstaller Development Team | GPL-2.0-or-later + bootloader exception | `licenses/pyinstaller-COPYING.txt` |
| Pillow / `_imaging*.pyd` | 12.3.0 | Pillow contributors | MIT-CMU | `licenses/pillow-LICENSE.txt`; включает уведомления встроенных библиотек |
| sounddevice | 0.5.6 | Matthias Geier | MIT | `licenses/sounddevice-LICENSE.txt` |
| pyperclip | 1.11.0 | Al Sweigart | BSD | `licenses/pyperclip-LICENSE.txt` |
| pywin32-ctypes | 0.2.3 | David Cournapeau и участники | PSF-2.0 | `licenses/pywin32-ctypes-LICENSE.txt` |
| certifi | 2026.07.22 | Kenneth Reitz и участники | MPL-2.0 | `licenses/certifi-LICENSE.txt` |
| charset_normalizer (включая `cd`/`md` pyd) | 3.5.2 | Ahmed TAHRI | MIT | `licenses/charset_normalizer-LICENSE.txt` |
| urllib3 | 2.8.0 | Andrey Petrov и участники | MIT | `licenses/urllib3-LICENSE.txt` |
| idna | 3.20 | Kim Davies | BSD-3-Clause | `licenses/idna-LICENSE.md` |
| tqdm | 4.67.1 | tqdm developers | MPL-2.0 AND MIT | `licenses/tqdm-LICENCE` |
| colorama | 0.4.6 | Jonathan Hartley | BSD-3-Clause | `licenses/colorama-LICENSE.txt` |
| six | 1.17.0 | Benjamin Peterson | MIT | `licenses/six-LICENSE.txt` |
| srt | 3.5.3 | Chris Down | MIT | `licenses/srt-LICENSE.txt` |
| packaging | 26.3 | Python Packaging Authority | Apache-2.0 OR BSD-2-Clause | `licenses/packaging-LICENSE*` |
| setuptools | 80.9.0 | Python Packaging Authority | MIT | `licenses/setuptools-LICENSE.txt` |
| pyinstaller-hooks-contrib | 2026.8 | PyInstaller Development Team | GPL-2.0-or-later + exception | только этап сборки; в релизный ZIP не входит |
| Space Grotesk | 2.000 | Florian Karsten | SIL OFL 1.1 | `licenses/spacegrotesk-OFL.txt`, AUTHORS |
| JetBrains Mono | 2.304 | JetBrains | SIL OFL 1.1 | `licenses/jetbrainsmono-OFL.txt`, AUTHORS |

## Компонент, который был проблемой

`pystray` 0.19.5 распространяется по LGPL-3.0. В WinVosk 2.2.0 он
был вшит в PyInstaller-архив, а исходников приложения для
перекомпоновки не было. В VoskF9 1.0.0 `pystray` и все его
подмодули удалены из PYZ; вместо них используется оригинальный
модуль `pystray`-совместимого API на Win32, написанный для VoskF9.
В релизном ZIP кода pystray нет. Тексты pystray оставлены в
репозитории только как исторические материалы.

## Ограничения аудита

- Точные версии некоторых бинарных библиотек не указаны в DLL
  (`libffi`, GCC runtime, Kaldi/OpenFst/CLDR внутри `libvosk.dll`).
  Их лицензии подтверждены по составу сборки и официальным
  источникам, но версия не выдумывается.
- Текст лицензии Microsoft Visual C++ Runtime не является
  open-source текстом; файлы распространяются как официальный
  redistributable Microsoft в составе приложения.
- Полные тексты лицензий приложены в папке `licenses/` релизного
  ZIP. Оригинальные `LICENSE` и `NOTICE` WinVosk сохранены.
- Аудит не заменяет юридическую консультацию.

## Вывод

По фактическому составу релизного ZIP после удаления `pystray`
остались Apache-2.0, MIT, BSD, PSF, Tcl/Tk, Zlib, 0BSD, Unicode-3.0
и GPL-3.0 с GCC Runtime Library Exception. Явных запретов на
распространение бинарного архива в этих условиях не выявлено.
Обязательные тексты и уведомления приложены; модель Vosk
распространяется по Apache-2.0. Бинарный релиз можно публиковать
как неофициальную сборку VoskF9 с сохранением авторства WinVosk.