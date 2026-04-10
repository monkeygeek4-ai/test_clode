# CHANGELOG — Content Factory (Claude Code)

## v2.6 — 2026-03-25
### Скиллы
- **text-posts v1.0** — НОВЫЙ: ядро текстового контента (3 файла: SKILL.md, post-anatomy.md, hooks-and-cta.md)
- **storytelling v2.0** — +kadyrov-techniques.md (7 техник человечного письма), +kartoz-techniques.md (6 техник продюсерского письма), обновлён File Router
- **threads v2.0** — облегчён до обёртки над text-posts (copywriting + hooks вынесены в text-posts)
- **telegram v2.0** — облегчён до обёртки над text-posts
- **selling-meanings v2.3** — добавлен путь "смысл -> пост" через text-posts, место в цепочке
- **youtube v2.0** — добавлена интеграция с цепочкой storytelling/text-posts
### Архитектура
- Новая цепочка: copywriting (фундамент) -> text-posts (ядро) -> threads/telegram (обёртки)
- storytelling (драматургия) -> youtube (видео)
- selling-meanings -> text-posts (смысл -> пост)

## v2.5 — 2026-03-22

### Security Audit
- **notion-ops** — убраны все личные Database ID. Скилл стал универсальным с автонастройкой через Notion API. Добавлен гайд: создание постов, чтение комментариев, поиск, обновление. Защита от prompt injection.
- **laozhang-api** — убран захардкоженный API-ключ и личные файловые пути.
- **reels** — убраны личные файловые пути из references.
- Notion-токен перегенерирован, LaoZhang API key отозван.
- Создан `scripts/check-sensitive.sh` — автопроверка на утечку токенов, путей, DB ID перед каждым релизом. Все 29 скиллов прошли проверку.

### Deep Skill Audit — все 29 скиллов
Каждый скилл прошёл: анализ функционала + исследование лучших практик 2026 + распределение по тирам + план усиления.

**BASE (19 скиллов)** — ядро бесплатного конструктора:
- **agent-architect** — 13 файлов, полный пайплайн создания AI-агентов. Plan: рефлексия между шагами, confidence thresholds, tool schemas.
- **audience-lens** — 4 файла, двухуровневая оценка контента через аватаров ЦА. Plan: SSR-метод, 4-й критик Differentiation, feedback loop с реальным engagement.
- **carousel** — 13 файлов, полный рендер-пайплайн до PNG. Plan: QA-rubric, C.A.R.O.U.S.E.L framework, mobile-first 30pt, save-CTA.
- **copywriting** — 5 файлов, метод Халилова + Шугерман + StoryBrand + Kennedy. Plan: platform-specific адаптация.
- **customer-research** — 20 файлов, 6-шаговое исследование аудитории. ВХОД в цепочку. Plan: шаблоны анкет, синтетические интервью.
- **editing** — 3 файла, Ильяхов + Панда. Plan: больше примеров до/после, чеклист редактуры.
- **headlines** — 3 файла, формулы заголовков и хуков. Plan: A/B scoring, bank хуков по нишам.
- **memory-system** — 3 файла, память между сессиями Claude Code. Must-have.
- **notion-ops** — 2 файла, Notion-интеграция с API-гайдом. Универсальный.
- **offer-core** — 6 файлов, ядро оффера. Фундамент для продаж.
- **personal-unpacking** — 7 файлов, распаковка эксперта. ВХОД в систему.
- **reels** — 7 файлов, вертикальный контент + воронки. Plan: тренды 2026.
- **selling-meanings** — 20 файлов, продающие смыслы. Ядро контент-стратегии.
- **shared-learnings** — 5 файлов, общие паттерны и антипаттерны. Справочник.
- **storytelling** — 12 файлов, 3-актная структура + 18 триггеров. Ядро.
- **telegram** — 3 файла, контент для ТГ. Plan: воронки, прогревы, форматы.
- **threads** — 8 файлов, полный цикл Threads. Главная платформа.
- **unpacking** — 5 файлов, распаковка смыслов, 8 столбиков.
- **youtube** — 16 файлов, полный YouTube-пайплайн. Plan: Shorts интеграция.

**PREMIUM (9 скиллов)** — платные тиры:
- **heygen** — 3 файла, AI-аватары с озвучкой. Требует платный сервис.
- **launch** — 6 файлов, PLF + Тимочко. Продвинутая запуск-стратегия.
- **nano-banana** — 20 файлов, генерация изображений через Gemini. Огромная промпт-библиотека.
- **prompt-engineer** — 7 файлов, продвинутые техники промптинга.
- **seo-blog-writer** — 1 файл, SEO-статьи. Требует сайт.
- **skill-creator** — 6 файлов, создание новых скиллов.
- **swipefile** — 8 файлов, система насмотренности через Notion.
- **timelapse-creator** — 1 файл, AI-таймлапсы через Veo.
- **veo-video** — 9 файлов, генерация видео через Veo 3.1.

**INFRA (1)** — внутренняя инфраструктура:
- **laozhang-api** — техническая обвязка API генерации изображений.

---

## v2.4 — 2026-03-19

### Агенты
- **21 агент** мигрирован в `.claude/agents/` — Claude Code видит их как subagents
- Плоская структура: все агенты в одной папке с говорящими именами
- Формат: frontmatter (name + description) на английском, контентная экспертиза на русском
- Агенты автоматически подхватываются Claude Code без ручной настройки

### Новые агенты (мигрированы из старого формата)

**Производство (6):**
- `threads-writer` — вирусные посты для Threads (VISP, хуки, серии)
- `youtube-producer` — 8-стадийный pipeline от идеи до публикации
- `vertical-content` — Reels/Shorts/TikTok (200M тест, 10 техник)
- `content-pipeline` — 10-стадийный конвейер контента с quality gates
- `thumbnail-generator` — промпты для обложек YouTube (Nano Banana)
- `transcription-processor` — транскрипции в структурированный markdown

**Стратегия (3):**
- `strategist` — позиционирование, воронки, стратегия каналов
- `selling-meanings` — извлечение и усиление продающих смыслов
- `project-architect` — создание проектов, модульная архитектура

**Продукт (3):**
- `offer-core` — ядро оффера (тест "конференция", формула)
- `meaning-unpacking` — распаковка смыслов для лендингов (8 столбиков)
- `product-matrix` — продуктовая матрица и ценообразование

**Аудитория (3):**
- `customer-research` — 6-шаговое исследование клиента
- `custdev-deep` — глубинные интервью, анализ конкурентов, сегментация
- `segment-selection` — 5 шагов выбора сегмента до интервью

**Аналитика и QA (6):**
- `analyst` — метрики платформ, benchmarks, learning loop
- `creative-critic` — оценка креативности и эмоций (0-100)
- `sales-critic` — оценка конверсионного потенциала (0-100)
- `structure-critic` — оценка логики и структуры (0-100)
- `learning-agent` — извлечение паттернов из сессий
- `qa-reviewer` — контроль качества перед публикацией

### Удалённые агенты (не мигрированы)
- `ai-operator` — функциональность встроена в CLAUDE.md
- `audience-template` — это шаблон файла, не агент
- `constructor-manager` — внутренний инструмент разработчика
- `customer-research/ai-automation` — устаревшие внешние сервисы

### Инфраструктура
- CLAUDE.md обновлён: таблица агентов ссылается на `.claude/agents/`
- README.md обновлён: добавлена таблица 21 агента, обновлена структура
- docs/update-guide.md обновлён: `.claude/agents/` в списке обновляемых компонентов
- docs/agents-guide.md обновлён: полное описание новой системы агентов
- Старые агенты в `agents/` сохранены для обратной совместимости

---

## v2.3 — 2026-03-14
### Скиллы
- 29 скиллов Claude Code (отдельный формат от OpenClaw)
- Общие references/ между платформами

### Инфраструктура
- Выделен как отдельный продукт в `products/claude-code/`
- GitHub-дистрибуция через `maximgalson/content-factory`

---

## v2.2 — 2026-03-10
- Content repurposer добавлен
- Shared-learnings + laozhang объединены

---

## v2.1 — 2026-03-09
- Две платформы в одном репо: Claude Code + OpenClaw
- Раздельные SKILL.md, общие references/

---

## v2.0 — 2026-03-07
- Полная реструктуризация
- 3 тарифа: конструктор / 5 агентов / VIP

---

## v1.0 — 2026-02-21
- Первый релиз
- Claude Code + OpenClaw editions
