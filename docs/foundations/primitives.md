# Примитивы

**Черновик** · Сверено с Figma 13 декабря 2026 года. [Отступы](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=88-67) · [Скругления](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=89-224) · [Размеры](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=93-512) · [Типографика](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=77-725)

## Шаг и шкалы

Один суперпиксель равен 4 px. Для промежутка между слоями используйте spacing, для углов — radius, для размеров элементов — size-unit. Например, в карточке с отступом 16 px и радиусом 16 px понадобятся две переменные — `spacing.4` и `radius.4`.

В таблице показаны все доступные шаги device. Прочерк означает, что такой переменной нет. Для отступов после 48 px следующий шаг — 64 px. Полушаги 3½ и 4½ в size-unit дают кегли 14 и 18 px.

| px | spacing | radius | size-unit |
| --- | --- | --- | --- |
| 0 | `spacing.0` | `radius.0` | — |
| 4 | `spacing.1` | `radius.1` | `size-unit.1` |
| 8 | `spacing.2` | `radius.2` | `size-unit.2` |
| 12 | `spacing.3` | `radius.3` | `size-unit.3` |
| 14 | — | — | `size-unit.3½` |
| 16 | `spacing.4` | `radius.4` | `size-unit.4` |
| 18 | — | — | `size-unit.4½` |
| 20 | `spacing.5` | `radius.5` | `size-unit.5` |
| 24 | `spacing.6` | `radius.6` | `size-unit.6` |
| 28 | `spacing.7` | `radius.7` | `size-unit.7` |
| 32 | `spacing.8` | `radius.8` | `size-unit.8` |
| 36 | `spacing.9` | `radius.9` | `size-unit.9` |
| 40 | `spacing.10` | `radius.10` | `size-unit.10` |
| 44 | `spacing.11` | — | `size-unit.11` |
| 48 | `spacing.12` | — | `size-unit.12` |
| 52 | — | — | `size-unit.13` |
| 56 | — | — | `size-unit.14` |
| 60 | — | — | `size-unit.15` |
| 64 | `spacing.16` | — | `size-unit.16` |
| 68 | — | — | `size-unit.17` |
| 72 | — | — | `size-unit.18` |
| 76 | — | — | `size-unit.19` |
| 80 | — | — | `size-unit.20` |
| 1000 | — | `radius.full` | — |

У `radius.full` значение 1000 px. Используйте его для круглых аватаров и капсул. Для [кнопки](../components/button.md) радиус зависит от размера и сохраняется при растяжении. Сглаживание углов — 60%.

## Типографика

В Skyframe 19 текстовых стилей Onest. Regular соответствует 400, Medium — 500. Основной текст — `text/body`, 18/24 px. В таблице приведены точные имена стилей Figma. Пути привязок указаны относительно группы `typography` коллекции device.

| Стиль | Начертание | Кегль / строка, px | Трекинг | Кегль | Высота строки |
| --- | --- | --- | --- | --- | --- |
| `title/large title` | Medium | 32 / 40 | -2% | `font-size.8` | `line-height.text.10` |
| `title/title 1` | Medium | 28 / 36 | -2% | `font-size.7` | `line-height.text.9` |
| `title/title 2` | Medium | 24 / 32 | -2% | `font-size.6` | `line-height.text.8` |
| `title/title 3` | Medium | 20 / 24 | -2% | `font-size.5` | `line-height.compact.6` |
| `text/headline` | Medium | 18 / 24 | 0% | `font-size.4½` | `line-height.text.6` |
| `text/body` | Regular | 18 / 24 | 0% | `font-size.4½` | `line-height.text.6` |
| `text/callout` | Regular | 16 / 20 | 0% | `font-size.4` | `line-height.compact.5` |
| `text/callout medium` | Medium | 16 / 20 | 0% | `font-size.4` | `line-height.compact.5` |
| `text/subheadline` | Regular | 14 / 20 | 0% | `font-size.3½` | `line-height.text.5` |
| `text/subheadline medium` | Medium | 14 / 20 | 0% | `font-size.3½` | `line-height.text.5` |
| `metadata/footnote` | Regular | 14 / 16 | 0% | `font-size.3½` | `line-height.compact.4` |
| `metadata/footnote medium` | Medium | 14 / 16 | 0% | `font-size.3½` | `line-height.compact.4` |
| `metadata/caption 1` | Regular | 12 / 16 | 0% | `font-size.3` | `line-height.text.4` |
| `metadata/caption 2` | Medium | 12 / 16 | 0% | `font-size.3` | `line-height.text.4` |
| `numeric/large` | Medium | 40 / 48 | 0 px | `font-size.10` | `line-height.text.12` |
| `numeric/title` | Medium | 32 / 40 | 0 px | `font-size.8` | `line-height.text.10` |
| `numeric/primary` | Medium | 20 / 24 | 0 px | `font-size.5` | `line-height.compact.6` |
| `numeric/body` | Regular | 18 / 24 | 0 px | `font-size.4½` | `line-height.text.6` |
| `numeric/small` | Regular | 14 / 20 | 0 px | `font-size.3½` | `line-height.text.5` |

### Числа и суммы

У пяти стилей numeric отдельная ветка семейства и насыщенности, а `typography.letter-spacing.numeric` равен 0 px. Для крупных сумм используйте `numeric/large`, для суммы в строке — `numeric/body`.

Для списков сумм и меняющихся показателей используйте табличные цифры. В браузере включите `font-variant-numeric: tabular-nums`. В Figma проверьте настройку OpenType `tnum` отдельно. Она не привязана к переменной трекинга.

Для проверки сравните ширину строк «11 111,11 ₽» и «88 888,88 ₽» при одинаковом начертании. При включённых табличных цифрах она совпадает.

## Связанные разделы

[Цветовые примитивы atlas](color-palette.md) · [Привязки типографики и сетка](variables.md). Для теней и анимации отдельные шкалы в текущих коллекциях не заданы.
