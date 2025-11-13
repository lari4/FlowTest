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

## Промты для генерации схем функций

Эти промты генерируются динамически из OpenAPI спецификации и передаются AI моделям в качестве доступных функций.

### Динамическое описание функций из OpenAPI

**Расположение:** `packages/flowtest-electron/src/ai/flowtestai.js:27-83`

**Назначение:**
Метод `get_available_functions()` преобразует OpenAPI спецификацию коллекции в формат описаний функций, понятный для AI моделей. Каждый endpoint API становится отдельной функцией с именем, описанием и параметрами.

**Процесс генерации:**
1. Проход по всем путям (paths) в OpenAPI спецификации
2. Проход по всем HTTP методам для каждого пути
3. Извлечение информации о функции:
   - **Имя функции:** `operationId` из OpenAPI спецификации
   - **Описание:** `description` или `summary` из спецификации
   - **Параметры:**
     - Request Body (если есть `application/json` схема)
     - URL/Query параметры (из поля `parameters`)
4. Проверка на циклические зависимости в схеме
5. Формирование объекта функции в формате OpenAI function calling

**Формат генерируемого промта (для каждой функции):**
```javascript
{
  type: 'function',
  function: {
    name: function_name,        // из spec['operationId']
    description: desc,           // из spec['description'] или spec['summary']
    parameters: {
      type: 'object',
      properties: {
        requestBody: { ...req_body },  // schema из requestBody (если есть)
        parameters: {                   // URL/Query параметры (если есть)
          type: 'object',
          properties: {
            param_name: param_schema,
            // ... для каждого параметра
          }
        }
      }
    }
  }
}
```

**Пример сгенерированного описания функции:**
```javascript
// Для endpoint: POST /pet (добавление нового питомца)
{
  type: 'function',
  function: {
    name: 'addPet',
    description: 'Add a new pet to the store',
    parameters: {
      type: 'object',
      properties: {
        requestBody: {
          type: 'object',
          properties: {
            id: { type: 'integer', format: 'int64' },
            name: { type: 'string' },
            status: { type: 'string', enum: ['available', 'pending', 'sold'] }
          },
          required: ['name']
        }
      }
    }
  }
}
```

**Особенности:**
- Автоматическое обнаружение циклических зависимостей в схемах
- Если обнаружена циклическая зависимость, функция создается с пустыми параметрами
- Поддержка вложенных схем из OpenAPI (через $ref)
- Извлечение только JSON request bodies (не поддерживаются multipart/form-data и другие форматы)

**Код генерации:**
```javascript
async get_available_functions(collection) {
    let functions = [];
    Object.entries(collection['paths']).map(([path, methods], index) => {
      Object.entries(methods).map(([method, spec], index1) => {
        const function_name = spec['operationId'];
        const desc = spec['description'] || spec['summary'] || '';

        let schema = { type: 'object', properties: {} };

        // Извлечение Request Body
        let req_body = undefined;
        if (spec['requestBody']) {
          if (spec['requestBody']['content']) {
            if (spec['requestBody']['content']['application/json']) {
              if (spec['requestBody']['content']['application/json']['schema']) {
                req_body = spec['requestBody']['content']['application/json']['schema'];
              }
            }
          }
        }

        if (req_body != undefined) {
          schema['properties']['requestBody'] = req_body;
        }

        // Извлечение параметров
        const params = spec['parameters'] ? spec['parameters'] : [];
        const param_properties = {};
        if (params.length > 0) {
          for (const param of params) {
            if (param['schema']) {
              param_properties[param['name']] = param['schema'];
            }
          }
          schema['properties']['parameters'] = {
            type: 'object',
            properties: param_properties,
          };
        }

        // Формирование функции
        const f = {
          type: 'function',
          function: { name: function_name, description: desc, parameters: schema },
        };

        // Проверка на циклические зависимости
        if (this.isCyclic(f)) {
          functions.push({
            type: 'function',
            function: { name: function_name, description: desc, parameters: {} },
          });
        } else {
          functions.push(f);
        }
      });
    });

    return functions;
  }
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


---

## Промты пользовательского интерфейса

Промты, которые отображаются пользователю в интерфейсе для направления и помощи при вводе инструкций.

### Placeholder для описания flow

**Расположение:** `src/components/molecules/modals/GenerateFlowTestModal.js:498`

**Назначение:**
Инструкция-подсказка для пользователя при вводе описания тестового flow в модальном окне генерации AI. Направляет пользователя на детальное пошаговое описание желаемого flow.

**Особенности:**
- Отображается как placeholder в текстовом поле (Textarea)
- 12 строк для ввода
- Валидация: поле не может быть пустым
- Сообщение об ошибке: "Please describe your flow"

**Промт:**
```javascript
placeHolder={'Describe your flow step by step. Be as descriptive as possible.'}
```

**Контекст использования:**
Этот промт помогает пользователям понять, что AI ожидает получить детальное пошаговое описание тестового сценария, а не краткую инструкцию. Например:

Хорошее описание:
```
Add a new pet to the store with name "Fluffy" and status "available".
Then get the created pet by its ID.
Finally, search for all pets with status "available" and verify that Fluffy is in the list.
```

Плохое описание:
```
Test pet operations
```


---

## Тестовые промты

Примеры промтов, используемые в юнит-тестах для проверки работы AI генерации.

### Пример инструкции для Pet Store API

**Расположение:** `packages/flowtest-electron/tests/utils/flowtest-ai.test.js:9-12, 28-31, 49-52`

**Назначение:**
Эталонный пример пользовательской инструкции для тестирования всех трех AI моделей (OpenAI, Bedrock Claude, Gemini). Используется для проверки корректности работы AI генерации и валидации ожидаемого результата.

**Особенности:**
- Используется для всех трех моделей AI
- Тестируется на Pet Store API (Swagger Petstore спецификации)
- Ожидаемый результат: массив из трех функций в правильном порядке
- Таймаут теста: 60 секунд
- Проверка последовательности: важен порядок вызовов

**Промт:**
```javascript
const USER_INSTRUCTION = 'Add a new pet to the store. \
            Then get the created pet. \
            Then get pet with status as available.';
```

**Ожидаемый результат:**
```javascript
// AI должен вернуть следующие функции в этом порядке:
['addPet', 'getPetById', 'findPetsByStatus']
```

**Анализ промта:**
1. **Первый шаг:** "Add a new pet to the store" → функция `addPet`
   - Создание нового ресурса (POST запрос)
   
2. **Второй шаг:** "Then get the created pet" → функция `getPetById`
   - Получение только что созданного ресурса по ID
   - Подразумевается использование ID из предыдущего шага
   
3. **Третий шаг:** "Then get pet with status as available" → функция `findPetsByStatus`
   - Поиск по параметру статуса
   - Фильтрация результатов

**Что этот промт тестирует:**
- Понимание последовательности действий ("Then")
- Правильное сопоставление естественного языка с функциями API
- Контекстная зависимость между шагами (использование ID из предыдущего шага)
- Различие между операциями получения одного ресурса и списка ресурсов
- Понимание параметров фильтрации (status)

