# Цветовая палитра

**Черновик** · Сверено с Figma 13 декабря 2026 года. [Палитра](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=12-2) · [Семантические цвета](https://www.figma.com/design/WExctqyCMCHHRngdeZOt5o/Skyframe-UI-Kit?node-id=74-62)

В коллекции **theme** 100 переменных. Из них 58 задают исходные цвета, 41 описывает цвет по назначению, одна задаёт радиус размытия. Основной синий Skyframe — `atlas.brand-blue-velvet.600` (`#2056DF`).

## Как выбрать цвет

- Экран — `terrain.terrain`, карточка — `terrain.on-terrain`, поле внутри неё — `terrain.inset`. Для второго уровня карточек в документации есть `terrain.terrain-supplementary`.
- Основной текст и иконки — `content.primary`, пояснения — `content.secondary`. На сплошной брендовой заливке используйте `content.on-brand`.
- Для сообщения об ошибке подойдут `background.negative-soft` и `content.negative`. Напишите, что произошло и как исправить ввод.

## Примитивы atlas

Значения одинаковы в daylight и moonlight. Выберите столбец и шаг, чтобы получить имя переменной. Например, строка 600 в столбце gunmetal даёт `atlas.gunmetal.600`. Прочерк означает, что шага нет в Figma.

| Шаг | brand-blue-velvet | deep-terracotta | deep-carmine | belgium-mint | gunmetal |
| --- | --- | --- | --- | --- | --- |
| constant-white | — | — | — | — | `#FFFFFF` |
| 50 | `#F5F8FF` | `#FFF9F5` | `#FFF5F5` | `#F6FEF9` | `#F7F9FC` |
| 100 | `#E5EDFF` | `#FFF1E5` | `#FFE7E5` | `#E8FCF1` | `#EEF2F7` |
| 200 | `#CCDAFF` | `#FFE3CC` | `#FFCFCC` | `#D2F9E3` | `#DDE4ED` |
| 300 | `#A3BDFF` | `#FFCDA3` | `#FFA9A3` | `#AEF4CC` | `#C5CEDA` |
| 400 | `#759CFF` | `#FFB375` | `#FF7E75` | `#87EDB3` | `#9EAABA` |
| 500 | `#4979F3` | `#F99543` | `#EF584D` | `#58E495` | `#78869A` |
| 600 | `#2056DF` | `#F0740F` | `#E3291C` | `#24DB73` | `#5B687A` |
| 700 | `#1D46AF` | `#BC5D10` | `#B1251B` | `#1FAD5C` | `#414D5E` |
| 800 | `#173582` | `#8A460F` | `#821E17` | `#188146` | `#2C3746` |
| 900 | `#112455` | `#5A2F0C` | `#551611` | `#11552F` | `#1B2532` |
| 950 | `#0C1837` | `#381F0A` | `#360F0D` | `#0C361E` | `#111923` |
| 975 | — | — | — | — | `#101622` |
| constant-black | — | — | — | — | `#090E14` |

## Семантические переменные

В каждой ячейке указаны источник и итоговый цвет. Если цвет задан напрямую, приведено только значение. Процент показывает непрозрачность слоя. HEX округлён до 8 бит на канал.

### Поверхности

| Переменная | daylight | moonlight |
| --- | --- | --- |
| `terrain.terrain` | `atlas.gunmetal.100` · `#EEF2F7` | `atlas.gunmetal.950` · `#111923` |
| `terrain.on-terrain` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.900` · `#1B2532` |
| `terrain.inset` | `atlas.gunmetal.100` · `#EEF2F7` | `atlas.gunmetal.800` · `#2C3746` |
| `terrain.terrain-fog` | `atlas.gunmetal.constant-black` · 36% | `atlas.gunmetal.constant-black` · 64% |
| `terrain.terrain-supplementary` | `atlas.gunmetal.50` · `#F7F9FC` | `atlas.gunmetal.950` · `#111923` |

### Заливки

| Переменная | daylight | moonlight |
| --- | --- | --- |
| `background.neutral-solid` | `atlas.gunmetal.800` · `#2C3746` | `atlas.gunmetal.100` · `#EEF2F7` |
| `background.neutral-soft` | `atlas.gunmetal.100` · `#EEF2F7` | `atlas.gunmetal.800` · `#2C3746` |
| `background.brand-solid` | `atlas.brand-blue-velvet.600` · `#2056DF` | `atlas.brand-blue-velvet.600` · `#2056DF` |
| `background.brand-soft` | `atlas.brand-blue-velvet.100` · `#E5EDFF` | `atlas.brand-blue-velvet.900` · `#112455` |
| `background.accent-solid` | `atlas.deep-terracotta.600` · `#F0740F` | `atlas.deep-terracotta.500` · `#F99543` |
| `background.accent-soft` | `atlas.deep-terracotta.100` · `#FFF1E5` | `atlas.deep-terracotta.900` · `#5A2F0C` |
| `background.positive-solid` | `atlas.belgium-mint.700` · `#1FAD5C` | `atlas.belgium-mint.600` · `#24DB73` |
| `background.positive-soft` | `atlas.belgium-mint.100` · `#E8FCF1` | `atlas.belgium-mint.950` · `#0C361E` |
| `background.negative-solid` | `atlas.deep-carmine.600` · `#E3291C` | `atlas.deep-carmine.500` · `#EF584D` |
| `background.negative-soft` | `atlas.deep-carmine.100` · `#FFE7E5` | `atlas.deep-carmine.900` · `#551611` |
| `background.warning-solid` | `atlas.deep-terracotta.400` · `#FFB375` | `atlas.deep-terracotta.300` · `#FFCDA3` |
| `background.warning-soft` | `atlas.deep-terracotta.200` · `#FFE3CC` | `atlas.deep-terracotta.950` · `#381F0A` |
| `background.constantly-white` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.constant-white` · `#FFFFFF` |
| `background.constantly-black` | `atlas.gunmetal.constant-black` · `#090E14` | `atlas.gunmetal.constant-black` · `#090E14` |

### Текст и иконки

| Переменная | daylight | moonlight |
| --- | --- | --- |
| `content.primary` | `atlas.gunmetal.800` · `#2C3746` | `atlas.gunmetal.100` · `#EEF2F7` |
| `content.secondary` | `atlas.gunmetal.600` · `#5B687A` | `atlas.gunmetal.300` · `#C5CEDA` |
| `content.brand` | `atlas.brand-blue-velvet.600` · `#2056DF` | `atlas.brand-blue-velvet.500` · `#4979F3` |
| `content.accent` | `atlas.deep-terracotta.600` · `#F0740F` | `atlas.deep-terracotta.500` · `#F99543` |
| `content.positive` | `atlas.belgium-mint.800` · `#188146` | `atlas.belgium-mint.400` · `#87EDB3` |
| `content.negative` | `atlas.deep-carmine.700` · `#B1251B` | `atlas.deep-carmine.300` · `#FFA9A3` |
| `content.inverted` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.constant-black` · `#090E14` |
| `content.tertiary` | `atlas.gunmetal.500` · `#78869A` | `atlas.gunmetal.400` · `#9EAABA` |
| `content.disabled` | `atlas.gunmetal.300` · `#C5CEDA` | `atlas.gunmetal.600` · `#5B687A` |
| `content.warning` | `atlas.deep-terracotta.800` · `#8A460F` | `atlas.deep-terracotta.300` · `#FFCDA3` |
| `content.on-neutral` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.constant-black` · `#090E14` |
| `content.on-brand` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.constant-white` · `#FFFFFF` |
| `content.on-positive` | `atlas.gunmetal.900` · `#1B2532` | `atlas.gunmetal.800` · `#2C3746` |
| `content.on-negative` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.900` · `#1B2532` |
| `content.on-warning` | `atlas.gunmetal.800` · `#2C3746` | `atlas.gunmetal.800` · `#2C3746` |
| `content.on-accent` | `atlas.gunmetal.900` · `#1B2532` | `atlas.gunmetal.800` · `#2C3746` |
| `content.constantly-white` | `atlas.gunmetal.constant-white` · `#FFFFFF` | `atlas.gunmetal.constant-white` · `#FFFFFF` |
| `content.constantly-black` | `atlas.gunmetal.constant-black` · `#090E14` | `atlas.gunmetal.constant-black` · `#090E14` |

### Обводки

| Переменная | daylight | moonlight |
| --- | --- | --- |
| `border.subtle` | `#1B2532` · 6% | `#F7F9FC` · 5% |
| `border.default` | `#1B2532` · 10% | `#F7F9FC` · 8% |
| `border.strong` | `#1B2532` · 16% | `#F7F9FC` · 13% |

### Эффекты

| Переменная | daylight | moonlight |
| --- | --- | --- |
| `effect.glass` | `#FFFFFF` · 68% | `#1B2532` · 72% |
| `effect.blur` | 24 px | 24 px |

## Что проверить в макете

Проверьте текст, иконки и контур фокуса на реальной поверхности в обеих темах. Для полупрозрачных слоёв учитывайте фон под ними. У `terrain.terrain-fog` меняется непрозрачность, у `effect.glass` меняются и цвет, и непрозрачность.

Особое внимание уделите [кнопке Accent](../components/button.md). У неё белая подпись, а семантический цвет `content.on-accent` в обеих темах тёмный. Проверьте контраст фактической пары перед публикацией.

[Переменные](variables.md) · [Доступность](../guides/accessibility.md)
