# HTML-шаблон карусели — структура

Шаблон адаптируется под бренд-кит. Основные элементы:

## Слайд с AI-фоном

```html
<div class="slide">
  <img class="bg" src="[AI-фон]">                    <!-- 100% cover -->
  <div class="overlay">                                <!-- gradient снизу -->
    <div class="title">[ЗАГОЛОВОК]</div>               <!-- brand font, bold -->
    <div class="desc">[ОПИСАНИЕ]</div>                 <!-- lighter weight -->
  </div>
  <div class="handle">@[аккаунт]</div>                <!-- мелко, прозрачный -->
</div>
```

## Слайд со скриншотом

```html
<div class="slide">
  <div class="top">
    <div class="title">[ЗАГОЛОВОК]</div>
  </div>
  <div class="screenshot-wrap">
    <img class="screenshot" src="[скриншот]">          <!-- rounded, shadow -->
  </div>
  <div class="bottom">
    <div class="url">[ссылка]</div>
    <div class="handle">@[аккаунт]</div>
  </div>
</div>
```

## Файлы рендера

| Файл | Назначение |
|------|-----------|
| `render/template.html` | HTML-шаблон (генерируется под бренд) |
| `render/render.js` | Playwright рендер-скрипт |
| `render/grab-screenshots.js` | Скрипт захвата скриншотов с GitHub/сайтов |
