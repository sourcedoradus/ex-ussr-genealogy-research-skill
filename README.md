# ex-ussr-genealogy-research — объединённый скилл генеалогического поиска

## Русский

Составлено с помощью Grok Bot

### Что это

Один переиспользуемый скилл для агента, который ищет предков и проверяет родство по документам бывшего СССР, Российской империи и соседних земель. Он собран из безопасных скиллов и приёмов, которые мы уже применяли. Это общий шаблон: личных данных какой-либо семьи в нём нет.

Состав:
- `SKILL.md` — порядок работы (приём задачи → папка дела и реестры → план поиска по региону и периоду → правила чтения записей → цепочки доказательств и разделение тёзок → гипотезы, включая девичьи фамилии → отчёт и GEDCOM со ссылками на источники) и жёсткие правила.
- `reference/reading-rules.md` — правила чтения метрических книг, ревизских сказок, исповедных росписей и печатных дореформенных текстов.
- `reference/sources.md` — источники по России, Беларуси, Украине, Польше, Карелии/Олонецкой губернии, Сибири и Ленинграду/блокаде, с заметками о доступе.
- `reference/case-registers.md` — структура папки дела, колонки реестров и шаблоны.
- `reference/search-validation.md` — проверка охвата прежних поисков, записи пустых поисков, расхождения каталога, перемещённые дела, библиографические указатели, захоронения, советская гражданская биография, несовпадение фамилии/отчества.
- `reference/multiscript-reading.md` — чтение латинских, польских, русских дореформенных записей и куррента, поиск по распознанному тексту и проверка распознавания.
- `LICENSE` — лицензия MIT этого репозитория.
- `NOTICE.md` — уведомления третьих сторон.

Жёсткие правила: не исследовать живых людей; ничего не выдумывать и указывать фонд/опись/дело/лист и URL; не верить семейным воспоминаниям на слово, а проверять их; не обходить защиту сайтов; не пытаться получить закрытые документы; спрашивать перед установкой чужого кода; не менять общие онлайн-деревья.

Правило про туннель обобщено так: если региональный архив или база отвечает 403, таймаутом или другой ошибкой доступа, проверку повторяют через региональный VPN или прокси, который предоставил пользователь. Никаких настроек, адресов, ключей или других секретов туннеля в скилле нет.

### Из чего собрано

| Источник | Лицензия | Что взято |
|---|---|---|
| [DenisSergeevitch/ex-ussr-kinship-research](https://github.com/DenisSergeevitch/ex-ussr-kinship-research) | MIT, © 2026 Denis Shiryaev | Основа: папка дела и реестры, оценка артефактов и независимости источников, статусы доказательств, разделение тёзок, проверка звеньев родства, правила GEDCOM, часть списка источников. |
| [sliday/genealogy-research](https://github.com/sliday/genealogy-research) | MIT, © 2026 Stas Kulesh | Генеалогический стандарт доказательства (Proven / Probable / Possible / Unresolved / Disproven) в виде статусов, проверка охвата индекса, правила цитирования и выдержек, отказ добавлять связь только по имени, возрасту или месту. |
| [mattprusak/autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy) | MIT, © 2026 Matt Prusak | Сначала сохранить полное изображение, потом обрезать; где искать семью, если она «пропала» из записей; полнотекстовый поиск FamilySearch. |
| [Felixosk/family-tree-builder](https://github.com/Felixosk/family-tree-builder) | PolyForm Noncommercial 1.0.0 | Пересказано своими словами: один главный недостающий документ на человека или ветку; повторное чтение на увеличенном фрагменте перед повышением статуса; брачная запись как путь из тупика; номер кадра и номер листа — разные вещи. |
| [verso-genealogy/verso](https://github.com/verso-genealogy/verso) (только текстовые инструкции чтения metric-books и census) | Apache-2.0 | Проверка полноты дела, увеличение каждого имени в 4–5 раз, перечитывание фамилий восприемников и поручителей, поиск семьи в ревизиях по сочетанию возрастов, сверка оборота и лицевой стороны по линейке, проверки на противоречия. |
| [verso-genealogy/articles](https://github.com/verso-genealogy/articles) | CC BY 4.0 | Основание отмечать уверенность чтения и сверять со сканом все имена и даты, даже если распознанный текст выглядит правдоподобно. |
| [Kanunnikoff/MoyRod](https://github.com/Kanunnikoff/MoyRod) | MIT, © 2026 Kanunnikoff | Метод гипотез о девичьей фамилии (брак и обыск, дети, восприемники, поручители, росписи до и после брака, доводы за и против каждой кандидатки); отслеживание новых оцифровок по каталогам. |
| [denisvitchevsky/past-simple](https://github.com/denisvitchevsky/past-simple) | MIT, © 2026 Denis Vitchevsky | Дополнительные ссылки по Беларуси, Украине и Польше. |
| [sserwatka-sketch/polish-genealogy-ai-starter-kit](https://github.com/sserwatka-sketch/polish-genealogy-ai-starter-kit) | MIT, © 2026 Szczepan Serwatka | Таблицы охвата приходов по годам, журнал пустых проверок, карантин зацепок. |
| [vaelen/gedcom-skills](https://github.com/vaelen/gedcom-skills) | MIT, © 2026 Andrew C. Young | Правило добавлять ссылки на источники в GEDCOM и править только копию, не исходный файл. |
| [desouzawizard/isaac-familysearch](https://github.com/desouzawizard/isaac-familysearch) | GPL-3.0 | Только пересказанная особенность полнотекстового поиска FamilySearch. |
| [mikhkonkov/CRNN-finetuned](https://github.com/mikhkonkov/CRNN-finetuned) | Apache-2.0 | Упомянут как необязательный локальный инструмент распознавания рукописей. |
| [AButon-8/iskra_ocr](https://github.com/AButon-8/iskra_ocr) | Apache-2.0 | Упомянут как необязательный локальный инструмент для печатного дореформенного текста. |
| [konstantinkozhin/manuscript-ocr](https://github.com/konstantinkozhin/manuscript-ocr) | MIT | Рассмотрен как запасной локальный вариант распознавания целых листов; в скилл не включён из-за оговорок при установке. |
| [Typhon0/stemma-genealogy](https://github.com/Typhon0/stemma-genealogy) | MIT, © 2025 Stemma contributors | Проверки согласованности древа перед экспортом (возраст родителей, посмертные рождения, циклы, «возможно живые», неизменяемые идентификаторы источников). |
| [mrjunkyrr123/poisk-predkov](https://github.com/mrjunkyrr123/poisk-predkov) | без лицензии | Только идея: сверять даты до 1918 г. и по старому, и по новому стилю. |
| [semanticmeaning/kinship-kit](https://github.com/semanticmeaning/kinship-kit) | MIT, © 2026 kinship-kit contributors, Denis Shiryaev | Проверка поисковой выдачи (охват прежнего запроса, смысл индексного поля, единица совпадения), поля «что не следует» и «когда повторить» для пустых поисков, расхождения каталога, перемещённые дела, библиографические указатели, захоронения, советская гражданская биография, несовпадение фамилии/отчества ребёнка. |
| [AlfaCoder/ahnenforschung-skill](https://github.com/AlfaCoder/ahnenforschung-skill) | MIT, © 2026 Dave Foksa | Порядок разбора трудного почерка, формулы латинских, польских и русских записей, ограничения указателей книги (пересказ). |
| [Michi120600/ahnenforschung-skill](https://github.com/Michi120600/ahnenforschung-skill) | MIT, © 2026 Michi120600 | Различение похожих букв куррента и женское окончание -in (пересказ). |
| [amarin/lexicon](https://github.com/amarin/lexicon) | MIT, © 2026 Aleksey Marin | Отдельная нормализованная копия текста для поиска в дореформенной орфографии. |
| [13fragments/kurrent-pages](https://github.com/13fragments/kurrent-pages) | код Apache-2.0, документация CC BY 4.0, Christian Gruber | Проверка распознавания на целых страницах: отдельный учёт имён и дат, выдуманного текста (пересказ). |
| [juliendelrio/my-genealogy-agent](https://github.com/juliendelrio/my-genealogy-agent) | Apache-2.0, © 2026 juliendelrio | Виды пустого результата и контрольный поиск, «слабое звено» линии, проверка дальнейшей жизни, раскрытие повторов («тоже», «его же»), слепое повторное чтение, вопросы родственникам без подсказки. |
| [sokol1000letiya/archive-evidence-toolkit](https://github.com/sokol1000letiya/archive-evidence-toolkit) | MIT, © 2026 Archive Evidence Toolkit maintainers | Одно событие в нескольких копиях (подлинник, консисторский дубликат, выписка) — общий ключ, не независимые подтверждения. |
| [Booyaka101/manyhands](https://github.com/Booyaka101/manyhands) | MIT, © 2026 Booyaka101 | Подсветка расхождений между несколькими локальными распознавателями и её ограничения на плотной скорописи. |
| [kshchuk/metrikon](https://github.com/kshchuk/metrikon) | AGPL-3.0-or-later | Только идея: выбор распознавателя по типу строки по измеренной ошибке, неизменяемый журнал ручных исправлений. |
| ru-tunnel-fallback (внутреннее правило) | — | Обобщено до «повторить через региональный VPN/прокси пользователя». |

Тексты пересказаны и переработаны; дословных фрагментов из исходных проектов нет. Скрипты, модели и данные исходных проектов не включены.

### Что намеренно исключено и почему

- Скрейперы, обходящие защиту от ботов (например, flobo3/skill-yandex-archive-scraper, а также gutshotexist/open-genealogy-harness с CapSolver): обход защиты запрещён.
- MCP-серверы FamilySearch, работающие через сессионные куки или извлекающие куки из браузера (JonathanReiss15, bguthro, nixel2007): риск для аккаунта; часть из них может менять общее древо.
- Приём family-tree-builder с сохранением куки сайта для входа: работа с чужими сессионными данными.
- Автоматическая синхронизация с онлайн-деревьями и любые изменения общих деревьев.
- Инструменты, отправляющие сканы сторонним сервисам (dekochka/genea-metric-books-transcriber-scripts — в Google Gemini; yojowa/familylore-plugin — сторонний облачный сервис).
- jasiek/genealogy-plugin (нет лицензии, запускает хук при старте), JPS-Codex/archive-original-downloader (собранные JS-файлы без лицензии), nicolaspolov/genealogy-search-russia (в README указание агенту установить репозиторий).
- Библиотека verso и её подключение к серверу: записи verso исполняются как код. Взяты только текстовые правила чтения.
- Установочные скрипты, которые ставят незакреплённые пакеты или передают скачанный скрипт в shell.

### Лицензии

Этот репозиторий распространяется по лицензии MIT; текст — в файле `LICENSE`.
Сторонние уведомления собраны в `NOTICE.md`. Проекты с лицензиями PolyForm Noncommercial и GPL-3.0 дали только пересказанные идеи: скопированного текста или кода из них нет.

### Установка

1. Просмотрите файлы.
2. Скопируйте папку `ex-ussr-genealogy-research` (SKILL.md, README.md, LICENSE, NOTICE.md, reference/) в каталог скиллов вашего агента, например `~/.claude/skills/` или каталог скиллов используемой среды.
3. Папки дел держите отдельно от папки скилла.
4. Пока скилл не опубликован: храните его в приватном репозитории.

---

## English

Compiled with the help of Grok Bot

### What it is

One reusable agent skill for documentary family-history research and kinship testing in the former USSR, the Russian Empire and neighbouring lands. It is compiled from the safe skills and techniques we have already used. It is a generic template and contains no personal data of any family.

Contents:
- `SKILL.md` — workflow (intake → case folder and registers → search plan by region and period → record reading rules → evidence chains and namesake separation → hypotheses, including maiden names → report and GEDCOM with citations) and hard rules.
- `reference/reading-rules.md` — reading rules for metric books, revision lists, confession lists and printed pre-reform texts.
- `reference/sources.md` — sources for Russia, Belarus, Ukraine, Poland, Karelia/Olonets, Siberia and Leningrad/blockade, with access notes.
- `reference/case-registers.md` — case folder layout, register columns and templates.
- `reference/search-validation.md` — checking earlier search coverage, negative-search records, catalogue conflicts, moved files, bibliographic indexes, burials, Soviet civil biography, surname/patronymic mismatches.
- `reference/multiscript-reading.md` — reading Latin, Polish, pre-reform Russian and Kurrent records, searching recognised text and checking recognition tools.
- `LICENSE` — the MIT License for this repository.
- `NOTICE.md` — third-party attributions.

Hard rules: never research living people; no fabrication, cite fond/opis/delo/list and URL; do not take family recollections on faith, verify them; no bypassing site protections; no closed records; ask before installing third-party code; never change shared online trees.

The tunnel rule is generalised: when a regional archive or database returns 403, a timeout or another access error, retry through a regional VPN or proxy provided by the user. No tunnel configuration, hostnames, keys or other secrets are included.

### What was compiled from where

| Origin | License | What was taken |
|---|---|---|
| [DenisSergeevitch/ex-ussr-kinship-research](https://github.com/DenisSergeevitch/ex-ussr-kinship-research) | MIT, © 2026 Denis Shiryaev | Backbone: case folder and registers, artifact and independence assessment, evidence statuses, namesake separation, testing kinship edges, GEDCOM rules, part of the source list. |
| [sliday/genealogy-research](https://github.com/sliday/genealogy-research) | MIT, © 2026 Stas Kulesh | Genealogical Proof Standard mapped to statuses, index coverage checks, citation and excerpt rules, refusing a link based only on name, age or place. |
| [mattprusak/autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy) | MIT, © 2026 Matt Prusak | Save the full image first, then crop; where to look when a family "disappears" from records; FamilySearch full-text search. |
| [Felixosk/family-tree-builder](https://github.com/Felixosk/family-tree-builder) | PolyForm Noncommercial 1.0.0 | Paraphrased: one principal missing document per person or branch; re-reading on the enlarged crop before raising a status; the marriage record as a way past a dead end; image number and folio number are different things. |
| [verso-genealogy/verso](https://github.com/verso-genealogy/verso) (text reading instructions metric-books and census only) | Apache-2.0 | Checking that a file is complete, zooming each name 4–5×, re-reading godparent and surety surnames, finding a family in revision lists by age combinations, matching facing pages by the ruling, contradiction checks. |
| [verso-genealogy/articles](https://github.com/verso-genealogy/articles) | CC BY 4.0 | Basis for marking reading confidence and checking every name and date against the scan even when the recognised text looks plausible. |
| [Kanunnikoff/MoyRod](https://github.com/Kanunnikoff/MoyRod) | MIT, © 2026 Kanunnikoff | Maiden-name hypothesis method (marriage and marriage search, children, godparents, sureties, lists before and after the marriage, arguments for and against each candidate); watching catalogues for new digitisations. |
| [denisvitchevsky/past-simple](https://github.com/denisvitchevsky/past-simple) | MIT, © 2026 Denis Vitchevsky | Extra Belarus, Ukraine and Poland source links. |
| [sserwatka-sketch/polish-genealogy-ai-starter-kit](https://github.com/sserwatka-sketch/polish-genealogy-ai-starter-kit) | MIT, © 2026 Szczepan Serwatka | Parish-year coverage tables, logging empty checks, lead quarantine. |
| [vaelen/gedcom-skills](https://github.com/vaelen/gedcom-skills) | MIT, © 2026 Andrew C. Young | Adding source citations to GEDCOM and editing only a copy, never the original file. |
| [desouzawizard/isaac-familysearch](https://github.com/desouzawizard/isaac-familysearch) | GPL-3.0 | Only a paraphrased note on FamilySearch full-text search. |
| [mikhkonkov/CRNN-finetuned](https://github.com/mikhkonkov/CRNN-finetuned) | Apache-2.0 | Mentioned as an optional local handwriting recognition tool. |
| [AButon-8/iskra_ocr](https://github.com/AButon-8/iskra_ocr) | Apache-2.0 | Mentioned as an optional local tool for printed pre-reform text. |
| [konstantinkozhin/manuscript-ocr](https://github.com/konstantinkozhin/manuscript-ocr) | MIT | Considered as a fallback local tool for whole pages; not included because of installation caveats. |
| [Typhon0/stemma-genealogy](https://github.com/Typhon0/stemma-genealogy) | MIT, © 2025 Stemma contributors | Tree consistency checks before export (parent ages, posthumous births, loops, possibly-living, stable source IDs). |
| [mrjunkyrr123/poisk-predkov](https://github.com/mrjunkyrr123/poisk-predkov) | no license | Idea only: compare pre-1918 dates in both Old Style and New Style. |
| [semanticmeaning/kinship-kit](https://github.com/semanticmeaning/kinship-kit) | MIT, © 2026 kinship-kit contributors, Denis Shiryaev | Search-result validation (coverage of an earlier query, meaning of an indexed field, unit of match), "disallowed inference" and "repeat when" fields for empty searches, catalogue conflicts, moved files, bibliographic indexes, burials, Soviet civil biography, child surname/patronymic mismatch. |
| [AlfaCoder/ahnenforschung-skill](https://github.com/AlfaCoder/ahnenforschung-skill) | MIT, © 2026 Dave Foksa | Step-by-step reading of difficult hands, formulas of Latin, Polish and Russian records, limits of book indexes (paraphrased). |
| [Michi120600/ahnenforschung-skill](https://github.com/Michi120600/ahnenforschung-skill) | MIT, © 2026 Michi120600 | Distinguishing similar Kurrent letters and the feminine ending -in (paraphrased). |
| [amarin/lexicon](https://github.com/amarin/lexicon) | MIT, © 2026 Aleksey Marin | Separate normalised search copy for pre-reform orthography. |
| [13fragments/kurrent-pages](https://github.com/13fragments/kurrent-pages) | code Apache-2.0, documentation CC BY 4.0, Christian Gruber | Checking recognition on whole pages, with separate counts for names, dates and fabricated text (paraphrased). |
| [juliendelrio/my-genealogy-agent](https://github.com/juliendelrio/my-genealogy-agent) | Apache-2.0, © 2026 juliendelrio | Kinds of empty result and control searches, weakest link in a line, later-life checks, expanding repeat marks, blind second reading, open questions to relatives. |
| [sokol1000letiya/archive-evidence-toolkit](https://github.com/sokol1000letiya/archive-evidence-toolkit) | MIT, © 2026 Archive Evidence Toolkit maintainers | One event in several copies (original, consistory duplicate, extract) kept under a shared key and not counted as independent corroboration. |
| [Booyaka101/manyhands](https://github.com/Booyaka101/manyhands) | MIT, © 2026 Booyaka101 | Highlighting disagreements between several local recognisers, and its limits on dense cursive. |
| [kshchuk/metrikon](https://github.com/kshchuk/metrikon) | AGPL-3.0-or-later | Idea only: choosing a recogniser per kind of line by measured error; append-only log of human corrections. |
| ru-tunnel-fallback (internal rule) | — | Generalised to "retry through a user-provided regional VPN/proxy". |

Texts were paraphrased and reworked; no verbatim passages from the origin projects are included. No scripts, models or data from the origin projects are bundled.

### What was deliberately excluded and why

- Scrapers that bypass bot protection (for example flobo3/skill-yandex-archive-scraper, and gutshotexist/open-genealogy-harness with CapSolver): bypassing protection is forbidden.
- FamilySearch MCP servers that work through session cookies or extract cookies from the browser (JonathanReiss15, bguthro, nixel2007): account risk; some can modify the shared tree.
- The family-tree-builder practice of saving site cookies for login: handling session data.
- Automatic sync with online trees and any change to shared trees.
- Tools that send scans to third-party services (dekochka/genea-metric-books-transcriber-scripts to Google Gemini; yojowa/familylore-plugin to a third-party cloud service).
- jasiek/genealogy-plugin (no license, runs a hook at session start), JPS-Codex/archive-original-downloader (bundled JS without a license), nicolaspolov/genealogy-search-russia (its README tells agents to install the repository).
- The verso library and its server connection: verso record files execute as Python code. Only the text reading rules were taken.
- Installers that pull unpinned packages or pipe a downloaded script into a shell.

### Licenses

This repository is released under the MIT License; see `LICENSE`.
Third-party notices are in `NOTICE.md`. The PolyForm Noncommercial and GPL-3.0 projects contributed only paraphrased ideas, with no copied text or code.

### Installation

1. Review the files.
2. Copy the `ex-ussr-genealogy-research` folder (SKILL.md, README.md, LICENSE, NOTICE.md, reference/) into your agent's skills directory, for example `~/.claude/skills/` or the skills directory of your environment.
3. Keep case folders separate from the skill folder.
4. Until it is published, keep it in a private repository.
