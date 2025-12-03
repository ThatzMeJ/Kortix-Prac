# Complete Agent Workflow: FastAPI Request → Task Completion

This document explains the entire workflow from when a user sends a query to FastAPI until an agent completes a task.

## 🎯 High-Level Overview

```
User Request → FastAPI Endpoint → Agent Run Creation → Background Worker →
Thread Manager → LLM Call → Tool Execution → Response Streaming → Completion
```

---

## 📍 Step-by-Step Flow

### 1. **FastAPI Entry Point** (`backend/api.py`)

**Location**: `backend/api.py`

- FastAPI app initializes with lifespan events
- Routes are registered via `api_router`
- Main agent endpoint: `/api/agent/start` (from `core/api.py` → `agent_runs.py`)

**Key Components**:

- CORS middleware for frontend access
- Authentication middleware (JWT verification)
- Database connection initialization
- Tool cache warm-up

---

### 2. **HTTP Endpoint: `/agent/start`** (`backend/core/agent_runs.py`)

**Function**: `unified_agent_start()` (line 771)

**What Happens**:

1. **Authentication**: Verifies JWT token → extracts `user_id`
2. **Request Validation**: Checks for `prompt` or `thread_id`
3. **Model Resolution**: Determines which LLM model to use
4. **File Handling** (if files uploaded):
   - Creates/retrieves sandbox via `_ensure_sandbox_for_thread()`
   - Uploads files to sandbox
   - Generates file references in message content
5. **Calls Core Function**: `start_agent_run()`

**Key Code**:

```python
@router.post("/agent/start")
async def unified_agent_start(...):
    # Auth, validation, file handling
    result = await start_agent_run(
        account_id=account_id,
        prompt=prompt,
        agent_id=agent_id,
        model_name=model_name,
        thread_id=thread_id,
        project_id=project_id,
        message_content=message_content
    )
    return {"thread_id": result["thread_id"], "agent_run_id": result["agent_run_id"]}
```

---

### 3. **Core Agent Start Function** (`backend/core/agent_runs.py`)

**Function**: `start_agent_run()` (line 588)

**What Happens**:

1. **Load Agent Config**: Gets agent configuration from database
2. **Create/Get Thread**: Creates new thread or uses existing one
3. **Create Project** (if new): Associates thread with project
4. **Add User Message**: Saves user's prompt to `messages` table
5. **Create Agent Run Record**: Creates entry in `agent_runs` table with status "running"
6. **Trigger Background Worker**: Enqueues job to Dramatiq queue

**Key Code**:

```python
async def start_agent_run(...):
    # Load agent, create thread, add message
    agent_run_id = await _create_agent_run_record(...)
    await _trigger_agent_background(agent_run_id, thread_id, ...)
    return {"thread_id": thread_id, "agent_run_id": agent_run_id}
```

---

### 4. **Background Worker Queue** (`backend/run_agent_background.py`)

**Function**: `run_agent_background()` (line 442) - **Dramatiq Actor**

**What Happens**:

1. **Acquire Lock**: Uses Redis to ensure only one worker processes the run
2. **Initialize**: Sets up Redis pub/sub for streaming responses
3. **Load Agent Config**: Retrieves agent configuration
4. **Start Agent Runner**: Calls `run_agent()` generator
5. **Process Responses**: Streams responses from agent and publishes to Redis
6. **Handle Completion**: Updates status, sends notifications

**Key Code**:

```python
@dramatiq.actor
async def run_agent_background(agent_run_id, thread_id, ...):
    lock_acquired = await acquire_run_lock(agent_run_id, instance_id, client)
    agent_config = await load_agent_config(agent_id, account_id)

    agent_gen = run_agent(
        thread_id=thread_id,
        project_id=project_id,
        model_name=effective_model,
        agent_config=agent_config,
        ...
    )

    await process_agent_responses(agent_gen, agent_run_id, ...)
```

---

### 5. **Agent Runner** (`backend/core/run.py`)

**Class**: `AgentRunner` (line 586)

**What Happens**:

1. **Initialize ThreadManager**: Creates conversation manager
2. **Register Tools**: Loads all available tools (sandbox, browser, search, etc.)
3. **Run Agent Loop**: Iteratively:
   - Calls LLM with conversation history
   - Processes LLM response
   - Executes tools if called
   - Adds tool results back to conversation
   - Continues until agent completes or hits limit

**Key Code**:

```python
class AgentRunner:
    async def run(self):
        # Setup ThreadManager and tools
        tool_manager = ToolManager(...)
        tool_manager.register_all_tools(...)

        # Main loop
        while not agent_should_terminate:
            response = await self.thread_manager.run_thread(
                thread_id=thread_id,
                system_prompt=system_message,
                stream=True,
                ...
            )
            # Process response, execute tools, continue...
```

---

### 6. **Thread Manager** (`backend/core/agentpress/thread_manager.py`)

**Class**: `ThreadManager` (line 26)

**What Happens**:

1. **Load Conversation History**: Gets all messages from `messages` table
2. **Prepare Messages**: Formats messages for LLM (system, user, assistant, tool results)
3. **Get Tool Schemas**: Collects OpenAPI schemas from registered tools
4. **Call LLM**: Makes streaming API call via LiteLLM
5. **Stream Response**: Yields chunks to ResponseProcessor

**Key Code**:

```python
async def run_thread(self, thread_id, system_prompt, ...):
    messages = await self.get_llm_messages(thread_id)
    prepared_messages = [system_prompt] + messages

    llm_response = await make_llm_api_call(
        prepared_messages,
        llm_model,
        tools=openapi_tool_schemas,
        stream=True,
        ...
    )

    # Stream response through processor
    async for chunk in processor.process_streaming_response(...):
        yield chunk
```

---

### 7. **Response Processor** (`backend/core/agentpress/response_processor.py`)

**Class**: `ResponseProcessor` (line 105)

**What Happens**:

1. **Detect Tool Calls**: Parses LLM response for tool calls (XML or native format)
2. **Execute Tools**: Calls `_execute_tool()` for each tool call
3. **Stream Results**: Yields tool execution results
4. **Add Messages**: Saves assistant messages and tool results to database

**Key Code**:

```python
async def process_streaming_response(...):
    async for chunk in llm_response:
        # Detect tool calls in stream
        tool_calls = extract_tool_calls(chunk)

        if tool_calls:
            # Execute tools
            for tool_call in tool_calls:
                result = await self._execute_tool(tool_call)
                yield {"type": "tool_result", "result": result}
```

---

### 8. **Tool Execution** (`backend/core/agentpress/response_processor.py`)

**Function**: `_execute_tool()` (line 1555)

**What Happens**:

1. **Lookup Tool**: Finds tool function in `ToolRegistry`
2. **Parse Arguments**: Converts JSON arguments to proper types
3. **Execute Tool**: Calls tool's async method
4. **Handle Errors**: Catches exceptions and returns error result
5. **Return Result**: Returns `ToolResult` with success/failure and output

**Key Code**:

```python
async def _execute_tool(self, tool_call):
    function_name = tool_call["function_name"]
    arguments = tool_call["arguments"]

    # Get tool from registry
    tool_fn = self.tool_registry.get_available_functions()[function_name]

    # Execute
    result = await tool_fn(**arguments)
    return ToolResult(success=True, output=result)
```

---

### 9. **Sandbox Tools** (`backend/core/sandbox/tool_base.py`)

**Base Class**: `SandboxToolsBase` (line 13)

**What Happens** (for sandbox tools like `sb_shell_tool`, `sb_files_tool`):

1. **Ensure Sandbox**: Creates/retrieves Daytona sandbox for project
2. **Execute in Sandbox**: Runs command via Daytona SDK
3. **Return Result**: Returns output from sandbox execution

**Key Code**:

```python
class SandboxToolsBase(Tool):
    async def _ensure_sandbox(self):
        # Get sandbox from project or create new one
        sandbox = await get_or_start_sandbox(sandbox_id)
        return sandbox

    async def execute(self, ...):
        sandbox = await self._ensure_sandbox()
        # Execute command in sandbox
        result = await sandbox.process.execute(...)
        return result
```

---

### 10. **Response Streaming** (`backend/run_agent_background.py`)

**Function**: `process_agent_responses()` (line 323)

**What Happens**:

1. **Consume Generator**: Iterates through `AgentRunner.run()` generator
2. **Publish to Redis**: Publishes each chunk to Redis pub/sub channel
3. **Save to Database**: Persists messages to `messages` table
4. **Track Status**: Monitors for completion or errors

**Key Code**:

```python
async def process_agent_responses(agent_gen, agent_run_id, ...):
    async for response in agent_gen:
        # Publish to Redis for real-time streaming
        await redis.publish(f"agent_run:{agent_run_id}", json.dumps(response))

        # Save to database
        if response.get("type") == "llm_response":
            await thread_manager.add_message(...)
```

---

### 11. **Frontend Streaming** (`backend/core/agent_runs.py`)

**Endpoint**: `/agent-run/{agent_run_id}/stream` (not shown but exists)

**What Happens**:

1. **Subscribe to Redis**: Subscribes to agent run's pub/sub channel
2. **Stream SSE**: Sends Server-Sent Events to frontend
3. **Real-time Updates**: Frontend receives chunks as they're generated

---

### 12. **Completion** (`backend/run_agent_background.py`)

**What Happens**:

1. **Update Status**: Sets `agent_runs.status` to "completed"
2. **Send Notification**: Notifies user (if configured)
3. **Cleanup**: Releases Redis locks, closes connections
4. **Billing**: Records token usage for billing

---

## 🔧 Key Components Summary

### **Database Tables**:

- `threads`: Conversation threads
- `messages`: All messages (user, assistant, tool results)
- `agent_runs`: Agent execution records
- `projects`: Project containers (with sandbox metadata)
- `agents`: Agent configurations

### **Key Services**:

- **Supabase**: Database and auth
- **Redis**: Caching, pub/sub, distributed locking
- **Daytona**: Sandbox execution environments
- **LiteLLM**: LLM API abstraction
- **Dramatiq**: Background task queue

### **Tool Types**:

1. **Sandbox Tools**: Execute in isolated environments (`sb_shell_tool`, `sb_files_tool`, etc.)
2. **Browser Tools**: Web automation (`browser_tool`)
3. **Search Tools**: Web search, image search, etc.
4. **Utility Tools**: Data providers, MCP tools, etc.

---

## 🔄 Complete Request Flow Diagram

```
┌─────────────┐
│   Frontend  │
│  (Next.js)  │
└──────┬──────┘
       │ POST /api/agent/start
       │ {prompt, files, thread_id}
       ▼
┌─────────────────────┐
│   FastAPI (api.py)  │
│  - Auth (JWT)       │
│  - CORS             │
└──────┬──────────────┘
       │
       ▼
┌──────────────────────────┐
│ unified_agent_start()    │
│ (agent_runs.py:771)      │
│  - Validate request      │
│  - Handle file uploads   │
│  - Create sandbox        │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ start_agent_run()        │
│ (agent_runs.py:588)      │
│  - Load agent config     │
│  - Create thread         │
│  - Add user message      │
│  - Create agent_run      │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ _trigger_agent_background│
│ (agent_runs.py:365)     │
│  - Enqueue to Dramatiq   │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ run_agent_background()   │
│ (run_agent_background.py)│
│  - Acquire lock          │
│  - Setup Redis pub/sub   │
│  - Start agent runner    │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ AgentRunner.run()        │
│ (run.py:800)             │
│  - Register tools        │
│  - Main execution loop   │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ ThreadManager.run_thread()│
│ (thread_manager.py:278)  │
│  - Load messages         │
│  - Call LLM              │
│  - Stream response       │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ ResponseProcessor         │
│ (response_processor.py)  │
│  - Detect tool calls     │
│  - Execute tools         │
│  - Stream results        │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ Tool Execution           │
│ (various tool classes)   │
│  - Sandbox tools         │
│  - Browser tools         │
│  - Search tools          │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────────────┐
│ Redis Pub/Sub            │
│  - Stream to frontend    │
│  - Save to database     │
└──────┬───────────────────┘
       │
       ▼
┌─────────────┐
│  Frontend   │
│  (Updates)  │
└─────────────┘
```

---

## 📝 Important Notes

1. **Async Throughout**: Everything is async/await for concurrency
2. **Streaming**: Responses stream in real-time via Redis pub/sub
3. **Tool Execution**: Tools execute asynchronously, results fed back to LLM
4. **Sandbox Isolation**: Each project gets its own Daytona sandbox
5. **Distributed**: Multiple workers can process different agent runs
6. **State Management**: Redis for real-time state, Supabase for persistence

---

## 🎓 Learning Path

To understand the codebase better:

1. **Start Here**: `backend/api.py` - Main FastAPI app
2. **Request Entry**: `backend/core/agent_runs.py` - `unified_agent_start()`
3. **Background Work**: `backend/run_agent_background.py` - Worker
4. **Agent Logic**: `backend/core/run.py` - `AgentRunner`
5. **LLM Interaction**: `backend/core/agentpress/thread_manager.py`
6. **Tool System**: `backend/core/agentpress/response_processor.py`
7. **Sandbox Tools**: `backend/core/sandbox/tool_base.py`
