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

## 6. Что сделать дальше

1. **Прототип**: сгенерируйте один-два критических экрана обоими пайплайнами и сравните TTFB/размер бандла.
2. **Лицензии**: забронируйте бюджеты под AG Grid или Syncfusion до выбора стека.
3. **CI/CD**: включите figma-export/Bricks в Pipeline, чтобы каждое дизайнерское изменение создавало PR.
4. **Тесты**: добавьте визуальные регресс-тесты (Playwright + pixelmatch) до того, как экранов станет сотня.

---

**Если нужны более точные шаги по Wasm-бриджу для React или подробный скрипт экспорта токенов, дайте знать — скину пример конфигурации.**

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