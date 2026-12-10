# Claude Code: робочий setup і демо для співбесіди

## На чому побудовані правила

Перевірено код `OFD-org/tourniquet-basics` на базі commit `49765b30346d0b0f17c5069eac024727cdb90075`. README вказує походження з `oyakovytskyi/Dima_turniket` і `oyakovytskyi/Dima_turniket_be`.

Актуальний продукт — публічний React/CRA навчальний сайт. `App.tsx` відкриває `/flow` без входу; `usePoll.ts` працює з локальними даними та станом React. API, Google OAuth і PostgreSQL для цього сценарію не потрібні. Старий NestJS API збережений окремо. Історичні частини ARCHITECTURE, CONTRIBUTING і POLL_FLOW не слід сприймати як поточний шлях виконання.

## Що встановлено в репозиторії

- `CLAUDE.md`: коротка карта проєкту, межі поточного продукту й команди skills.
- `.claude/rules/architecture.md`, `frontend.md`, `backend.md`, `style.md`: правила з YAML `paths`, прив'язані до відповідних файлів.
- `.claude/rules/lint.md`, `testing.md`, `security.md`: загальні правила перевірки й роботи з даними.
- `.claude/skills/tutorial-change/SKILL.md`: зміна UI/навігації з перевіркою активного flow.
- `.claude/skills/verify-change/SKILL.md`: вибір перевірок і чесний звіт про результат.
- `.claude/skills/review-change/SKILL.md`: review diff без редагування.

Формати звірено з офіційною документацією [Claude memory/rules](https://code.claude.com/docs/en/memory) та [skills](https://code.claude.com/docs/en/skills). Skills доступні за назвою і для автоматичного добору за описом. Немає автоматичного деплою, hooks, MCP-серверів, сторонніх agents або широких дозволів на команди: для цих трьох workflow вони не потрібні. Конфігурації ESLint, TypeScript, залежності та runtime-код не змінено.

## Запуск

Установи Claude Code за офіційною інструкцією та авторизуйся у своєму обліковому записі. У корені checkout:

```sh
pnpm --version
pnpm install --frozen-lockfile
claude
```

Очікувана версія pnpm — 9.15.0 з `package.json`. README вказує Node 20+ для legacy, а для Vercel — Node 24.x; використовуй середовище цільового розгортання перед релізом. У сесії переглянь `/memory` і доступні `/tutorial-change`, `/verify-change`, `/review-change`. Якщо skill не з'явився, перезапусти Claude в корені репозиторію. Перевірка файлів setup не замінює цей live smoke у твоїй версії CLI.

Персональні налаштування тримай у `.claude/settings.local.json`, а локальні нотатки — у `CLAUDE.local.md`: обидва шляхи ігноруються Git. Не вимикай стандартні запити дозволів інструментів.

Для UI відкрий другий термінал і запусти `pnpm dev:web`. Бекенд і `.env` не потрібні. Не запускай `pnpm dev` для звичайної демонстрації: ця команда також стартує legacy API.

## Реальні quality gates

Точні команди наведено в [lint rule](../.claude/rules/lint.md) і [testing rule](../.claude/rules/testing.md).

- `pnpm lint` не означає повну перевірку: web-script — echo, API-script містить `--fix`. Для review використовуємо прямий ESLint без виправлень.
- Web має `usePoll.test.ts` з чотирма test cases (один параметризований). Це регресійні перевірки flow, не повний E2E чи медична валідація.
- API має Jest-конфігурацію, але на базовому commit немає `*.spec.ts`; файл для `test:e2e` також відсутній.
- У Git немає `.github/workflows`. `vercel.json`, `render.yaml` і Dockerfile описують deployment, але не доводять наявність CI quality gates.
- README раніше посилався на `.cursor/rules/`, хоча `.cursor/` ігнорується і таких файлів у Git немає. Новий setup реально версіонується.

У legacy API також є відомі обмеження: немає глобального ValidationPipe, коментар «admin» біля results не забезпечує перевірку ролі/власника, TypeORM має `synchronize: true`. Цей PR документує контекст для майбутньої роботи; він не усуває ці проблеми й не є security-аудитом або дозволом на production-запуск.

## Демо на 10–15 хвилин

### Перевірка під час підготовки setup (2026-12-10)

Середовище: Windows, Node 22.12.0, pnpm 9.15.0; залежності встановлено з frozen lockfile та `--ignore-scripts`. Runtime-файли й lockfile не змінювалися, тому результати нижче характеризують базовий код.

- Пройшли: web ESLint без `--fix`; TypeScript `--noEmit` для обох apps; усі 4 web-тести з `CI=true`; `pnpm build:web` з `CI=true`; `pnpm build:api`.
- API ESLint: 584 наявні errors (583 позначені ESLint як потенційно виправні автоматично). Масове форматування не виконувалося.
- API Jest: exit 1, `No tests found` — у `src` немає `*.spec.ts`.
- Пройшли: парсинг YAML frontmatter всіх skills/scoped rules, відповідність glob-шляхів tracked files (окрім явно зарезервованого `packages/**/*`), локальні посилання README/цього документа та `git diff --check`.
- Не виконано: live-завантаження setup у Claude Code, бо `claude` відсутній у PATH; інтерактивний UI smoke, production deployment і DB integration. Перед співбесідою пройди описаний нижче сценарій у своєму CLI.

### Сценарій

1. **Контекст, 2 хв.** Покажи CLAUDE.md і один `paths` rule. Поясни, чому публічний flow локальний, а наявність auth-файлів не означає, що авторизація активна.
2. **Завдання, 2 хв.** На окремій demo-гілці попроси додати тест скидання прогресу після unmount/remount. Це показує роботу з реальним кодом без зміни медичних рекомендацій.
3. **Виконання, 4 хв.** Прочитай план, перевір файли, подивись diff і запусти тест. Поясни, що саме assert перевіряє та чого він не доводить.
4. **Review, 3 хв.** Запусти `/review-change`, перевір висновки власноруч. Потім `/verify-change` і покажи справжні результати, зокрема baseline failures.
5. **UI, 2 хв.** Home → Start → Next → Back, UK/EN, перезавантаження. У Network покажи відсутність auth/poll запитів.

Приклад запиту:

```text
/tutorial-change Додай регресійний тест у usePoll.test.ts:
просунутися вперед, unmount, створити новий hook і перевірити
початковий вузол, step=1 та canGoBack=false.
Не змінюй production-код, медичний текст, edges або залежності,
якщо тест не демонструє дефект. Спочатку покажи короткий план.
```

Фраза для пояснення підходу: «Я задаю AI межі архітектури та критерії прийняття. Він допомагає знайти й реалізувати зміну, а я перевіряю diff, поведінку та результати команд. Rules зберігають контекст, skills повторюють корисний workflow, а якість підтверджують перевірки й review».

Не представляй цей щойно підготовлений setup як рік щоденного використання. Проведи кілька реальних задач, збережи diff і фактичний час виконання та розкажи, що покращив після практики. Показуй лише репозиторії, які маєш право демонструвати.
