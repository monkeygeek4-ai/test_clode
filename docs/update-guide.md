# Гайд по обновлениям

Как получать обновления skills и agents без потери твоих данных.

---

## Золотое правило

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ✅ ОБНОВЛЯТЬ:              ❌ НЕ ТРОГАТЬ:                     │
│   ├── .claude/skills/*       └── projects/{твой-проект}/*      │
│   ├── .claude/agents/*           ├── brand/                    │
│   ├── docs/*                     ├── strategy/                 │
│   ├── projects/_template/*       ├── content/                  │
│   ├── README.md                  ├── learning/                 │
│   ├── CLAUDE.md                  └── CLAUDE.md (проекта)       │
│   └── CHANGELOG.md                                             │
│                                                                 │
│   _template = шаблон             {твой-проект} = ТВОИ ДАННЫЕ   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Простое правило:** `projects/_template/` можно обновлять (это шаблон). `projects/{любое-другое-имя}/` — твои данные, никогда не трогай при обновлении.

---

## Что обновляется

| Компонент | Частота | Пример |
|-----------|---------|--------|
| **Skills** | Еженедельно | Новые техники, хуки, формулы |
| **Agents** | Ежемесячно | Новые агенты, улучшения пайплайна |
| **Architecture** | Редко | Фундаментальные изменения |

---

## Способ 1: Автоматический (рекомендуется)

```bash
./update.sh
```

Скрипт сам:
- Проверит есть ли обновления
- Покажет что нового
- Обновит скиллы, агенты и доки
- Сохранит твои данные (brand/, learning/, projects/)

Если конфликт — покажет какие файлы, поможет решить.

---

## Способ 2: ZIP (если нет git)

**Обновление (пошагово):**

1. **Скачай** свежую версию: https://github.com/maximgalson/content-factory → Code → Download ZIP
2. **Распакуй** в отдельную папку (например, `content-factory-new`)
3. **Скопируй** только системные файлы:

```
ИЗ content-factory-new/     →     В content-factory/
├── .claude/skills/*              ├── .claude/skills/       ✅ ЗАМЕНИТЬ
├── .claude/agents/*              ├── .claude/agents/       ✅ ЗАМЕНИТЬ
├── docs/*                        ├── docs/                 ✅ ЗАМЕНИТЬ
├── projects/_template/*          ├── projects/_template/   ✅ ЗАМЕНИТЬ
├── README.md                     ├── README.md             ✅ ЗАМЕНИТЬ
├── CLAUDE.md                     ├── CLAUDE.md             ✅ ЗАМЕНИТЬ
├── CHANGELOG.md                  └── CHANGELOG.md          ✅ ЗАМЕНИТЬ

                                  └── projects/my-project/  ❌ НЕ ТРОГАТЬ!
```

4. **Удали** папку `content-factory-new`

**Команды для копирования (Mac/Linux):**
```bash
# Замена системных файлов
cp -r content-factory-new/.claude/skills/* content-factory/.claude/skills/
cp -r content-factory-new/.claude/agents/* content-factory/.claude/agents/
cp -r content-factory-new/docs/* content-factory/docs/
cp -r content-factory-new/projects/_template/* content-factory/projects/_template/
cp content-factory-new/README.md content-factory/
cp content-factory-new/CLAUDE.md content-factory/
cp content-factory-new/CHANGELOG.md content-factory/
```

---

## Версионирование

Текущая версия конструктора: см. файл `VERSION`

Каждый skill имеет версию в frontmatter:

```yaml
---
name: youtube
version: 1.0.0
updated: 2026-01-17
---
```

Полная история изменений: [CHANGELOG.md](CHANGELOG.md)

---

## Если изменил skill под себя

1. **Сохрани** свою версию:
   ```bash
   cp -r .claude/skills/youtube .claude/skills/youtube-backup
   ```

2. **Обнови** из источника

3. **Перенеси** свои изменения вручную

---

## Анонсы обновлений

Новые версии анонсируются в:
закрытом канале Фабрика Контента ()
- Telegram-канал [@galsonproai](https://t.me/galsonproai)
- Coworking эфиры (разбор новых features)

---

## Поддержка

Сайт: [galson.pro](https://galson.pro) | Поддержка: [@galsonproAIbot](https://t.me/galsonproAIbot?start=support) | Канал: [@galsonproai](https://t.me/galsonproai)

---

*Фабрика Контента v2.4*
*Макс Галсон • [galson.pro](https://galson.pro)*
