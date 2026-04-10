# Prompt Templates — Шаблоны промптов

Готовые шаблоны для генерации изображений через LaoZhang API / Gemini 3 Pro Image.

## Категории

### 1. Портреты и аватары
```
Professional headshot of [PERSON DESCRIPTION], studio lighting,
shallow depth of field, neutral background, confident expression,
shot on Canon EOS R5, 85mm f/1.4
```

### 2. Обложки для контента
```
Bold typography overlay mockup, [TOPIC] theme, modern gradient
background [COLORS], clean minimalist design, social media ready
```

### 3. Метафоры и концепции
```
Visual metaphor for [CONCEPT], photorealistic style, dramatic
lighting, cinematic composition, [MOOD] atmosphere,
high detail, 4K resolution
```

### 4. Продуктовые
```
Product showcase of [PRODUCT], floating in air, soft shadows,
gradient background, premium feel, commercial photography style
```

### 5. Lifestyle / Behind the scenes
```
Candid shot of [PERSON] working at [LOCATION], natural light
from window, warm tones, authentic feel, documentary style
```

## Стили

| Стиль | Ключевые слова |
|-------|---------------|
| Фотореализм | photorealistic, shot on Canon, 85mm, natural light |
| Кинематограф | cinematic, anamorphic, film grain, color grading |
| Минимализм | minimalist, clean, white space, geometric |
| Неон | neon lights, cyberpunk, vibrant colors, dark background |
| Винтаж | vintage, film photography, faded colors, retro |

## Частые ошибки

- Промпт на русском — модели лучше понимают английский
- Слишком длинный промпт — оптимально 30-60 слов
- Без указания стиля — результат непредсказуем
- Абстрактные описания — нужна конкретика (цвета, материалы, освещение)

## Библиотека готовых промптов

11 JSON-файлов в `prompt-library/` по категориям:
- `profile-avatar.json` — портреты и аватары
- `youtube-thumbnail.json` — превью YouTube
- `social-media-post.json` — посты для соцсетей
- `product-marketing.json` — продуктовый маркетинг
- `ecommerce-main-image.json` — e-commerce
- `poster-flyer.json` — постеры и флаеры
- `app-web-design.json` — UI/UX дизайн
- `comic-storyboard.json` — комиксы и сториборды
- `game-asset.json` — игровые ассеты
- `infographic-edu-visual.json` — инфографика
- `others.json` — прочее
