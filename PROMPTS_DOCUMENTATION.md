# FlowTest AI Prompts Documentation

Этот документ содержит все AI промты, используемые в приложении FlowTest, с подробным описанием их назначения.

## Оглавление

1. [Системные промты](#системные-промты)
   - [OpenAI System Prompt](#openai-system-prompt)
   - [Gemini System Prompt](#gemini-system-prompt)
   - [Bedrock Claude System Prompt](#bedrock-claude-system-prompt)
2. [Промты для генерации схем функций](#промты-для-генерации-схем-функций)
3. [Промты пользовательского интерфейса](#промты-пользовательского-интерфейса)
4. [Тестовые промты](#тестовые-промты)

---

## Системные промты

Системные промты определяют поведение AI модели и инструкции по обработке пользовательских запросов. В FlowTest используются разные системные промты для разных моделей AI.

### OpenAI System Prompt

**Расположение:** `packages/flowtest-electron/src/ai/models/openai.js:5-7`

**Назначение:**
Базовый системный промт для модели OpenAI GPT-4. Инструктирует модель использовать function calling API OpenAI для обработки запросов пользователя. Промт ориентирован на выбор наилучшего ответа при неоднозначных запросах.

**Особенности:**
- Используется с нативным function calling API OpenAI
- Температура: 0 (детерминированные ответы)
- Максимум итераций: 10 (защита от бесконечных циклов)
- tool_choice: 'auto' (модель сама решает использовать ли функции)

**Промт:**
```javascript
const SYSTEM_MESSAGE = `You are a helpful assistant. \
        Respond to the following prompt by using function_call and then summarize actions. \
        If a user request is ambiguous, choose the best response possible.`;
```

