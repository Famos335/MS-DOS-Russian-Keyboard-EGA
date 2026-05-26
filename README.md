# MS-DOS Russian Keyboard and EGA Files Archive

> Архив системных файлов MS-DOS для русской клавиатуры, кодовых страниц EGA и настройки отображения.

[![Archive](https://img.shields.io/badge/type-system%20files-2f80ed)](#содержимое)
[![Platform](https://img.shields.io/badge/platform-MS--DOS-lightgrey)](#как-использовать)
[![Status](https://img.shields.io/badge/status-preserved-yellow)](#дисклеймер)

## О репозитории

Репозиторий сохраняет небольшой комплект DOS-файлов, связанных с клавиатурой, кодовыми страницами и отображением: `KEYB.COM`, `KEYBOARD.SYS`, `KEYBRD*.SYS`, `DISPLAY.SYS`, `EGA*.CPI`, `MODE.COM`.

Такие файлы обычно использовались в `CONFIG.SYS` и `AUTOEXEC.BAT` для настройки национальных раскладок и кодовых страниц в MS-DOS.

## Содержимое

| Файл | Назначение |
| --- | --- |
| `KEYB.COM` | DOS-команда настройки клавиатуры |
| `KEYBOARD.SYS`, `KEYBRD*.SYS` | файлы раскладок клавиатуры |
| `DISPLAY.SYS` | драйвер отображения/code page support |
| `EGA.CPI`, `EGA2.CPI`, `EGA3.CPI` | EGA code page information |
| `MODE.COM` | DOS-команда настройки устройств/кодовых страниц |

Подробная карта файлов находится в [`FILES.md`](FILES.md).

## Структура

```text
.
├── CHECKSUMS.txt
├── FILES.md
├── README.md
└── MS-DOS Russian Keyboard and EGA/
    ├── DISPLAY.SYS
    ├── EGA.CPI
    ├── EGA2.CPI
    ├── EGA3.CPI
    ├── KEYB.COM
    ├── KEYBOARD.SYS
    ├── KEYBRD2.SYS
    ├── KEYBRD3.SYS
    ├── KEYBRD4.SYS
    └── MODE.COM
```

## Как использовать

1. Используйте комплект только в DOSBox, виртуальной машине или на восстановительной DOS-системе.
2. Перед использованием проверьте файлы по [`CHECKSUMS.txt`](CHECKSUMS.txt).
3. Не заменяйте системные файлы рабочей системы без резервной копии.

## Контрольные суммы

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "MS-DOS Russian Keyboard and EGA\KEYB.COM"
```

Полный список SHA-256 находится в [`CHECKSUMS.txt`](CHECKSUMS.txt).

## Дисклеймер

Репозиторий является архивной копией старых системных файлов. Все права на MS-DOS и связанные компоненты принадлежат их законным правообладателям.
