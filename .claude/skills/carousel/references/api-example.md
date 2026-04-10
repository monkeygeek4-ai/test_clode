# LaoZhang API — пример генерации фона

## Генерация AI-фона через Gemini

```javascript
// Пример генерации фона
const response = await fetch(`${BASE_URL}/v1beta/models/gemini-3-pro-image-preview:generateContent`, {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${API_KEY}`, 'Content-Type': 'application/json' },
  body: JSON.stringify({
    contents: [{ parts: [{ text: "ПРОМПТ ФОНА (без текста)" }] }],
    generationConfig: {
      responseModalities: ["IMAGE"],
      imageConfig: { aspectRatio: "3:4", imageSize: "4K" }
    }
  })
});
```

## Параметры

| Параметр | Значение | Описание |
|----------|----------|----------|
| Модель | `gemini-3-pro-image-preview` | Через LaoZhang API |
| Aspect Ratio | 3:4 | Вертикальный формат для Instagram |
| Размер | 4K | Максимальное качество |
| Текст | НЕТ | Текст накладывается через HTML-шаблон |

## Важно

- Промпт должен генерировать ЧИСТЫЙ фон без текста
- Кириллический текст Gemini рендерит с ошибками — текст ТОЛЬКО через HTML
- Hex-коды в промптах Gemini может отрисовать как текст на картинке
- Получить ключ: https://api.laozhang.ai (от $1 за 100+ картинок)
