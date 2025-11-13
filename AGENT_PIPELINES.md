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

