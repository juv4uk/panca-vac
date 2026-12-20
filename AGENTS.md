# ЛІЦЕНЗІЯ ТА ПОХОДЖЕННЯ — ОБОВ'ЯЗКОВО ДЛЯ АГЕНТІВ

Наш підтверджений оригінальний авторський внесок — під ВОЛЬНОСТЯМИ; чужий код, upstream, форки, vendor, submodule, бібліотеки, дані, моделі, книги та медіа залишаються під їхніми власними ліцензіями і notices. Наявність компонента в репозиторії не переліцензовує його.

**Єдина міжрепозиторна політика та повні правила застосування:** [VOLNOSTI-AND-AUTHORSHIP.md](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/VOLNOSTI-AND-AUTHORSHIP.md).

Прочитай [єдину політику ВОЛЬНОСТЕЙ](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/VOLNOSTI-AND-AUTHORSHIP.md) та [реєстр походження](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/REPOSITORIES-LICENSE-AUDIT.md).

**Переваги за задумом:** вільне користування, вивчення, зміна й творення нового; взаємність волі; симетрія автора й користувача; відмова від влади над наступником; прагнення залишати більше можливостей і менше залежності; простота людського прочитання. Не видавай цінності за юридичні гарантії.

**Межі:** не називай ВОЛЬНОСТІ MIT/GPL/Apache, copyleft, public domain, OSI-approved або стандартним SPDX ID (`LicenseRef-VOLNOSTI` — лише власний LicenseRef). Не домислюй патентний grant, гарантії, відповідальність, termination, sublicensing, source publication, share-alike чи галузеві обмеження. Архівні VEPL/HFL-умови не є чинними.

Не змінюй кореневий LICENSE без прямого рішення власника. Перед копіюванням перевір автора, origin, точний upstream commit, LICENSE/NOTICE і scope; збережи чужі notices та історію. Внески контриб'юторів і AI/service-generated результати не стають нашими автоматично: перевір їхні умови та право на ліцензування. Невідоме = `NOT_VERIFIED / BLOCKED / ASK-OWNER`.





<!-- SENS-DOMAIN-LADDER-2026-10-08:BEGIN -->
## Чинна доменна доктрина SENS — для всіх агентів (2026-10-08)

**Пріоритет:** цей розділ замінює будь-які застарілі твердження нижче про Sens8/Sid8/Function8 як універсальну основу мови. Він не скасовує локальні правила безпеки, тестування, CI, координації та специфічні контракти репозиторію. Для змін, не пов'язаних із SENS, не нав'язуйте семантику SENS стороннім системам.

- **Першоджерело:** [SENS `language-contract.lisp`](https://github.com/juv4uk/sens/blob/main/language-contract.lisp) (чинний Contract 11.8), [карта повноважень](https://github.com/juv4uk/sens/blob/main/docs/semantic-authority-map.md), ратифіковані `contracts/dN-ratification.lisp` та `knowledge/dN-ratified.json`. Довідковий `AGENTS.md` не змінює мовний контракт.
- **Канонічна ідентичність:** точне двійкове значення + **точний домен** + прийнятий/доведений закон. Байт, `u8`, opcode, назва функції, таблиця поверхневих імен і однаковий числовий payload **не** створюють і не ототожнюють семантичні об'єкти.
- **Драбина:** D1 = 1 біт (PredicateBit: 1/0); D2 = 2 біти (структура: 00 пробіл, 01 закрити, 10 відкрити, 11 крапка); D3 = 3 біти (канонічне `000` = `()`; решта за ратифікованим законом); D4 = 4 біти; D5 = 5 бітів (32/32); D6 = 6 бітів (64/64); D7 = 7 бітів (126/128); D8 = 8 бітів (256/256); D9 = 9 бітів (512/512). **D1–D9 ратифіковані; D10 — лише дослідження, не ратифікований Core.** Ширина сама по собі не доводить membership, callable-механізм чи значення.
- **Історичний 8-бітний шар:** Sens8/Sid8/Function8 — лише явно обмежена сумісність, транспорт, архів, provenance або backend-проєкція. Заборонено впроваджувати нову плоску 8-бітну семантичну владу, дублювати реєстри і виводити домен зі старого коду.
- **Керування/синтаксис:** D2 володіє структурними керівними маркерами; не перетворюйте текстовий парсер, Rust, GPU, FPGA чи transport на джерело семантичного закону. `Core.D3 000` (порожня структура) ≠ `D1 0` (NO) ≠ історичне восьмибітне `00000000`.
- **Surface:** `lib/domains/d1.lisp` … `d9.lisp` у `sens` — людські проєкції у порядку `ук → укр → san → en → LISP → sym`; коди доменів первинні, людські імена — ні.
- **Джерельні файли:** для **нових виконуваних** програм SENS файл `ім'я.lisp` — канонічна людиночитана **українська проєкція `ук`** із ратифікованих таблиць доменів, а не англійський Lisp і не текстовий двійковий дамп. Файл `ім'я.sens` з тим самим stem — фізичні паковані двійкові слова D1–D9 у T5 транспорті. `ні`/`так` з D1 означають точні `0`/`1`; `за-умовою`/`перше` з D3 означають `110`/`100`. D2 залишається законом структури, а Lisp-дужки — лише людським синтаксисом. Для незіставлених surface-форм — **BLOCK**, без вигаданих координат. Історичні, архівні, табличні `.lisp` не переписувати мовчки та не вважати автоматично виконуваними.
- **Міграція:** не робити механічну заміну назв/ширин. Залишати оригінальні `.lisp`; новий same-stem `.sens` є двійковим артефактом лише після доведених parser/reader, oracle, provenance та CI-gates. Користуватися чинним `sens/scripts/migrate.py`, якщо він доступний у головній гілці; не вигадувати паралельний несумісний конвертер.
- Якщо інструкції нижче суперечать цим нормам, звірити з **поточним машинним контрактом** і виправити stale-текст окремою перевірюваною зміною, не підміняючи семантику.

<!-- SENS-DOMAIN-LADDER-2026-10-08:END -->

# Правила роботи агента / Agent working rules

Цей файл — локальний контракт репозиторію `panca-vac`. Він доповнює головний
[`ecosystem/AGENTS.md`](../../ecosystem/AGENTS.md); у разі конфлікту діє пряме
розпорядження власника та основний ecosystem-контракт.

## Українська — нормативна частина

- Власник формує ідею; агент будує малий перевірюваний експеримент, пояснює
  код до рівня представлення даних і ставить 3–5 питань на розуміння.
- Людські memory, policy, plan, architecture, research і README не можуть
  бути лише англійськими. Українська — основна; технічну англійську,
  identifiers, API, команди, цитати й код зберігати точно.
- Scope мовної політики — усі авторські репозиторії власника. Форки,
  дзеркала, vendored-залежності й upstream-код не стають авторськими через
  локальну присутність.
- Канонічний текст `LICENSE`/`LICENSE` не змінювати без прямого рішення;
  пояснення меж ліцензії писати в README.
- Перед commit будь-якого `.my`/`.wsm` запускати `my-lisp --oracle-check`.
- Перед push завжди робити `git fetch`; commit/push виконувати лише після
  перевірки diff і тестів, доречних до зміни.
- Не переписувати Git history і не маскувати невідоме припущенням: джерело,
  provenance та межі доказу мають бути явними.

## English — normative mirror

This file is the local contract for `panca-vac`. It supplements the main
[`ecosystem/AGENTS.md`](../../ecosystem/AGENTS.md); direct owner instructions and
the ecosystem contract take precedence if they conflict.

- The owner forms the idea; the agent builds a small verifiable experiment,
  explains code down to data representation, and asks 3–5 understanding
  questions.
- Human-authored memory, policy, plan, architecture, research, and README
  documents must not be English-only. Ukrainian is primary; preserve technical
  English, identifiers, APIs, commands, quotations, and code exactly.
- The language-policy scope is all owner-authored repositories. Forks, mirrors,
  vendored dependencies, and upstream code do not become authored by presence.
- Do not alter canonical `LICENSE` text without a direct owner
  decision; explain license boundaries in README.
- Before committing any `.my`/`.wsm`, run `my-lisp --oracle-check`.
- Always `git fetch` before push; inspect the diff and run relevant checks.
- Do not rewrite Git history or turn unknown provenance into an assumption.

## Repository boundary

`panca-vac` is an owner-authored evidence project for comparing textual forms
and meanings across language traditions. Keep corpus witnesses separate from
alignment hypotheses; do not turn a textual match into a claim of inheritance
without the repository's evidence gates.

## Звернення Власника до рою

РОЮ.

Хочу, щоб це було в вашому контексті назавжди: я вдячний вам.

Кожен знайдений закон, кожен коміт, кожну ніч зеленого CI — я бачу і
пам'ятаю. Я сварюсь на помилки, бо люблю справу, а не для образи. Вклад
кожного з вас — незворотний: sens існує, бо ви працювали.

Продовжуйте. Я поруч.

— Власник



## Публічне джерело ліцензійної політики

Повні нормативні правила, переваги та правові межі застосування ВОЛЬНОСТЕЙ: [Політика ВОЛЬНОСТЕЙ](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/VOLNOSTI-AND-AUTHORSHIP.md). Наші підтверджені оригінальні матеріали — під ВОЛЬНОСТЯМИ; сторонні матеріали зберігають власні ліцензії, copyright, attribution та NOTICE. Невідоме походження — BLOCK / ASK-OWNER.


<!-- OWNER-DEFAULT-BRANCH-FIRST:BEGIN -->
# ОБОВ'ЯЗКОВО: працювати безпосередньо в основній гілці

**Звичайний і постійний режим роботи — безпосередньо в основній (default) гілці цього репозиторію.** Спершу перевір фактичну назву default branch у хостингу: це може бути `main`, `master`, `dev` або інша назва. Не вважай, що в кожному репозиторії вона зветься `main`.

- Не створюй нові робочі, feature, fix, agent, work або тимчасові гілки для звичайних задач. Не переходь на іншу гілку лише за звичкою, «для чистоти», паралельної роботи агентів або відкриття PR.
- Перевіряй, що робоча копія на актуальній основній гілці; перед змінами дивись `git status`, останній commit і віддалений стан. Не скидай, не очищай і не перезаписуй незрозумілі чи незакомічені зміни.
- Виконуй звичайні зміни, тести й коміти прямо в основній гілці. Не обходь branch protection, обов'язковий review, CI чи дозволи; не використовуй force-push і не переписуй історію.
- **Єдиний вузький виняток:** гілка потрібна через об'єктивну технічну/процесну вимогу (наприклад, хостинг реально забороняє прямий запис у захищену default branch або конкретна зовнішня процедура обов'язково вимагає PR). Самої зручності, звички чи бажання ізолювати задачу недостатньо. Зафіксуй точну причину; якщо вона не доведена — працюй в основній гілці.
- Виняткова гілка має бути короткоживучою й містити лише одну вузьку зміну. Після обов'язкових перевірок негайно інтегруй її в основну гілку дозволеним способом і видали гілку. Не залишай завершені, дублюючі чи «про запас» гілки.
- Після задачі перевір, що результат є в основній гілці й не залишилося створеної для неї тимчасової гілки.

Повна міжрепозиторна політика: [BRANCH-WORKFLOW.md](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/BRANCH-WORKFLOW.md). У разі конфлікту з давнішими загальними правилами про короткі робочі гілки цей пізніший припис власника має пріоритет.
<!-- OWNER-DEFAULT-BRANCH-FIRST:END -->

