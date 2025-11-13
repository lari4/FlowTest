# FlowTest Agent Pipelines Documentation

Этот документ описывает все возможные пайплайны работы AI агента в FlowTest - от пользовательского ввода до генерации тестового flow.

## Оглавление

1. [Общая архитектура](#общая-архитектура)
2. [Главный пайплайн генерации](#главный-пайплайн-генерации)
3. [OpenAI-специфичный пайплайн](#openai-специфичный-пайплайн)
4. [Gemini-специфичный пайплайн](#gemini-специфичный-пайплайн)
5. [Bedrock Claude-специфичный пайплайн](#bedrock-claude-специфичный-пайплайн)

---

## Общая архитектура

FlowTest использует AI для автоматической генерации тестовых flow на основе OpenAPI спецификаций и пользовательских инструкций на естественном языке. Система поддерживает три AI модели:
- **OpenAI GPT-4** - использует нативный function calling API
- **Google Gemini 1.5 Pro** - использует кастомный XML-формат
- **Amazon Bedrock Claude 3 Sonnet** - использует кастомный XML-формат

### Ключевые компоненты:

```
┌─────────────────────┐
│   User Interface    │ ← Пользователь вводит инструкцию
│ GenerateFlowTest    │
│      Modal          │
└──────────┬──────────┘
           │ User Instruction + Model Selection + API Key
           ↓
┌─────────────────────┐
│   IPC Handler       │ ← Связь между frontend и backend
│ renderer:generate-  │
│    nodes-ai         │
└──────────┬──────────┘
           │ Collection + Instruction + Model
           ↓
┌─────────────────────┐
│   FlowtestAI        │ ← Оркестратор AI генерации
│   Orchestrator      │
└──────────┬──────────┘
           │
           ├──────────────────┬──────────────────┬───────────────────┐
           ↓                  ↓                  ↓                   ↓
    ┌──────────┐      ┌──────────┐      ┌──────────┐      ┌──────────────┐
    │ OpenAPI  │      │  OpenAI  │      │  Gemini  │      │   Bedrock    │
    │ Parser   │      │  Model   │      │  Model   │      │Claude Model  │
    └──────────┘      └──────────┘      └──────────┘      └──────────────┘
           │                  │                  │                   │
           ↓                  ↓                  ↓                   ↓
    ┌──────────────────────────────────────────────────────────────┐
    │              Generated Flow Nodes (AI Response)              │
    └──────────────────────────────────────────────────────────────┘
           │
           ↓
    ┌──────────────────────────────────────────────────────────────┐
    │          Translation to OpenAPI Nodes (Frontend)             │
    └──────────────────────────────────────────────────────────────┘
           │
           ↓
    ┌──────────────────────────────────────────────────────────────┐
    │              Visual Flow in React Flow Canvas                │
    └──────────────────────────────────────────────────────────────┘
```


---

## Главный пайплайн генерации

Этот пайплайн описывает общий процесс генерации flow, который является одинаковым для всех AI моделей на высоком уровне.

### Схема главного пайплайна

```
                          ┌──────────────────────────────────────┐
                          │ User opens "Generate Flow" modal    │
                          │ (GenerateFlowTestModal.js)           │
                          └────────────────┬─────────────────────┘
                                          │
                                          ↓
                          ┌──────────────────────────────────────┐
                          │ User inputs:                         │
                          │ 1. Flow description (textarea)       │
                          │ 2. Model selection (OpenAI/etc)      │
                          │ 3. API credentials                   │
                          └────────────────┬─────────────────────┘
                                          │
                                          ↓
                          ┌──────────────────────────────────────┐
                          │ User clicks "Generate" button        │
                          │ Frontend validation:                 │
                          │ - Description not empty?             │
                          │ - API key provided?                  │
                          └────────────────┬─────────────────────┘
                                          │
                                          ↓
                  ┌───────────────────────────────────────────────┐
                  │ Frontend sends IPC message:                   │
                  │ 'renderer:generate-nodes-ai'                  │
                  │                                               │
                  │ Payload:                                      │
                  │ {                                             │
                  │   collection: OpenAPI_Spec,                   │
                  │   instruction: "Add a pet...",                │
                  │   model: {                                    │
                  │     name: "OPENAI",                           │
                  │     apiKey: "sk-..."                          │
                  │   }                                           │
                  │ }                                             │
                  └────────────────┬──────────────────────────────┘
                                  │
                                  ↓ IPC (Electron main process)
                  ┌───────────────────────────────────────────────┐
                  │ IPC Handler in collection.js                  │
                  │ packages/flowtest-electron/src/ipc/           │
                  │ collection.js:365                             │
                  │                                               │
                  │ Timeout: 60 seconds                           │
                  └────────────────┬──────────────────────────────┘
                                  │
                                  ↓
          ┌───────────────────────────────────────────────────────────┐
          │ FlowtestAI.generate() - Main orchestrator                 │
          │ packages/flowtest-electron/src/ai/flowtestai.js:6         │
          │                                                           │
          │ Step 1: Parse OpenAPI spec                               │
          │ └→ get_available_functions(collection)                   │
          │    Converts OpenAPI paths/methods to function objects    │
          └────────────────┬──────────────────────────────────────────┘
                          │
                          ↓
          ┌───────────────────────────────────────────────────────────┐
          │ Function Extraction from OpenAPI                          │
          │                                                           │
          │ For each path in collection['paths']:                    │
          │   For each HTTP method (GET, POST, etc):                 │
          │     Extract:                                             │
          │     - operationId → function name                        │
          │     - description/summary → function description         │
          │     - requestBody schema → parameters.requestBody        │
          │     - parameters array → parameters.parameters           │
          │                                                           │
          │ Example output:                                          │
          │ [                                                        │
          │   {                                                      │
          │     type: "function",                                    │
          │     function: {                                          │
          │       name: "addPet",                                    │
          │       description: "Add a new pet to the store",         │
          │       parameters: { type: "object", properties: {...} }  │
          │     }                                                    │
          │   },                                                     │
          │   ... (all other endpoints)                              │
          │ ]                                                        │
          └────────────────┬──────────────────────────────────────────┘
                          │ available_functions[]
                          ↓
          ┌───────────────────────────────────────────────────────────┐
          │ Step 2: Filter relevant functions                         │
          │ (Reduces token usage by sending only relevant functions)  │
          │                                                           │
          │ Model-specific: filter_functions()                       │
          │                                                           │
          │ Uses embeddings + cosine similarity:                     │
          │ 1. Generate embedding for user instruction               │
          │ 2. Generate embeddings for each function description     │
          │ 3. Calculate similarity scores                           │
          │ 4. Select top K most relevant functions                  │
          │                                                           │
          │ Embedding models:                                        │
          │ - OpenAI: text-embedding-3-small                         │
          │ - Gemini: text-embedding-004                             │
          │ - Bedrock: amazon.titan-embed-text-v2:0                  │
          └────────────────┬──────────────────────────────────────────┘
                          │ filtered_functions[] (smaller set)
                          ↓
          ┌───────────────────────────────────────────────────────────┐
          │ Step 3: Process user instruction with AI                 │
          │                                                           │
          │ Model-specific: process_user_instruction()               │
          │                                                           │
          │ Input:                                                   │
          │ - filtered_functions[] (available functions)             │
          │ - user_instruction (natural language)                    │
          │                                                           │
          │ Process:                                                 │
          │ 1. Build system prompt with function list               │
          │ 2. Send user instruction to AI                          │
          │ 3. AI returns function calls in sequence                │
          │ 4. Parse AI response                                    │
          │                                                           │
          │ Output format differs by model:                          │
          │ - OpenAI: native function_call format                   │
          │ - Gemini/Claude: XML <multiplefunctions>                │
          └────────────────┬──────────────────────────────────────────┘
                          │ function_sequence[] (ordered list)
                          ↓
          ┌───────────────────────────────────────────────────────────┐
          │ Step 4: Convert to FlowTest nodes                         │
          │                                                           │
          │ For each function in sequence:                           │
          │   Find corresponding operation in OpenAPI spec           │
          │   Create node object:                                    │
          │   {                                                      │
          │     name: operationId,                                   │
          │     method: HTTP_method,                                 │
          │     path: endpoint_path,                                 │
          │     ... (other metadata)                                 │
          │   }                                                      │
          │                                                           │
          │ Output: array of node objects                            │
          └────────────────┬──────────────────────────────────────────┘
                          │ nodes[]
                          ↓
          ┌───────────────────────────────────────────────────────────┐
          │ Return to IPC handler                                     │
          │                                                           │
          │ IPC sends result back to renderer process                │
          └────────────────┬──────────────────────────────────────────┘
                          │
                          ↓ IPC response
          ┌───────────────────────────────────────────────────────────┐
          │ Frontend: flowtestai.js (browser)                         │
          │ src/components/molecules/flow/flowtestai.js               │
          │                                                           │
          │ Step 5: Translate nodes to React Flow format             │
          │ - Convert backend nodes to frontend node objects         │
          │ - Generate unique IDs                                    │
          │ - Set positions for visual layout                       │
          │ - Create edges between nodes                            │
          └────────────────┬──────────────────────────────────────────┘
                          │
                          ↓
          ┌───────────────────────────────────────────────────────────┐
          │ Step 6: Display in React Flow canvas                     │
          │                                                           │
          │ User sees:                                               │
          │ - Visual flow diagram                                    │
          │ - Connected nodes in sequence                           │
          │ - Can edit, save, run the generated flow                │
          └───────────────────────────────────────────────────────────┘
```

### Ключевые этапы обработки данных:

1. **User Instruction (текст)** → `"Add a pet, then get it, then find by status"`

2. **OpenAPI Spec (JSON)** → 
   ```json
   {
     "paths": {
       "/pet": {
         "post": {
           "operationId": "addPet",
           "description": "Add a new pet to the store"
         }
       }
     }
   }
   ```

3. **Function Objects (массив)** → 
   ```javascript
   [
     {
       type: "function",
       function: {
         name: "addPet",
         description: "Add a new pet to the store",
         parameters: { ... }
       }
     }
   ]
   ```

4. **Filtered Functions (подмножество)** → 
   Только релевантные функции на основе similarity search

5. **AI Response (функции в порядке)** → 
   ```javascript
   ["addPet", "getPetById", "findPetsByStatus"]
   ```

6. **FlowTest Nodes (метаданные)** → 
   ```javascript
   [
     {
       name: "addPet",
       method: "POST",
       path: "/pet",
       ...
     }
   ]
   ```

7. **React Flow Nodes (визуализация)** → 
   Визуальные элементы на canvas с позициями и связями


---

## OpenAI-специфичный пайплайн

Этот пайплайн использует нативный OpenAI function calling API с моделью GPT-4.

### Схема OpenAI пайплайна

```
┌─────────────────────────────────────────────────────────────────────┐
│ Input: filtered_functions[], user_instruction, apiKey               │
│ File: packages/flowtest-electron/src/ai/models/openai.js            │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 1: Initialize messages array                                   │
│                                                                      │
│ messages = [                                                        │
│   {                                                                 │
│     role: "system",                                                 │
│     content: "You are a helpful assistant. \                        │
│               Respond to the following prompt by using function_call│
│               and then summarize actions. \                         │
│               If a user request is ambiguous, choose the best       │
│               response possible."                                   │
│   },                                                                │
│   {                                                                 │
│     role: "user",                                                   │
│     content: "Add a new pet to the store. Then get the created pet."│
│   }                                                                 │
│ ]                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 2: Call OpenAI Chat Completions API                            │
│                                                                      │
│ Model: gpt-4                                                        │
│ Temperature: 0 (deterministic)                                      │
│ Tools: filtered_functions (в OpenAI function format)                │
│ Tool_choice: "auto" (model decides when to call functions)          │
│                                                                      │
│ API Call:                                                           │
│ openai.chat.completions.create({                                    │
│   model: 'gpt-4',                                                   │
│   tools: functions,                                                 │
│   tool_choice: 'auto',                                              │
│   temperature: 0,                                                   │
│   messages: messages                                                │
│ })                                                                  │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 3: Receive response from OpenAI                                │
│                                                                      │
│ Response format:                                                    │
│ {                                                                   │
│   choices: [{                                                       │
│     message: {                                                      │
│       role: "assistant",                                            │
│       content: null,                                                │
│       tool_calls: [                                                 │
│         {                                                           │
│           id: "call_xyz123",                                        │
│           type: "function",                                         │
│           function: {                                               │
│             name: "addPet",                                         │
│             arguments: "{\"name\":\"Fluffy\",...}"                  │
│           }                                                         │
│         }                                                           │
│       ]                                                             │
│     }                                                               │
│   }]                                                                │
│ }                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 4: Check if response contains tool_calls                       │
└────────────────┬────────────────────────────────────────────────────┘
                 │
         ┌───────┴────────┐
         │                │
         ↓ YES            ↓ NO
┌─────────────────┐  ┌──────────────────────┐
│ Has tool_calls  │  │ No more tool_calls   │
└────────┬────────┘  │ (message.content)    │
         │           │                      │
         │           │ → END (return result)│
         │           └──────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 5: Process each tool_call                                      │
│                                                                      │
│ For each tool_call in message.tool_calls:                           │
│   1. Extract function name and arguments                            │
│   2. Log function call details                                      │
│   3. Add function to result array                                   │
│   4. Increment num_calls counter                                    │
│   5. Simulate function execution                                    │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 6: Update conversation history                                 │
│                                                                      │
│ 1. Add assistant's message with tool_calls to messages array        │
│ messages.push(message)                                              │
│                                                                      │
│ 2. Add simulated function result for each tool_call                 │
│ messages.push({                                                     │
│   role: "tool",                                                     │
│   content: "success",  // Simulated success response                │
│   tool_call_id: tool_call.id                                        │
│ })                                                                  │
│                                                                      │
│ Updated messages:                                                   │
│ [                                                                   │
│   {role: "system", content: "..."},                                 │
│   {role: "user", content: "Add a pet..."},                          │
│   {role: "assistant", tool_calls: [...]},  ← new                    │
│   {role: "tool", content: "success", ...}, ← new                    │
│ ]                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 7: Check loop conditions                                       │
│                                                                      │
│ num_calls < MAX_CALLS (10)?                                         │
└────────────────┬────────────────────────────────────────────────────┘
                 │
         ┌───────┴────────┐
         │                │
         ↓ YES            ↓ NO
         │                │
         │                └→ [STOP: Max calls reached]
         │
         └─→ [Loop back to Step 2 with updated messages array]
             AI will see:
             - Original system message
             - Original user instruction
             - Previous function calls and results
             
             AI decides:
             - Call next function? → More tool_calls
             - Done? → Final message
```

### Итерационная обработка с контекстом

OpenAI пайплайн использует итерационный подход с сохранением контекста:

**Iteration 1:**
```javascript
Input messages: [
  {role: "system", content: "You are a helpful assistant..."},
  {role: "user", content: "Add a pet, then get it"}
]

AI Response: 
{
  tool_calls: [{function: {name: "addPet", arguments: "..."}}]
}

Updated messages: [
  {role: "system", content: "..."},
  {role: "user", content: "Add a pet, then get it"},
  {role: "assistant", tool_calls: [{name: "addPet", ...}]},
  {role: "tool", content: "success", tool_call_id: "..."}
]
```

**Iteration 2:**
```javascript
Input messages: [... all previous messages ...]

AI Response:
{
  tool_calls: [{function: {name: "getPetById", arguments: "..."}}]
}

Updated messages: [
  ... previous messages ...,
  {role: "assistant", tool_calls: [{name: "getPetById", ...}]},
  {role: "tool", content: "success", tool_call_id: "..."}
]
```

**Iteration 3:**
```javascript
Input messages: [... all previous messages ...]

AI Response:
{
  message: {
    content: "I've added a pet and retrieved it successfully."
  }
}

→ No tool_calls → Loop ends
```

### Особенности OpenAI пайплайна:

1. **Нативный Function Calling:**
   - Использует встроенный API OpenAI для вызова функций
   - Не требует парсинга XML или других форматов
   - Модель сама форматирует ответ правильно

2. **Итерационный процесс:**
   - Каждый вызов функции происходит в отдельной итерации
   - Контекст сохраняется между итерациями
   - AI видит результаты предыдущих вызовов (симулированные как "success")

3. **Защита от бесконечных циклов:**
   - MAX_CALLS = 10 (максимум итераций)
   - Предотвращает зацикливание AI

4. **Симуляция выполнения:**
   - Функции не выполняются реально
   - Возвращается заглушка "success"
   - AI использует это для планирования следующих шагов

5. **Детерминизм:**
   - Temperature = 0
   - Обеспечивает предсказуемые и консистентные результаты

### Поток данных:

```
User Instruction
     ↓
[System Prompt + User Message]
     ↓
OpenAI API → tool_calls: ["addPet"]
     ↓
Update messages + "success" response
     ↓
OpenAI API → tool_calls: ["getPetById"]
     ↓
Update messages + "success" response
     ↓
OpenAI API → message: "Done"
     ↓
Return result: [
  {name: "addPet", arguments: "..."},
  {name: "getPetById", arguments: "..."}
]
```

### Embedding-based Function Filtering:

```
All Functions (100+)
     ↓
OpenAIEmbeddings.embed(function.description)
     ↓
MemoryVectorStore
     ↓
similaritySearch(user_instruction, k=10)
     ↓
Top 10 Relevant Functions
     ↓
Send to OpenAI API
```

**Пример:**
```javascript
User Instruction: "Add a pet and find it"

Embeddings similarity scores:
- addPet: 0.92 ✓ (selected)
- getPetById: 0.88 ✓ (selected)  
- findPetsByStatus: 0.85 ✓ (selected)
- updateUser: 0.23 ✗ (not relevant)
- deleteOrder: 0.15 ✗ (not relevant)
```


---

## Gemini-специфичный пайплайн

Этот пайплайн использует Google Gemini 1.5 Pro с кастомным XML-форматом для function calling.

### Схема Gemini пайплайна

```
┌─────────────────────────────────────────────────────────────────────┐
│ Input: filtered_functions[], user_instruction, apiKey               │
│ File: packages/flowtest-electron/src/ai/models/gemini.js            │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 1: Build System Prompt with Function List                      │
│                                                                      │
│ fnStr = functions.map(f => JSON.stringify(f)).join('\n')            │
│                                                                      │
│ systemPrompt = `                                                    │
│   You are a helpful assistant with access to the following          │
│   functions:                                                        │
│                                                                      │
│   {"type":"function","function":{"name":"addPet",...}}              │
│   {"type":"function","function":{"name":"getPetById",...}}          │
│   ...                                                               │
│                                                                      │
│   To use these functions respond with, only output function names,  │
│   ignore arguments needed by those functions:                       │
│                                                                      │
│   <multiplefunctions>                                               │
│       <functioncall> {"name": "function_name"} </functioncall>      │
│       <functioncall> {"name": "function_name"} </functioncall>      │
│       ...                                                           │
│   </multiplefunctions>                                              │
│                                                                      │
│   Edge cases you must handle:                                       │
│   - If there are multiple functions that can fullfill user request, │
│     list them all.                                                  │
│   - If there are no functions that match the user request, you will │
│     respond politely that you cannot help.                          │
│   - If the user has not provided all information to execute the     │
│     function call, choose the best possible set of values.          │
│   - If asked something that cannot be determined with the user's    │
│     request details, respond that it is not possible to fulfill     │
│     the request and explain why.                                    │
│ `                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 2: Initialize Gemini Model                                     │
│                                                                      │
│ Model: gemini-1.5-pro-latest                                        │
│ System Instruction: systemPrompt (built in Step 1)                  │
│                                                                      │
│ const model = genAI.getGenerativeModel({                            │
│   model: 'gemini-1.5-pro-latest',                                   │
│   systemInstruction: {                                              │
│     role: 'system',                                                 │
│     parts: [{ text: systemPrompt }]                                 │
│   }                                                                 │
│ })                                                                  │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 3: Send User Instruction to Gemini                             │
│                                                                      │
│ Request:                                                            │
│ {                                                                   │
│   contents: [                                                       │
│     {                                                               │
│       role: 'user',                                                 │
│       parts: [                                                      │
│         {                                                           │
│           text: "Add a new pet to the store. Then get the created   │
│                  pet. Then get pet with status as available."       │
│         }                                                           │
│       ]                                                             │
│     }                                                               │
│   ]                                                                 │
│ }                                                                   │
│                                                                      │
│ API Call: model.generateContent(request)                            │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 4: Receive Response from Gemini                                │
│                                                                      │
│ Response format:                                                    │
│ {                                                                   │
│   response: {                                                       │
│     candidates: [{                                                  │
│       content: {                                                    │
│         parts: [{                                                   │
│           text: `                                                   │
│             <multiplefunctions>                                     │
│               <functioncall>                                        │
│                 {"name": "addPet"}                                  │
│               </functioncall>                                       │
│               <functioncall>                                        │
│                 {"name": "getPetById"}                              │
│               </functioncall>                                       │
│               <functioncall>                                        │
│                 {"name": "findPetsByStatus"}                        │
│               </functioncall>                                       │
│             </multiplefunctions>                                    │
│           `                                                         │
│         }]                                                          │
│       }                                                             │
│     }]                                                              │
│   }                                                                 │
│ }                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 5: Extract content from response                               │
│                                                                      │
│ const content =                                                     │
│   completion.response.candidates[0].content.parts[0].text.trim()    │
│                                                                      │
│ content = `                                                         │
│   <multiplefunctions>                                               │
│     <functioncall>{"name": "addPet"}</functioncall>                 │
│     <functioncall>{"name": "getPetById"}</functioncall>             │
│     <functioncall>{"name": "findPetsByStatus"}</functioncall>       │
│   </multiplefunctions>                                              │
│ `                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 6: Parse XML to extract function calls                         │
│         (extractFunctionCalls method)                                │
│                                                                      │
│ Parsing logic:                                                      │
│                                                                      │
│ 1. Check for <multiplefunctions> tags                               │
│    Pattern: /<multiplefunctions>(.*?)<\/multiplefunctions>/s        │
│                                                                      │
│    If found:                                                        │
│      Extract all <functioncall> tags inside                         │
│      Pattern: /<functioncall>(.*?)<\/functioncall>/gs               │
│                                                                      │
│ 2. If no <multiplefunctions>, check for single <functioncall>       │
│    Pattern: /<functioncall>(.*?)<\/functioncall>/s                  │
│                                                                      │
│ 3. For each match:                                                  │
│    - Extract JSON string inside tags                                │
│    - Remove escape characters (\)                                   │
│    - Parse JSON: JSON.parse(fnText)                                 │
│    - Add to functions array                                         │
│                                                                      │
│ 4. Handle errors:                                                   │
│    - Invalid JSON → skip (ignore)                                   │
│    - No matches → return null                                       │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 7: Return extracted functions                                  │
│                                                                      │
│ Result:                                                             │
│ [                                                                   │
│   {name: "addPet"},                                                 │
│   {name: "getPetById"},                                             │
│   {name: "findPetsByStatus"}                                        │
│ ]                                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

### Ключевые отличия от OpenAI:

1. **Одиночный вызов вместо итераций:**
   ```
   OpenAI: User → AI → Call 1 → AI → Call 2 → AI → Call 3 → Done
   Gemini: User → AI → [Call 1, Call 2, Call 3] → Done
   ```
   
   Gemini возвращает все функции сразу в одном ответе.

2. **XML-формат вместо нативного function calling:**
   ```xml
   <!-- Gemini Output -->
   <multiplefunctions>
     <functioncall>{"name": "addPet"}</functioncall>
     <functioncall>{"name": "getPetById"}</functioncall>
   </multiplefunctions>
   
   <!-- vs OpenAI native format -->
   {
     tool_calls: [
       {id: "...", function: {name: "addPet", arguments: "..."}},
       {id: "...", function: {name: "getPetById", arguments: "..."}}
     ]
   }
   ```

3. **Нет аргументов функций:**
   - Gemini возвращает только имена функций: `{name: "addPet"}`
   - OpenAI возвращает имена + аргументы: `{name: "addPet", arguments: "{...}"}`
   
   Это упрощает обработку, но теряется информация о параметрах.

4. **Явные инструкции в промте:**
   Gemini требует детальных инструкций о формате ответа в системном промте,
   включая примеры XML-структуры.

5. **Обработка edge cases:**
   Системный промт содержит явные инструкции для различных ситуаций:
   - Множественные подходящие функции
   - Нет подходящих функций
   - Неполная информация
   - Невозможность выполнения

### Парсинг XML ответа:

```javascript
// Пример входящего текста
const content = `
Some text before...

<multiplefunctions>
  <functioncall>{"name": "addPet"}</functioncall>
  <functioncall>{"name": "getPetById"}</functioncall>
</multiplefunctions>

Some text after...
`;

// Шаг 1: Найти <multiplefunctions>
const mfnPattern = /<multiplefunctions>(.*?)<\/multiplefunctions>/s;
const mfnMatch = content.match(mfnPattern);
// mfnMatch[1] = '\n  <functioncall>{"name": "addPet"}</functioncall>\n  ...'

// Шаг 2: Найти все <functioncall> внутри
const fnMatches = [...multiplefn.matchAll(/<functioncall>(.*?)<\/functioncall>/gs)];
// fnMatches = [
//   ['<functioncall>{"name": "addPet"}</functioncall>', '{"name": "addPet"}'],
//   ['<functioncall>{"name": "getPetById"}</functioncall>', '{"name": "getPetById"}']
// ]

// Шаг 3: Парсинг каждого JSON
for (let fnMatch of fnMatches) {
  const fnText = fnMatch[1].replace(/\\/g, ''); // Удалить escape символы
  const functionObj = JSON.parse(fnText);       // {"name": "addPet"}
  functions.push(functionObj);
}

// Результат
functions = [
  {name: "addPet"},
  {name: "getPetById"}
]
```

### Embedding-based Function Filtering (Gemini):

```
All Functions (100+)
     ↓
GoogleGenerativeAIEmbeddings
  - Model: text-embedding-004
  - Dimensions: 768
  - TaskType: RETRIEVAL_DOCUMENT
     ↓
MemoryVectorStore
     ↓
similaritySearch(user_instruction, k=10)
     ↓
Top 10 Relevant Functions
     ↓
Send to Gemini API
```

### Преимущества Gemini подхода:

1. **Простота:** Один вызов API вместо множественных итераций
2. **Скорость:** Быстрее получение всех функций сразу
3. **Предсказуемость:** Нет риска бесконечных циклов

### Недостатки:

1. **Нет контекста между вызовами:** AI не видит результаты предыдущих функций
2. **Требуется парсинг:** Необходимо парсить XML вместо готового JSON
3. **Нет аргументов:** Теряется информация о параметрах функций
4. **Зависимость от формата:** AI должен строго следовать XML-формату


---

## Bedrock Claude-специфичный пайплайн

Этот пайплайн использует Amazon Bedrock Claude 3 Sonnet с кастомным XML-форматом для function calling (идентичен Gemini).

### Схема Bedrock Claude пайплайна

```
┌─────────────────────────────────────────────────────────────────────┐
│ Input: filtered_functions[], user_instruction, credentials          │
│ File: packages/flowtest-electron/src/ai/models/bedrock_claude.js    │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 1: Initialize Bedrock Claude Model (в конструкторе)            │
│                                                                      │
│ Model: anthropic.claude-3-sonnet-20240229-v1:0                      │
│ Region: us-west-2                                                   │
│ Framework: LangChain BedrockChat                                    │
│                                                                      │
│ this.model = new BedrockChat({                                      │
│   model: 'anthropic.claude-3-sonnet-20240229-v1:0',                 │
│   region: 'us-west-2',                                              │
│   credentials: {                                                    │
│     accessKeyId: '...',                                             │
│     secretAccessKey: '...'                                          │
│   },                                                                │
│   modelKwargs: {                                                    │
│     anthropic_version: 'bedrock-2023-05-31'                         │
│   }                                                                 │
│ })                                                                  │
│                                                                      │
│ Embedding Model: amazon.titan-embed-text-v2:0                       │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 2: Build System Prompt (ИДЕНТИЧЕН Gemini)                      │
│                                                                      │
│ fnStr = functions.map(f => JSON.stringify(f)).join('\n')            │
│                                                                      │
│ systemPrompt = `                                                    │
│   You are a helpful assistant with access to the following          │
│   functions:                                                        │
│                                                                      │
│   {"type":"function","function":{"name":"addPet",...}}              │
│   {"type":"function","function":{"name":"getPetById",...}}          │
│   ...                                                               │
│                                                                      │
│   To use these functions respond with, only output function names,  │
│   ignore arguments needed by those functions:                       │
│                                                                      │
│   <multiplefunctions>                                               │
│       <functioncall> {"name": "function_name"} </functioncall>      │
│       ...                                                           │
│   </multiplefunctions>                                              │
│                                                                      │
│   Edge cases you must handle: ...                                  │
│ `                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 3: Prepare LangChain messages                                  │
│                                                                      │
│ messages = [                                                        │
│   new SystemMessage({                                               │
│     content: systemPrompt                                           │
│   }),                                                               │
│   new HumanMessage({                                                │
│     content: "Add a new pet to the store. Then get the created pet."│
│   })                                                                │
│ ]                                                                   │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 4: Send to AWS Bedrock via LangChain                           │
│                                                                      │
│ API Call через LangChain:                                           │
│ const completion = await this.model.invoke(messages)                │
│                                                                      │
│ LangChain → AWS SDK → Bedrock API → Claude 3 Sonnet                │
│                                                                      │
│ Endpoint: https://bedrock-runtime.us-west-2.amazonaws.com           │
│ Service: bedrock-runtime                                            │
│ Action: InvokeModel                                                 │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 5: Receive Response from Bedrock                               │
│                                                                      │
│ LangChain BaseMessage Response:                                     │
│ {                                                                   │
│   content: `                                                        │
│     <multiplefunctions>                                             │
│       <functioncall>{"name": "addPet"}</functioncall>               │
│       <functioncall>{"name": "getPetById"}</functioncall>           │
│       <functioncall>{"name": "findPetsByStatus"}</functioncall>     │
│     </multiplefunctions>                                            │
│   `                                                                 │
│ }                                                                   │
│                                                                      │
│ Extract content: completion.content.trim()                          │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 6: Parse XML (ИДЕНТИЧЕН Gemini)                                │
│         extractFunctionCalls method                                  │
│                                                                      │
│ 1. Check for <multiplefunctions>                                    │
│    Pattern: /<multiplefunctions>(.*?)<\/multiplefunctions>/s        │
│                                                                      │
│ 2. Extract all <functioncall> tags                                  │
│    Pattern: /<functioncall>(.*?)<\/functioncall>/gs                 │
│                                                                      │
│ 3. Parse each JSON inside tags                                      │
│    - Remove escape characters                                       │
│    - JSON.parse()                                                   │
│                                                                      │
│ 4. Return array of function objects                                 │
└────────────────┬────────────────────────────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Step 7: Return extracted functions                                  │
│                                                                      │
│ Result:                                                             │
│ [                                                                   │
│   {name: "addPet"},                                                 │
│   {name: "getPetById"},                                             │
│   {name: "findPetsByStatus"}                                        │
│ ]                                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

### Сравнение с Gemini:

| Аспект | Gemini | Bedrock Claude |
|--------|---------|----------------|
| **Модель** | gemini-1.5-pro-latest | anthropic.claude-3-sonnet-20240229-v1:0 |
| **Провайдер** | Google AI | AWS Bedrock |
| **Фреймворк** | @google/generative-ai | LangChain + AWS SDK |
| **System Prompt** | ✓ Идентичный | ✓ Идентичный |
| **XML Format** | ✓ Идентичный | ✓ Идентичный |
| **Парсинг** | ✓ Идентичный | ✓ Идентичный |
| **Embeddings** | text-embedding-004 (768D) | amazon.titan-embed-text-v2:0 |
| **Region** | N/A | us-west-2 |
| **Аутентификация** | API Key | AWS Credentials (accessKeyId + secretAccessKey) |

### Ключевые особенности Bedrock Claude:

1. **AWS Infrastructure:**
   - Модель размещена на AWS Bedrock
   - Требует AWS credentials (IAM)
   - Использует AWS SDK для взаимодействия

2. **LangChain Integration:**
   ```javascript
   // Вместо прямого API call:
   const messages = [
     new SystemMessage({content: systemPrompt}),
     new HumanMessage({content: instruction})
   ]
   const completion = await this.model.invoke(messages)
   ```
   
   LangChain абстрагирует детали AWS Bedrock API.

3. **Регион-специфичность:**
   - Модель доступна только в определенных AWS регионах
   - По умолчанию: us-west-2
   - Можно настроить через параметр `region`

4. **Embedding Model - AWS Titan:**
   ```javascript
   BedrockEmbeddings({
     region: 'us-west-2',
     credentials: creds,
     model: 'amazon.titan-embed-text-v2:0'
   })
   ```
   
   Использует AWS Titan вместо Google Embeddings.

5. **Anthropic Version:**
   ```javascript
   modelKwargs: {
     anthropic_version: 'bedrock-2023-05-31'
   }
   ```
   
   Специфичная версия Anthropic API для Bedrock.

### Поток данных через AWS:

```
User Instruction
     ↓
[Build System Prompt + Messages]
     ↓
LangChain BedrockChat
     ↓
AWS SDK
     ↓
AWS Bedrock API (us-west-2)
     ↓
Claude 3 Sonnet Model
     ↓
XML Response: <multiplefunctions>...</multiplefunctions>
     ↓
Parse XML
     ↓
Extract Functions
     ↓
Return [
  {name: "addPet"},
  {name: "getPetById"}
]
```

### AWS Credentials Flow:

```javascript
// User provides credentials in UI
{
  model: {
    name: "BEDROCK_CLAUDE",
    apiKey: {
      accessKeyId: "AKIA...",
      secretAccessKey: "..."
    }
  }
}

     ↓

// BedrockClaudeGenerate constructor
new BedrockChat({
  credentials: {
    accessKeyId: "AKIA...",
    secretAccessKey: "..."
  }
})

     ↓

// AWS SDK uses credentials for signing requests
// Signs requests to Bedrock API with AWS Signature V4

     ↓

// IAM permissions required:
// - bedrock:InvokeModel (for Claude)
// - bedrock:InvokeModelWithResponseStream (if streaming)
```

### Преимущества Bedrock Claude:

1. **Enterprise-ready:**
   - AWS infrastructure
   - SLA guarantees
   - Compliance certifications

2. **Data Privacy:**
   - Data не используется для обучения моделей
   - AWS data residency controls

3. **Integration:**
   - Легко интегрируется с другими AWS сервисами
   - VPC endpoints для приватного доступа

4. **Claude Model:**
   - Высокое качество понимания контекста
   - Хорошо следует инструкциям
   - Безопасные ответы

### Недостатки:

1. **Complexity:**
   - Требует AWS account
   - Настройка IAM credentials
   - Понимание AWS pricing

2. **Regional Limitations:**
   - Не все модели доступны во всех регионах
   - Может быть latency из-за географического расположения

3. **Cost:**
   - AWS pricing может быть выше чем у конкурентов
   - Нужно мониторить использование

### Идентичность с Gemini:

Код парсинга (`extractFunctionCalls`) **полностью идентичен** Gemini:

```javascript
// packages/flowtest-electron/src/ai/models/gemini.js:96-134
// packages/flowtest-electron/src/ai/models/bedrock_claude.js:91-129

// ← ОДИНАКОВЫЙ КОД ←

extractFunctionCalls(completion) {
  let content = typeof completion === 'string' ? completion : completion.content;
  const mfnPattern = /<multiplefunctions>(.*?)<\/multiplefunctions>/s;
  const mfnMatch = content.match(mfnPattern);
  // ... остальной код идентичен
}
```

Это означает, что оба пайплайна:
- Ожидают одинаковый XML-формат ответа
- Используют одинаковую логику парсинга
- Возвращают одинаковую структуру данных

**Единственное отличие** - это провайдер AI модели (Google vs AWS).

