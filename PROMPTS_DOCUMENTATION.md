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

---

### Gemini System Prompt

**Расположение:** `packages/flowtest-electron/src/ai/models/gemini.js:51-69`

**Назначение:**
Детальный системный промт для Google Gemini 1.5 Pro. Инструктирует модель использовать кастомный XML-формат для вызова функций. Включает в себя список доступных функций и подробные инструкции по обработке различных edge cases.

**Особенности:**
- Использует кастомный XML-формат вместо нативного function calling
- Функции передаются в промте как JSON-объекты
- Детальные инструкции для обработки edge cases:
  - Множественные подходящие функции
  - Отсутствие подходящих функций
  - Неполная информация от пользователя
  - Невозможность выполнения запроса
- Модель должна возвращать только имена функций, игнорируя аргументы

**Промт:**
```javascript
const systemPrompt = `
        You are a helpful assistant with access to the following functions:

        ${fnStr}

        To use these functions respond with, only output function names, ignore arguments needed by those functions:

        <multiplefunctions>
            <functioncall> ${fn} </functioncall>
            <functioncall> ${fn} </functioncall>
            ...
        </multiplefunctions>

        Edge cases you must handle:
        - If there are multiple functions that can fullfill user request, list them all.
        - If there are no functions that match the user request, you will respond politely that you cannot help.
        - If the user has not provided all information to execute the function call, choose the best possible set of values. Only, respond with the information requested and nothing else.
        - If asked something that cannot be determined with the user's request details, respond that it is not possible to fulfill the request and explain why.
    `;
```

**Где `${fnStr}` - это:**
```javascript
const fnStr = functions.map((f) => JSON.stringify(f)).join('\n');
```

---

### Bedrock Claude System Prompt

**Расположение:** `packages/flowtest-electron/src/ai/models/bedrock_claude.js:56-74`

**Назначение:**
Системный промт для Amazon Bedrock Claude 3 Sonnet. **Полностью идентичен промту Gemini** - использует тот же XML-формат для вызова функций и те же инструкции по обработке edge cases.

**Особенности:**
- Модель: `anthropic.claude-3-sonnet-20240229-v1:0`
- Регион: `us-west-2`
- Использует AWS Titan Embeddings: `amazon.titan-embed-text-v2:0`
- Идентичная логика обработки функций как у Gemini
- Кастомный XML-формат для ответов

**Промт:**
```javascript
const systemPrompt = `
        You are a helpful assistant with access to the following functions:

        ${fnStr}

        To use these functions respond with, only output function names, ignore arguments needed by those functions:

        <multiplefunctions>
            <functioncall> ${fn} </functioncall>
            <functioncall> ${fn} </functioncall>
            ...
        </multiplefunctions>

        Edge cases you must handle:
        - If there are multiple functions that can fullfill user request, list them all.
        - If there are no functions that match the user request, you will respond politely that you cannot help.
        - If the user has not provided all information to execute the function call, choose the best possible set of values. Only, respond with the information requested and nothing else.
        - If asked something that cannot be determined with the user's request details, respond that it is not possible to fulfill the request and explain why.
    `;
```

**Где `${fnStr}` - это:**
```javascript
const fnStr = functions.map((f) => JSON.stringify(f)).join('\n');
```

