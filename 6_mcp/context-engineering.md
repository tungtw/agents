```mermaid
flowchart LR
    subgraph FullContext ["Full Context assembled for LLM"]
        A["Instructions / System Prompt<br/>Agent role, rules, guardrails"]
        B["User Prompt<br/>Current user request"]
        C["State / History<br/>Short-term session memory"]
        D["Long-Term Memory<br/>Persistent cross-session facts"]
        E["Retrieved Information (RAG)<br/>Relevant docs / knowledge base"]
        F["Available Tools<br/>ADK / MCP tool schemas"]
        G["Structured Output<br/>Schema-bound JSON / Pydantic"]
    end

    A & B & C --> E
    D -.-> E
    F --> G

    classDef system fill:#854d0e,stroke:#facc15,color:#ffffff
    classDef user fill:#581c87,stroke:#d8b4fe,color:#ffffff
    classDef shortmem fill:#374151,stroke:#d1d5db,color:#ffffff
    classDef longmem fill:#9f1239,stroke:#fda4af,color:#ffffff
    classDef rag fill:#1e40af,stroke:#93c5fd,color:#ffffff
    classDef tool fill:#14532d,stroke:#86efac,color:#ffffff
    classDef structured fill:#166534,stroke:#bbf7d0,color:#ffffff

    class A system
    class B user
    class C shortmem
    class D longmem
    class E rag
    class F tool
    class G structured
```

This diagram defines **Context Engineering**: the practice of carefully assembling all information that the LLM sees before it makes a decision or generates a response. The big outer circle = the full context window / reasoning context fed to the model.

Breakdown of each circle:

1. **Instructions / System Prompt (yellow)**
   The fixed rules, role, behavior guardrails, tone, and business policies you give the model up front. It tells the agent “who to be” and how to behave.

2. **User Prompt (light purple)**
   The immediate question, request, or instruction the human just sent. This is the current goal.

3. **State / History (short-term memory, off-white)**
   Recent chat turns, intermediate agent outputs, current session state. It lives inside the active session and usually gets reset or truncated when the conversation gets too long. This is the conversation track.

4. **Long‑Term Memory (pink)**
   Persistent, cross-session memory: user preferences, past facts, profile data. It is not automatically kept in every prompt; it is selectively pulled in when relevant.

5. **Retrieved Information (RAG, light blue — overlap zone)**
   External documents, knowledge base, database records fetched at runtime because they are relevant to the user’s current question. It is the intersection of what the user asked + what the system knows externally.

6. **Available Tools (green)**
   The list of functions / MCP tools / ADK tools the model is allowed to call, plus their schemas. The model uses this part of context to decide whether to invoke a tool.

7. **Structured Output (small pale green, nested inside tools)**
   This is a subset of tool capability: the model’s ability to emit typed, schema-enforced JSON / Pydantic output instead of free text. It can be used for routing, classification, function calling.

### The overlapping meaning

The overlaps are important:

- RAG sits at the intersection of system instructions, user question, and memory: the system decides what knowledge to retrieve.
- Long‑term memory may overlap with retrieved knowledge if you pull stored user facts from your memory store.
- Tools and structured output overlap: structured output can be both a tool return format and a direct output schema for the LLM.

### Mapping this to your ADK + Quart architecture

- **System prompt**: defined in your ADK agent definition.
- **Short-term history / state**: managed by ADK session state or your own session store.
- **Long-term memory**: external database, selectively loaded before running the agent.
- **RAG**: your backend runs retrieval and injects the fetched documents into the context.
- **Tools**: native ADK `FunctionTool` or MCP tools; their schemas are injected into the model context.
- **Structured output**: `output_schema` used for classification, routing, tool arguments.

### One-sentence summary

Context engineering is the discipline of selecting, ordering, truncating, and injecting system instructions, user input, conversation history, long-term memory, retrieved knowledge, and tool schemas so the LLM receives exactly the right information to complete its task reliably.

If you want, I can turn this diagram into a clean Mermaid version you can add to your notes.
