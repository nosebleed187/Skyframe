# Переменные

**Черновик** · Сверено с Figma 13 декабря 2026 года. [Файл Skyframe](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=74-62)

В Figma 186 локальных переменных. В документации путь записан через точку. Например, `background.brand-solid` соответствует `background/brand-solid` в коллекции theme.

| Коллекция | Количество | Режимы | Что меняется |
|---|---:|---|---|
| theme | 100 | daylight, moonlight | [Цвета поверхностей, текста и обводок, эффекты](color-palette.md) |
| device | 82 | mobile, tablet-portrait, tablet-landscape, desktop | Размер экрана, сетка, шкалы и типографика |
| platform | 4 | android, apple, web | Размеры телефона и стороны планшета |

## Как переключить экран

Выберите родительский фрейм и задайте режимы коллекций. Например, для iPhone выберите mobile и apple. Фрейм с привязками ниже получит ширину 375 px и минимальную высоту 812 px. При смене device на tablet-portrait платформа останется apple, а размеры станут 744 × 1133 px.

1. Свяжите Width с `size-class.width` из device.
2. Для растущего по содержимому фрейма Auto Layout задайте Min height через `size-class.min-height`. Минимум не ограничивает рост. Для фиксированного экрана эту переменную можно привязать к Height.
3. Примените стиль `grid/adaptive`. При смене режима проверьте поля и колонки.
4. Если вложенный фрейм не реагирует, проверьте локально заданный режим и привязки размеров.

### Итоговые размеры

Ширина × минимальная высота в пикселях. Значения рассчитаны по ссылкам в Figma.

| device | android | apple | web |
| --- | --- | --- | --- |
| mobile | 360 × 640 | 375 × 812 | 360 × 810 |
| tablet-portrait | 800 × 1280 | 744 × 1133 | 768 × 1024 |
| tablet-landscape | 1280 × 800 | 1133 × 744 | 1024 × 768 |
| desktop | 1440 × 900 | 1440 × 900 | 1440 × 900 |

### Источники в platform

| Переменная | android | apple | web |
| --- | --- | --- | --- |
| `size-class.mobile.width` | 360 | 375 | 360 |
| `size-class.mobile.min-height` | 640 | 812 | 810 |
| `size-class.tablet.short-side` | 800 | 744 | 768 |
| `size-class.tablet.long-side` | 1280 | 1133 | 1024 |

### Связи в device

В альбомной ориентации длинная сторона планшета становится шириной. На desktop оба размера заданы числами и одинаковы для всех платформ.

| Переменная | mobile | tablet-portrait | tablet-landscape | desktop |
| --- | --- | --- | --- | --- |
| `size-class.width` | `size-class.mobile.width` | `size-class.tablet.short-side` | `size-class.tablet.long-side` | 1440 |
| `size-class.min-height` | `size-class.mobile.min-height` | `size-class.tablet.long-side` | `size-class.tablet.short-side` | 900 |

### Сетка

| Режим | Колонки | Поля, px | Промежутки, px |
| --- | --- | --- | --- |
| mobile | 4 · `spacing.1` | 16 · `spacing.4` | 12 · `spacing.3` |
| tablet-portrait | 8 · `spacing.2` | 24 · `spacing.6` | 16 · `spacing.4` |
| tablet-landscape | 12 · `spacing.3` | 32 · `spacing.8` | 16 · `spacing.4` |
| desktop | 12 · `spacing.3` | 64 · `spacing.16` | 24 · `spacing.6` |

У `grid.columns` ссылка на spacing задаёт количество колонок. У `grid.margin` и `grid.gutter` результат измеряется в пикселях. [Сетка в Figma](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=94-88).

## Остальные переменные device

Шкалы spacing, radius и size-unit перечислены в [примитивах](primitives.md). Ниже все привязки типографики. В четырёх режимах значения совпадают.

| Переменная | Источник или значение | Результат |
| --- | --- | --- |
| `typography.font.display` | Onest | Onest |
| `typography.font-weight.display.regular` | 400 | 400 |
| `typography.font-weight.display.medium` | 500 | 500 |
| `typography.font.text` | Onest | Onest |
| `typography.font-weight.text.regular` | 400 | 400 |
| `typography.font-weight.text.medium` | 500 | 500 |
| `typography.font-size.3` | `size-unit.3` | 12 px |
| `typography.line-height.text.4` | `size-unit.4` | 16 px |
| `typography.font-size.3½` | `size-unit.3½` | 14 px |
| `typography.line-height.text.5` | `size-unit.5` | 20 px |
| `typography.font-size.4` | `size-unit.4` | 16 px |
| `typography.line-height.compact.5` | `size-unit.5` | 20 px |
| `typography.font-size.4½` | `size-unit.4½` | 18 px |
| `typography.line-height.text.6` | `size-unit.6` | 24 px |
| `typography.font-size.5` | `size-unit.5` | 20 px |
| `typography.line-height.compact.6` | `size-unit.6` | 24 px |
| `typography.font-size.6` | `size-unit.6` | 24 px |
| `typography.line-height.text.8` | `size-unit.8` | 32 px |
| `typography.font-size.7` | `size-unit.7` | 28 px |
| `typography.line-height.text.9` | `size-unit.9` | 36 px |
| `typography.font-size.8` | `size-unit.8` | 32 px |
| `typography.line-height.text.10` | `size-unit.10` | 40 px |
| `typography.line-height.compact.4` | `size-unit.4` | 16 px |
| `typography.font.numeric` | Onest | Onest |
| `typography.font-weight.numeric.regular` | 400 | 400 |
| `typography.font-weight.numeric.medium` | 500 | 500 |
| `typography.letter-spacing.numeric` | 0 | 0 px |
| `typography.font-size.10` | `size-unit.10` | 40 px |
| `typography.line-height.text.12` | `size-unit.12` | 48 px |

## При изменении переменных

Перед удалением проверьте ссылки в других переменных, стилях и слоях. При переименовании сохраните существующую переменную и обновите пути в документации. Если меняется смысл или единица измерения, опишите переход для старых макетов. Правила экспорта в код пока не зафиксированы.
