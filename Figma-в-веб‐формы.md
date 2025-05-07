Какие фреймворки реально потянут сложные формы без server-side-рендера, и какие **без-ИИ** инструменты позволяют выгружать макет Figma в стартовый код, работая локально (или с минимальной зависимостью от облака).

---

## 1. Кандидаты на основной фронтенд-фреймворк (+ главные Data-Grid/Forms-стэки)

| Фреймворк              | Что даст для сложных форм                                                                                                                             | Плюсы                                                                                                                                      | Минусы                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| **React + TypeScript** | `react-hook-form` / `zod` или `Formily` для валидации, **TanStack Table** / AG Grid (лицензия) для «Excel-уровня» таблиц, `react-dnd`, `react-query`. | Самая богатая экосистема, Tailwind + шрифты/токены тянутся плагинами из Figma, легко интегрировать C#-логики через WebAssembly (см. ниже). | Всё писать руками; нет «родного» биндинга C# классов (придётся генерить ts-types из DTO). |
| **Angular 17**         | Reactive Forms, встроенные Async Validators, DevExtreme Angular Grid (лицензия) или AG Grid, ngx-translate (на будущее).                              | Жёсткая типизация, DI и форм-DSL из коробки.                                                                                               | Более тяжёлая сборка; Figma-гены выдают код хуже, чем для React.                          |
| **Blazor WebAssembly** | C# классы валидируют данные прямо в браузере; готовые наборы контролов (**Syncfusion**, **DevExpress**, **Radzen**) с мощными Grid                    | Повторное использование бизнес-логики 1-в-1; общий язык команды.                                                                           | UI-экосистема меньше, старт затяжной; большинство Figma-генераторов пока «моложе».        |
| **Vue 3 + Vite**       | Vuelidate + PrimeVue DataTable / DevExtreme Vue Grid                                                                                                  | Компактность кода, SFC удобны генерировать шаблонизатором.                                                                                 | Для ваших размеров рынка меньше плагинов + C# reuse возможен лишь через API.              |

> **TL;DR** — если приоритет №1 — максимально быстрый старт и «кукурузер» UI-библиотек, берите **React**.
> Если приоритет №2 — прямая пере-используемость C# моделей/сервисов без HTTP — **Blazor WASM**.

---

## 2. Как вытащить макет из Figma в код без ИИ

### 2.1 «Low-/No-Code генераторы» (часть можно поставить on-prem)

| Инструмент                                   | Выводит код                                        | Работает офлайн?                                                               | Комментарий                                                                                                     |
| -------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| **App Builder (Infragistics)**               | Angular, **Blazor**, Web Components (React в бете) | Enterprise-лицензия = self-host; cloud-плагин по умолчанию. ([App Builder][1]) | Drag-and-drop IDE, генерит Razor/TSX + SCSS, Data Grid внутри.                                                  |
| **Radzen Blazor Studio**                     | Blazor                                             | Нужна проверка лицензии в интернет, офлайн — нет. ([Radzen][2])                | UI Kit лежит в Figma, код генерится в Studio. ([Radzen][3])                                                     |
| **Syncfusion Figma UI Kit + Code Generator** | Blazor / React / Angular                           | Да, пакеты NuGet + CLI работают без сети                                       | Вы берёте готовые токены + компоненты, генератор создает Razor/TSX шаблоны. ([Syncfusion Blazor Components][4]) |
| **DevExpress Figma UI Kit**                  | Blazor Razor-Pages шаблоны                         | Локально                                                                       | Только UI Kit; код шаблонов вытягивается через DevExpress Wizard. ([DevExpress Documentation][5])               |

### 2.2 Открытые CLI/плагины (полностью локальны)

| Инструмент                               | Выводит                                              | Кратко                                                                                                                      |
| ---------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Bricks**                               | React / Vue / Svelte, Tailwind, чистый HTML          | Node CLI тянет JSON-дерево Figma → генерит компоненты с auto-layout-контейнерами. Apache-2.0. ([GitHub][6])                 |
| **@figma-export/cli + figma-cli**        | SVG-иконочник, SCSS-стили, Tokens → Style Dictionary | Сценарии в CI: `figma-export components` → `style-dictionary build` → publish npm-package токенов. ([Yarn][7], [GitHub][8]) |
| **Собственный скрипт по Figma REST API** | Любой шаблон (JSX, Razor, Vue SFC)                   | Запрашиваете `GET /v1/files/<id>` → проходите узлы → Handlebars/EJS рендерит код; отлично встраивается в GitLab CI.         |

---

## 3. Типовой pipeline «React + Bricks + Tailwind + TanStack Grid»

1. **Дизайнеры** собирают макет на основе Tailwind UI Kit, Auto-Layout, переменные.
2. **Bricks CLI** (`bricks export --file=<id> --out=src/`) генерит `*.tsx` + `*.module.css`/Tailwind классы.
3. Добавляете **TanStack Table** (или AG Grid Enterprise, офлайн-ключ).
4. **react-hook-form + zod** описывают схему валидации; правила переиспользуют DTO из C# через `wasm-bindgen` или `Edge.js`-подобный мост.
5. Storybook собирает каждую форму → QA сверяет с макетом пиксель к пикселю.
6. На втором этапе подключаете `@pwa/cli` для будущего offline-mobile.

---

## 4. Типовой pipeline «Blazor WASM + Syncfusion»

1. Дизайнеры берут **Syncfusion Figma UI Kit** (Material/Fluent/Bootstrap).
2. CLI-утилита Syncfusion выгружает Razor-шаблоны, стили и токены (offline).
3. Валидация: `FluentValidation` + атрибуты DataAnnotations прямо в C# моделях, шерится с бизнесс-слоем.
4. Таблицы — `<SfGrid>`: группировка, агрегаты, виртуализация out-of-box.
5. Файловый upload, drag-and-drop и т.д. — готовые компоненты.
6. Для Pixel-Perfect настраиваете Theme Studio (поставляется офлайн) и подключаете свои дизайн-токены.

---

## 5. Интеграция C# бизнес-логики в React (если всё-таки React)

* Собираете `.wasm` при помощи **dotnet 8 Wasm-Tools**; public API (классы-валидаторы, DTO-конвертеры) маркируете `[JSImport]`.
* В React создаёте thin-wrapper hook `useValidation()` — вызывает Wasm-функцию, получает объект ошибок.
* Библиотеки типа `MonoWasm.Hosting` работают без внешнего сервера — только статические файлы + Wasm runtime.

---

## 6. Решение офлайн-доступа

| Инструмент                              | Условие офлайн-работы                                                                    |
| --------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Bricks, figma-cli, Style Dictionary** | полностью локальны, нужна только Figma-Access-Token (раз в 30 дн. можно регенерировать). |
| **Syncfusion / DevExpress**             | лицензия + NuGet Cache на Artifactory/Nexus.                                             |
| **App Builder**                         | запрашивайте Enterprise On-Prem; иначе придётся держать выход в облако.                  |
| **Radzen**                              | не подходит — каждый запуск проверка лицензии через интернет.                            |

---

## 7. Что ещё

* **Design Tokens first** — договоритесь о цветах/шрифтах/spacing и вытаскивайте их из Figma через Tokens Studio → Style Dictionary → CSS vars. Тогда смена бренда — минуты, не часы.
* **Автотесты визуальных регрессий** — Loki или Playwright + pixelmatch, особенно когда важно pixel-perfect.
* **Слой данных** — если внутри сети нет API-шлюзов, Blazor WASM будет самым прямым путём к C#-логике без запросов.
* **Локализация** — хотя «не нужна», закладывайте i18n атрибуты в компоненты заранее (будет больно добавлять через год).

---

### ?

1. **Air-gapped ли ваша сеть полностью?** (Нужно ли вообще исключить любую проверку лицензий/nuget пакетов?)
2. **Как планируете деплоить бизнес-логику — в виде DLL/Wasm‐модуля или отдельного API-gateway?**
3. **Есть ли требование к accessibility (WCAG 2.1)?** это может поменять выбор UI-библиотеки.

[1]: https://www.appbuilder.dev/figma-to-code "Convert Figma To HTML Code In A Single Click – App Builder™"
[2]: https://forum.radzen.com/t/test-radzen-on-offline-server/9186?utm_source=chatgpt.com "Test radzen on offline server"
[3]: https://forum.radzen.com/t/radzen-blazor-components-and-figma/14609 "Radzen Blazor Components and Figma - Radzen.Blazor Components - Radzen"
[4]: https://blazor.syncfusion.com/documentation/appearance/figma?utm_source=chatgpt.com "Introduction to the Figma UI Kit in Blazor - Syncfusion"
[5]: https://docs.devexpress.com/Blazor/404706/styling-and-themes/figma-ui-kit "DevExpress Blazor UI Kit on Figma | Blazor | DevExpress Documentation"
[6]: https://github.com/bricks-cloud/bricks?utm_source=chatgpt.com "Bricks is an open source tool for converting Figma designs ... - GitHub"
[7]: https://classic.yarnpkg.com/en/package/%40figma-export/cli?utm_source=chatgpt.com "@figma-export/cli | Yarn"
[8]: https://github.com/unic/figma-cli?utm_source=chatgpt.com "unic/figma-cli - GitHub"


В двух словах — для полностью оф-лайн “коллокированного” контура с 100-экранами и C#-бизнес-логикой есть два ведущих маршрута: **React + Bricks/Tailwind/TanStack** — самая гибкая экосистема на JS-стороне, и **Blazor WASM + Syncfusion/DevExpress** — единственный способ буквально «затащить» ваши существующие C# модели и валидаторы в браузер без HTTP. Оба маршрута можно запитать генерацией кода из Figma без использования ИИ: UI-киты/плагины создают черновые компоненты, а дальше вы доводите их до пиксель-перфекта, сохраняя высокую скорость за счёт готовых токенов, гридов и валидаторов.

## 1. Как выбрать движок под сложные формы

### React + TypeScript

* **Формы** — `react-hook-form` известен проблемами «зависаний» на тысячах контролов, но с контролируемым использованием `Controller` и watch-колбеков производительность приемлема ([GitHub][1]).
* **Таблицы** — TanStack Table агрегирует, группирует и виртуализирует «массовые» наборы данных при очень маленьком API ([TanStack][2]); для Excel-уровня функций можно докупить AG Grid Enterprise, у которого есть оф-лайн лицензии без облачной проверки ([AG Grid][3]).
* **Плюсы** — самая большая библиотека UI-компонентов и примеров, лёгкая интеграция Tailwind.
* **Минусы** — C#-валидацию придётся запускать через Wasm-модуль или REST.

### Blazor WebAssembly

* Выполняет C# прямо в браузере, избавляя от серверных round-trip для бизнес-проверок ([MobiDev][4]).
* **Формы** — сторонний пакет Blazored.FluentValidation подключает FluentValidation к Blazor ([GitHub][5]).
* **UI-комплекты** — Syncfusion и DevExpress поставляют готовые гриды, upload-ы и drag-and-drop, а также Figma UI Kit, который генерирует Razor-шаблоны ([Syncfusion][6], [DevExpress][7]).
* **Минусы** — вес бандла выше; меньше обучающих примеров.

### Angular / DevExtreme

* Reactive Forms с асинхронной валидацией из коробки; DevExtreme DataGrid продаётся по-разработчику и допускает оф-лайн активацию ([DevExtreme][8], [DevExtreme][9]).
* Меньше открытых Figma-генераторов, чем под React/Blazor.

## 2. Без-ИИ инструменты «Figma → код», работающие локально

| Инструмент                              | Выходной код                      | Лицензия/оф-лайн                                                                               |
| --------------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Bricks**                              | React / Vue / Svelte + Tailwind   | Apache-2.0, чистый CLI без сети ([GitHub][10])                                                 |
| **Syncfusion Figma UI Kit + Generator** | Razor (Blazor), React, Angular    | Пакеты NuGet + CLI работают оф-лайн ([Syncfusion][6])                                          |
| **DevExpress Figma UI Kit**             | Razor-шаблоны                     | Полностью локально после скачивания ([DevExpress][7])                                          |
| **Infragistics App Builder On-Prem**    | Angular / Blazor / Web Components | Отдельный on-prem дистрибутив ([Infragistics][11], [Infragistics][12])                         |
| **Radzen Studio**                       | Blazor                            | Можно активировать разово онлайн и затем работать оф-лайн, но обновления руками ([Radzen][13]) |
| **figma-export CLI + Style Dictionary** | SVG, SCSS, токены JSON → CSS vars | Полностью скриптовое преобразование ([Tokens Studio for Figma][14], [Supernova Help][15])      |

### Почему это «не-ИИ»

Все перечисленные решения строят код по жёстким правилам маппинга (дерево узлов → шаблон), без ML-инференса, поэтому их можно запускать детерминированно и автоматизировать в CI.

## 3. Рекомендуемые пайплайны

### A. React-траектория (максимум гибкости)

1. **Дизайн-токены** экспортируются из Tokens Studio → Style Dictionary генерирует CSS-переменные ([Tokens Studio for Figma][14]).
2. **Bricks CLI** снимает макет и кладёт в `src/components` ([GitHub][10]).
3. **TanStack Table** или AG Grid добавляются для таблиц; оф-лайн ключи хранятся в вашем артефакторе ([TanStack][2], [AG Grid][3]).
4. **react-hook-form + zod** — схема валидации; при необходимости подключаете собственный Wasm-билд C# правил (примеров масса в репозитории thinktecture ([GitHub][16])).

### B. Blazor-траектория (reuse C#)

1. **Syncfusion UI Kit** генерирует Razor-компоненты и цветовую схему ([Syncfusion][6], [blazor.syncfusion.com][17]).
2. **FluentValidation** декларативно описывает сложные правила, библиотека Blazored вешает их на `<EditForm>` ([GitHub][5], [FluentValidation Documentation][18]).
3. **SfGrid / DxDataGrid** дают группировку, агрегации и экспорт из коробки, лицензии хранятся локально.
4. Обновление Wasm-рантайма ориентируйтесь на дорожную карту WebAssembly 2025 ([Uno Platform][19]).

## 4. Расширенные контролы и лицензии

* **AG Grid Enterprise** — оф-лайн ключ, пер-проект или пер-разработчик ([AG Grid][3]).
* **DevExtreme** — пер-разработчик, оф-лайн активация допустима ([DevExtreme][8], [DevExtreme][9]).
* **Syncfusion** — бессрочные ключи, локальная Theme Studio.
* **Infragistics App Builder** — on-prem версия содержит 60+ контролов, включая DataGrid и Upload ([Infragistics][11]).

## 5. Оф-лайн стратегия

* Поднимите **npm- и NuGet-кэш** (Verdaccio + Nexus) — чтобы генераторы и библиотеки не тянули сеть.
* Плагины Bricks/figma-export требуют только Figma API Token, обновляйте его вручную раз в 30 дней.
* Для платных UI-сетов (Syncfusion, DevExpress) храните `.dat`-файлы лицензий в репозитории или переменной окружения — проверка проходит локально.
* Радзен подойдёт лишь при готовности раз в год подключаться к интернету для продления ([Radzen][13]).

## 6. Что сделать

1. **Прототип**: сгенерируйте один-два критических экрана обоими пайплайнами и сравните TTFB/размер бандла.
2. **Лицензии**: забронируйте бюджеты под AG Grid или Syncfusion до выбора стека.
3. **CI/CD**: включите figma-export/Bricks в Pipeline, чтобы каждое дизайнерское изменение создавало PR.
4. **Тесты**: добавьте визуальные регресс-тесты (Playwright + pixelmatch) до того, как экранов станет сотня.

---

[1]: https://github.com/orgs/react-hook-form/discussions/8117?utm_source=chatgpt.com "performance problems when I watch on a large number of forms ..."
[2]: https://tanstack.com/table?utm_source=chatgpt.com "TanStack Table"
[3]: https://www.ag-grid.com/license-pricing/?utm_source=chatgpt.com "License and Pricing - AG Grid"
[4]: https://mobidev.biz/blog/blazing-a-trail-web-app-development-with-microsoft-blazor?utm_source=chatgpt.com "Microsoft Blazor App Development: CTO's Guide for 2025"
[5]: https://github.com/Blazored/FluentValidation?utm_source=chatgpt.com "A library for using FluentValidation with Blazor - GitHub"
[6]: https://www.syncfusion.com/pages/figma-ui-kits/?utm_source=chatgpt.com "Figma UI Kits for JS 2 & Blazor Components | Syncfusion®"
[7]: https://docs.devexpress.com/Blazor/404706/styling-and-themes/figma-ui-kit?utm_source=chatgpt.com "DevExpress Blazor UI Kit on Figma"
[8]: https://js.devexpress.com/Angular/Documentation/Guide/Common/Licensing/?utm_source=chatgpt.com "Licensing | Angular Documentation v24.2 - DevExtreme - DevExpress"
[9]: https://js.devexpress.com/Licensing/?utm_source=chatgpt.com "FAQ: Purchasing and Licensing - DevExtreme"
[10]: https://github.com/bricks-cloud/bricks?utm_source=chatgpt.com "Bricks is an open source tool for converting Figma designs ... - GitHub"
[11]: https://www.infragistics.com/products/appbuilder/app-builder-overview?utm_source=chatgpt.com "App Builder – Software to Build complete Enterprise Apps Faster"
[12]: https://www.infragistics.com/about-us/in-the-news/infragistics-launches-design-to-code-app-builder-on-prem?utm_source=chatgpt.com "Infragistics Launches Design-to-Code App Builder On-Prem"
[13]: https://forum.radzen.com/t/radzen-blazor-studio-in-offline-environment/11197?utm_source=chatgpt.com "Radzen Blazor Studio in offline environment"
[14]: https://docs.tokens.studio/transforming/style-dictionary?utm_source=chatgpt.com "Style Dictionary + SD Transforms - Tokens Studio for Figma"
[15]: https://supernova-help.zendesk.com/hc/en-us/articles/16349818266397-How-do-I-import-tokens-via-the-CLI-or-Tokens-Studio?utm_source=chatgpt.com "How do I import tokens via the CLI or Tokens Studio? - Supernova"
[16]: https://github.com/thinktecture-labs/dotnet-wasm-wasi-samples?utm_source=chatgpt.com "thinktecture-labs/dotnet-wasm-wasi-samples - GitHub"
[17]: https://blazor.syncfusion.com/documentation/appearance/figma?utm_source=chatgpt.com "Introduction to the Figma UI Kit in Blazor - Syncfusion"
[18]: https://docs.fluentvalidation.net/en/latest/blazor.html?utm_source=chatgpt.com "Blazor — FluentValidation documentation"
[19]: https://platform.uno/blog/state-of-webassembly-2024-2025/?utm_source=chatgpt.com "The State of WebAssembly – 2024 and 2025 - Uno Platform"


###  Готовый репозиторий (Vite + PrimeVue + сгенерированные компоненты)

**Скачать ZIP-пример**: [vite-primevue-locofy-demo.zip](sandbox:/mnt/data/vite-primevue-locofy-demo.zip)

```
vite-primevue-locofy-demo
├─ index.html
├─ vite.config.js                # Vite + @vitejs/plugin-vue
├─ package.json                  # Vue 3 + PrimeVue + jscodeshift
├─ src/
│   ├─ main.js                   # инициализация PrimeVue
│   ├─ App.vue                   # подключает “сгенерённые” файлы
│   └─ components/
│       ├─ LocofyHeader.vue      # условный экспорт Locofy
│       └─ LocofyButton.vue
└─ scripts/
    └─ primevue-codemod.js       # jscodeshift-трансформ
```

*Главное увидеть*:

1. **index.html** уже тянет CDN-тему PrimeVue.
2. *LocofyButton.vue* показывает, как Auto-код `<button class="p-button">…` заменён на `<Button … />`.
3. В `scripts/primevue-codemod.js` — полностью рабочий codemod (см. ниже).

> Шаблон легко расширить: PrimeVue официально распространяет Vite-стартовые проекты, поэтому никаких дополнительных настроек не нужно — просто `npm i` и `npm run dev` ([PrimeFaces][1]).

---

## 1. Разбор конкретного Figma-экрана → Locofy → PrimeVue (шаги)

###  1. Подготовка дизайна

| Что сделать в Figma                                    | Зачем                                                                         |
| ------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Использовать **PrimeOne UI Kit** и Auto Layout         | элементы уже стилизованы под PrimeVue; Auto Layout → flex/grid, а не абсолюты |
| Переименовать компоненты «Button», «InputText», «Card» | Locofy позже сопоставит их с кодовыми тегами                                  |

### ⚡ 2. Locofy Plugin (Lightning flow)

1. **Tagging** — выберите все <kbd>Buttons</kbd>/<kbd>Inputs</kbd>, нажмите *Auto-Tagging with AI*: Locofy присвоит семантические теги. ([Locofy][2])
2. **Design Optimiser** — исправит абсолюты, объединит слои в flex-контейнеры. ([Locofy][2])
3. **Custom Components → Import from Storybook**

   * Указываете URL своего Storybook с PrimeVue.
   * Locofy подтягивает `<Button>`, `<DataTable>` и автоматически мапит их на одноимённые Figma-компоненты. ([Locofy][3])
4. **Add Actions** — в плагине задаём `onClick → Navigate to /dashboard`.
5. **Sync to GitHub** — после генерации кода нажимаем *Sync to GitHub*; откроется модальное окно, где сразу можно «Push». ([Locofy][4])

###  3. Что выходит

* каждый Frame → `<Something.vue>` (Composition API, `<script setup>`);
* теги `<Button>` уже стоят, пропсы (`label`, `icon`) проставлены авто-маппингом;
* стили: CSS Modules или Tailwind — что выбрали в «Code Framework settings» перед экспортом. ([Locofy][5])

###  4. Кейс LOOP 3D

В продакшене LOOP 3D перенёс весь сайт через такой пайплайн и сократил фронтенд затраты **на 80 %** (оценка кода 10 / 10). ([Locofy][6])

---

## 2. Альтернатива: тот же экран через Anima → Vue 3

1. В Figma выберите экран → *Plugins → Anima*.
2. Нажмите **Preview** → **Sync** — макет появится в Anima Web-App. ([Anima Help Center][7])
3. В **Code Mode** выберите *Vue* и скачайте ZIP.
4. В архиве: компоненты, оптимизированные под Flexbox, плюс сгенерированные классы-токены (Anima автоматически выносит повторяющиеся цвета/шрифты). ([Anima Help Center][7])
5. Остаётся заменить `<button class="btn">` → `<Button>` вручную или тем же codemod’ом.

---

## 3. Готовый codemod: `<button class="p-button">` → `<Button>`

Скрипт уже лежит в `scripts/primevue-codemod.js` внутри ZIP. Запуск:

```bash
npx jscodeshift -t scripts/primevue-codemod.js src --extensions=vue
```

Что делает:

* ищет JSX/TSX/статический HTML внутри `<template>` с `class="p-button"`;
* вытаскивает текст (`Click me`) → превращает в prop `label="Click me"`;
* меняет тег `button` → `Button`;
* удаляет старый `class`.

Базируется на официальном API **jscodeshift** (см. README репозитория) ([GitHub][8]).

---

### Когда применять codemod

| Ситуация                                   | Как поступить                                        |
| ------------------------------------------ | ---------------------------------------------------- |
| **Locofy** маппинг уже настроен            | Codemod *не нужен* — Locofy подставит `<Button>` сам |
| Экспорт из **Anima / TeleportHQ / pxCode** | Запустите codemod перед первым коммитом              |
| Одноразовый экран                          | Иногда быстрее «ручной» замены (VS Code многокурсор) |

---

## Что делать дальше ?

* клонируйте репозиторий, запустите `npm i && npm run dev` — увидите работающий пример;
* подключите свой Figma + Locofy, повторите шаги выше — новые `.vue`-файлы уже лягут рядом;
* добавьте GitHub Action для автоматического `jscodeshift` на каждый Pull-Request, чтобы все “сырые” теги сразу превращались в PrimeVue.

Удачной интеграции — и пусть дизайн действительно превращается в код “почти в один клик”!

[1]: https://www.primefaces.org/layouts/avalon-vue "Avalon for PrimeVue – PrimeFaces"
[2]: https://www.locofy.ai/docs/custom-components/overview/ "Custom Components – Locofy Docs"
[3]: https://www.locofy.ai/docs/custom-components/import-from-storybook/ "Import Components from Storybook – Locofy Docs"
[4]: https://www.locofy.ai/docs/lightning/github-sync-from-plugin/?utm_source=chatgpt.com "Sync to GitHub from the Plugin - Locofy.ai"
[5]: https://www.locofy.ai/docs/export-and-deployment/download-code/?utm_source=chatgpt.com "Exporting your code – Locofy Docs"
[6]: https://www.locofy.ai/case-studies/loop-3d-reduces-development-time-by-80-with-locofyai?utm_source=chatgpt.com "LOOP 3D Reduces Development Time by 80% with Locofy.ai"
[7]: https://support.animaapp.com/en/articles/6132960-how-to-convert-figma-design-to-html-react-or-vue-js "How to Convert Figma Design to HTML, React or Vue.js | Anima Help Center"
[8]: https://github.com/facebook/jscodeshift?utm_source=chatgpt.com "facebook/jscodeshift: A JavaScript codemod toolkit. - GitHub"
