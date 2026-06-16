# Melvin AI Brain

N8N workflow для голосового ассистента Мелвин на ESP32.

## Архитектура воркфлоу

```
Webhook (POST /melvin)
  ↓
Validate Input (IF: audioBase64 валиден)
  ↓ да                     ↓ нет
Load History          → Respond: «Ничего не услышал»
  ↓
Gemini 2.5 Flash (STT + LLM)
  ↓
Extract & Clean Text
  ↓
Save History
  ↓
Respond: { text_spoken }
```

## Входящий запрос от ESP32

```json
{
  "audioBase64": "<base64 WAV>",
  "audioSize": 165420,
  "mimeType": "audio/wav"
}
```

## Ответ воркфлоу

```json
{
  "text_spoken": "Текст ответа Мелвина"
}
```

## Переменные окружения

| Переменная | Описание |
|---|---|
| `GEMINI_API_KEY` | API ключ Google Gemini |

> ⚠️ Никогда не коммить API ключи в репозиторий. Используй n8n Credentials или переменные окружения.

## Версии

- Воркфлоу: v6 (исправленный)
- Модель: `gemini-2.5-flash`
- N8N: 1.x+
