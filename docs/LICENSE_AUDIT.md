# Аудит лицензий и проблемных компонентов

Дата аудита: 02.12.2026. Это техническая проверка, не
юридическая консультация. Перед публикацией нужен финальный
просмотр лицензий и, при необходимости, консультация юриста.

## Исходная сборка

Использован архив `WinVosk-2.2.0-win64.zip`. Внутри:
`LICENSE` (Apache License 2.0), `NOTICE` с записью
`Copyright 2026 PAV`, `THIRD_PARTY_NOTICES.md`, папка
`licenses/` и `README.txt`. Исходников `.py`, git-метаданных и
`requirements.txt` в архиве нет.

Публичный GitHub-репозиторий и тег 2.2.0 по доступному поиску
подтвердить не удалось. Вывод об исходной лицензии сделан по
файлам внутри архива 2.2.0, а не по текущей версии какого-либо
репозитория. Для полной уверенности нужно получить у PAV ссылку
на исходный тег или письменное подтверждение.

## Состояние компонентов

| Компонент | Лицензия | Текст в проекте | Статус |
| --- | --- | --- | --- |
| WinVosk 2.2.0 (PAV) | Apache-2.0 | `LICENSE`, `NOTICE` | есть; сохранить copyright |
| Vosk API 0.3.45 | Apache-2.0 | `licenses/apache-2.0.txt` | есть; добавить attribution Vosk |
| Модель `vosk-model-small-ru-0.22` | Apache-2.0 | отдельного LICENSE в модели нет | подтверждено на alphacephei.com/vosk/models; добавить ссылку и текст Apache |
| PyInstaller 6.22.3 | GPL-2.0-or-later + bundling exception | `licenses/pyinstaller-COPYING.txt` | есть; не менять PyInstaller |
| pyinstaller-hooks-contrib | GPL-2.0-or-later + exception | `licenses/pyinstaller-hooks-contrib-LICENSE.txt` | есть |
| pystray 0.19.5 | LGPL-3.0 | `licenses/pystray-COPYING.txt`, `licenses/pystray-COPYING.LGPL.txt` | **проблема**: вшит в PyInstaller-архив; нужен источник и возможность замены |
| Pillow 12.3.0 | MIT-CMU | `licenses/pillow-LICENSE.txt` | есть |
| sounddevice 0.5.6 | MIT | `licenses/sounddevice-LICENSE.txt` | есть |
| PortAudio | MIT | отдельного текста нет | **добавить** |
| pyperclip 1.11.0 | BSD | `licenses/pyperclip-LICENSE.txt`, AUTHORS | есть |
| pywin32-ctypes | PSF-2.0 | `licenses/pywin32-ctypes-LICENSE.txt` | есть |
| GCC runtime (`libstdc++`, `libgcc`, `libwinpthread`) | GPL-3.0 + GCC Runtime Library Exception | `licenses/gcc-runtime-library-exception.txt` | есть; исключение сохранить |
| CPython (`python314.dll`) | PSF License | `licenses/python-LICENSE.txt` | есть |
| Tcl/Tk | Tcl/Tk terms | `licenses/tcl-tk-license.terms` | есть |
| Kaldi, OpenFst | Apache-2.0 | только упоминание в NOTICE | **добавить полные тексты/уведомления** |
| CLDR | Unicode-3.0 | только упоминание | **добавить уведомление** |
| Space Grotesk, JetBrains Mono | SIL OFL 1.1 | OFL и AUTHORS | есть; шрифты не переименовывать |
| altgraph, pefile | MIT | `licenses/altgraph-LICENSE.txt`, `licenses/pefile-LICENSE.txt` | только build-time; в релиз не входят |

## Дополнительные Python-модули в PYZ

В упакованном `WinVosk.exe` найдены модули, которых нет в
таблице оригинального NOTICE или для которых нет полного
текста лицензии:

- `certifi` — MPL-2.0;
- `charset_normalizer` — MIT;
- `urllib3` — MIT;
- `idna` — BSD-3-Clause;
- `tqdm` — MPL-2.0/MIT;
- `colorama` — BSD-3-Clause;
- `six` — MIT;
- `srt` — MIT;
- `packaging` — Apache-2.0/BSD;
- `setuptools` — MIT.

Нужно либо добавить официальные тексты этих лицензий, либо
удалить неиспользуемые модули из сборки. Не заменять
отсутствующие тексты выдуманными формулировками.

## Главные проблемы до релиза

1. **pystray / LGPL-3.0.** Библиотека вшита в исполняемый файл.
   LGPL требует обеспечить возможность замены/перекомпоновки и
   доступ к исходникам библиотеки. Варианты:
   - заменить pystray собственной реализацией трея на Win32;
   - вынести pystray отдельным устанавливаемым пакетом;
   - предоставить исходники pystray, лицензию и инструкцию по
     пересборке (юридическую достаточность должен подтвердить
     специалист).
2. **Недостающие тексты лицензий** PortAudio, Kaldi/OpenFst,
   CLDR и дополнительных Python-модулей.
3. **Авторство и тег 2.2.0.** В архиве есть `Copyright 2026 PAV`,
   но публичный тег не подтверждён.
4. **Модель.** Она распространяется по Apache-2.0 по официальной
   странице, но в папке модели нет LICENSE. Добавить ссылку,
   attribution и текст Apache.
5. **Название.** Apache-2.0 не даёт прав на товарный знак.
   Использовать `VoskF9` и явную пометку «неофициальная сборка»,
   не выдавать проект за WinVosk от PAV.

## Что обязательно приложить к релизу

- `LICENSE` (Apache-2.0).
- `NOTICE` с оригинальным copyright PAV и нашим уведомлением об
  изменениях.
- `THIRD_PARTY_NOTICES.md`.
- Полные тексты всех лицензий из таблицы выше.
- `README.md` с описанием изменений и дисклеймером.
- `SHA256SUMS` для опубликованных файлов.
- Исходники pystray или инструкцию по замене/пересборке, если
  pystray остаётся в сборке.

## Вывод

Распространение изменённой сборки в целом возможно по Apache-2.0
при сохранении LICENSE/NOTICE, указании изменённых файлов и
полном комплекте сторонних лицензий. Сейчас релиз **не готов**:
блокируют LGPL pystray и отсутствующие тексты лицензий.

## Проверка 03.12.2026

Новых сторонних зависимостей не добавлено. Модуль автоматической пунктуации и исправления вставки использует только стандартную библиотеку Python. Все вопросы из этого аудита (pystray LGPL-3.0, отсутствующие тексты PortAudio, Kaldi/OpenFst, CLDR и дополнительных модулей PYZ, неподтверждённый тег WinVosk 2.2.0, отсутствие LICENSE в папке модели) остаются открытыми и не скрываются. Публикуется только документация, без EXE, DLL и модели.
