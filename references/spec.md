# DESIGN.md — схема формата (сжатый конспект спецификации)

Источник: https://github.com/google-labs-code/design.md (README + docs/spec.md), версия формата `alpha`, лицензия Apache-2.0. Проверено 2026-11-27. При расхождении с оригиналом прав оригинал.

## Два слоя файла

1. **YAML-токены** — машиночитаемые значения. Либо front matter в самом начале файла между `---`, либо отдельные блоки ```` ```yaml ```` внутри соответствующего раздела `##`.
2. **Markdown-тело** — человекочитаемое обоснование, разбитое на разделы `##`.

Токены нормативны. Проза объясняет, как и почему их применять.

## Схема токенов

```yaml
version: <string>        # необязательно, текущая: "alpha"
name: <string>
description: <string>    # необязательно
omitted: <string[] | OmittedSection[]>   # разделы, которые сознательно опущены
colors:
  <token-name>: <Color>
  <group-name>:          # необязательная вложенная группа
    <token-name>: <Color>
typography:
  <token-name>: <Typography>
rounded:
  <scale-level>: <Dimension>
spacing:
  <scale-level>: <Dimension | number>
motion:
  <token-name>: <Motion>
components:
  <component-name>:
    <token-name>: <string | token reference>
```

## Типы значений

| Тип | Формат | Пример |
|---|---|---|
| Color | любой CSS-цвет (hex, `rgb()`, `oklch()`, именованный) | `"#1A1C1E"`, `"oklch(62% 0.18 250)"` |
| Dimension | число + единица (`px`, `em`, `rem`) | `48px`, `-0.02em` |
| Duration | число + `ms` | `100ms`, `250ms` |
| Token Reference | путь в фигурных скобках | `{colors.primary}`, `{colors.light.surface}`, `{typography.sm.headline-lg}` |
| Typography | объект: `fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `fontFeature`, `fontVariation` | см. пример ниже |
| Motion | объект: `duration`, `delay`, `timingFunction` | `duration: 100ms`, `timingFunction: ease-out` |

Пример типографики:

```yaml
typography:
  h1:
    fontFamily: Public Sans
    fontSize: 3rem
  body-md:
    fontFamily: Public Sans
    fontSize: 1rem
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 0.75rem
```

## Порядок разделов

Разделы `##`. Любой можно опустить, но присутствующие обязаны идти в этом порядке:

| # | Раздел | Псевдонимы |
|---|---|---|
| 1 | Overview | Brand & Style |
| 2 | Colors | — |
| 3 | Typography | — |
| 4 | Layout | Layout & Spacing |
| 5 | Elevation & Depth | Elevation |
| 6 | Shapes | — |
| 7 | Motion & Micro-interaction | Motion & Micro-interactions, Motion |
| 8 | Voice & Content Strategy | — |
| 9 | Components | — |
| 10 | Do's and Don'ts | — |

## Токены компонентов

```yaml
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.sm}"
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.tertiary-container}"
```

Допустимые свойства компонента: `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height`, `width`.

Состояния (hover, active, pressed) — отдельные записи компонента с производным именем.

В разделе Components можно ссылаться на внешние файлы, чтобы не тащить в DESIGN.md весь кит: `` `@components/button.html` ``, `` `@components/card.jsx` ``. Форма: `@<path>` или `@<path>#<fragment>`. Фрагмент для неподдерживаемого типа файла игнорируется, файл берётся целиком.

## Поведение при незнакомом содержимом

| Ситуация | Поведение |
|---|---|
| Неизвестный заголовок раздела | Сохранить, не падать |
| Неизвестное имя цветового токена | Принять, если значение валидно |
| Неизвестное имя токена типографики/движения | Принять как валидный объект |
| Вложенная группа токенов | Развернуть в путь через точку |
| Коллизия плоского и группового имени | Ошибка, токен отклонить |
| Неизвестное свойство компонента | Принять с предупреждением |
| Внешняя ссылка `@` в прозе | Сохранить, разрешать по требованию |
| Дублирующийся заголовок раздела | Ошибка, файл отклонить |
| Дублирующийся ключ верхнего уровня в YAML | Ошибка, файл отклонить |

## CLI `@google/design.md`

Пакет на npm: https://www.npmjs.com/package/@google/design.md

```bash
npx -p @google/design.md designmd lint DESIGN.md
npx -p @google/design.md designmd diff DESIGN.md DESIGN-v2.md
npx -p @google/design.md designmd export --format css-tailwind DESIGN.md
npx -p @google/design.md designmd spec
```

- Все команды принимают путь или `-` (stdin), вывод по умолчанию — JSON.
- `lint`: код возврата 1 при наличии ошибок, 0 иначе.
- `diff`: код 1, если в «после» больше ошибок или предупреждений, чем в «до».
- `export`: форматы `json-tailwind` (Tailwind v3 `theme.extend`), `css-tailwind` (Tailwind v4 `@theme`), `tailwind` (алиас json-tailwind), `dtcg` (W3C Design Tokens Format Module). Код 0 при успехе, 1 при неверном формате, 2 если файл не читается; на findings линтера не ругается — гоняй `lint` отдельно.
- `spec`: печатает спецификацию (`--rules` добавит таблицу правил, `--rules-only` оставит только её; `--format json`).
- Программный API: `import { lint } from '@google/design.md/linter'` → `report.findings`, `report.summary`, `report.designSystem`.

### Особенности Windows

- `npm install @google/design.md` — имя пакета в кавычках: `npm install "@google/design.md"`.
- Прямой `npx @google/design.md lint DESIGN.md` может молча ничего не вывести или открыть DESIGN.md в редакторе: суффикс `.md` в имени бинаря конфликтует с ассоциацией markdown-файлов. Используй `npx -p @google/design.md designmd lint DESIGN.md`.
- В скриптах `package.json` тоже `designmd`, не `design.md`.
- `npm error ENOVERSIONS` значит, что npm смотрит не в публичный реестр (корпоративное зеркало или свой `registry=`/`@google:registry` в `.npmrc`). Проверка: `npm config get registry`, ожидается `https://registry.npmjs.org/`.

## Связь с другими форматами токенов

- DTCG (W3C Design Tokens Format Module) — стабильная версия 2025.10, https://github.com/design-tokens/community-group. DESIGN.md → `--format dtcg`.
- Style Dictionary — сборка токенов в CSS/SCSS/iOS/Android, https://github.com/style-dictionary/style-dictionary. Работает с DTCG-файлами.
