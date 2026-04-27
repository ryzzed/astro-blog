---
title: 'How to Build Your First AI Agent: A Complete Developer Guide'
description: 'A practical, code-first walkthrough of what AI agents are, how they work under the hood, and exactly how to build one from scratch — including tool use, memory, and a real deployment example.'
pubDate: '2026-04-28'
heroImage: '../../assets/blog-placeholder-1.jpg'
---

You have seen the demos. An AI that books calendar events, writes and runs code, searches the web, and chains those actions together without human hand-holding at every step. That is an AI agent — and the gap between "demo magic" and "production-ready system you built yourself" is smaller than you think.

This guide is code-first and skips the theory fluff. By the end you will have a working agent loop, understand every piece of it, and know exactly what to add next.

## What Makes Something an "Agent" vs. a Chatbot

A chatbot takes input and returns output. An agent takes input, decides which tools to invoke, executes those tools, observes the results, and loops — repeatedly — until the goal is satisfied. That loop is the defining feature.

The minimal anatomy of an agent:

1. **LLM backbone** — the reasoning engine that decides what to do next
2. **Tool registry** — a set of callable functions the LLM can invoke (web search, code execution, database query, API call, etc.)
3. **Memory** — context that persists across steps: the conversation history, tool outputs, and optionally long-term retrieval
4. **Agent loop** — the orchestration logic: feed the LLM the current state, parse its decision, call the right tool, feed the result back, repeat until done

Everything else — multi-agent coordination, human-in-the-loop, streaming UI — is built on top of this foundation.

## Prerequisites

- Python 3.11+
- An OpenAI API key (or Anthropic/Mistral — swap the client)
- ~30 minutes

```bash
pip install openai python-dotenv
```

## Step 1 — Define Your Tools

Tools are ordinary Python functions. The agent sees their docstrings and signatures, so write those carefully. The LLM uses them to decide when and how to call each tool.

```python
import json
import datetime

def get_current_time() -> str:
    """Return the current UTC time as an ISO 8601 string."""
    return datetime.datetime.utcnow().isoformat() + "Z"

def calculate(expression: str) -> str:
    """
    Evaluate a safe mathematical expression and return the result.
    Only arithmetic is supported: +, -, *, /, **, parentheses.
    Example: '(42 * 8) / 6'
    """
    allowed = set("0123456789+-*/(). ")
    if not all(c in allowed for c in expression):
        return "Error: expression contains disallowed characters"
    try:
        return str(eval(expression, {"__builtins__": {}}))
    except Exception as e:
        return f"Error: {e}"

def web_search(query: str) -> str:
    """
    Search the web for current information on a topic.
    Returns a summary of the top result.
    Use for any question requiring up-to-date data.
    """
    # In a real implementation: call SerpAPI, Tavily, Brave Search API, etc.
    # Returning a stub for this example.
    return f"[Stub] Top result for '{query}': No live API configured in this example."
```

Now convert them to the OpenAI tool-calling schema. This is boilerplate you will automate later, but doing it manually once helps you understand the wire format.

```python
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "get_current_time",
            "description": get_current_time.__doc__,
            "parameters": {"type": "object", "properties": {}, "required": []},
        },
    },
    {
        "type": "function",
        "function": {
            "name": "calculate",
            "description": calculate.__doc__,
            "parameters": {
                "type": "object",
                "properties": {
                    "expression": {
                        "type": "string",
                        "description": "The arithmetic expression to evaluate.",
                    }
                },
                "required": ["expression"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "web_search",
            "description": web_search.__doc__,
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "The search query."}
                },
                "required": ["query"],
            },
        },
    },
]

TOOL_REGISTRY = {
    "get_current_time": get_current_time,
    "calculate": calculate,
    "web_search": web_search,
}
```

## Step 2 — Build the Agent Loop

The loop is straightforward: call the LLM, check whether it wants to invoke a tool, call that tool, feed the result back, and keep going until the model returns a plain text response with no pending tool calls.

```python
import os
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()
client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

def run_agent(user_message: str, model: str = "gpt-4o") -> str:
    messages = [
        {
            "role": "system",
            "content": (
                "You are a helpful assistant with access to tools. "
                "Use them whenever they would improve accuracy. "
                "Think step by step before calling a tool."
            ),
        },
        {"role": "user", "content": user_message},
    ]

    while True:
        response = client.chat.completions.create(
            model=model,
            messages=messages,
            tools=TOOLS,
            tool_choice="auto",
        )

        msg = response.choices[0].message
        messages.append(msg)  # always append the assistant turn

        # If no tool calls: the agent is done, return the text
        if not msg.tool_calls:
            return msg.content

        # Otherwise, execute every requested tool call
        for tool_call in msg.tool_calls:
            fn_name = tool_call.function.name
            fn_args = json.loads(tool_call.function.arguments)

            if fn_name not in TOOL_REGISTRY:
                result = f"Error: unknown tool '{fn_name}'"
            else:
                result = TOOL_REGISTRY[fn_name](**fn_args)

            # Feed the tool result back as a tool message
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": str(result),
            })
        # Loop continues — the model will see the tool outputs and decide next step
```

Test it:

```python
if __name__ == "__main__":
    print(run_agent("What time is it, and what is 2 to the power of 16?"))
    print(run_agent("Search the web for the latest news about AI agent frameworks."))
```

That is a fully functional agent. Eleven-or-so lines of loop logic. Everything else is tooling.

## Step 3 — Add Persistent Memory

The loop above has no memory between separate invocations. Each call starts cold. For most production agents you want at least two kinds of memory:

**In-context memory** is the `messages` list itself. For single-session agents, simply persist this list between turns.

**Long-term retrieval memory** stores information across sessions using a vector database. The agent embeds observations and queries them with semantic search.

A minimal pattern using `chromadb`:

```python
import chromadb
from openai import OpenAI

client = OpenAI()
chroma = chromadb.Client()
collection = chroma.get_or_create_collection("agent_memory")

def remember(text: str, doc_id: str) -> None:
    """Store a piece of information in long-term memory."""
    embedding = client.embeddings.create(
        model="text-embedding-3-small", input=text
    ).data[0].embedding
    collection.add(documents=[text], embeddings=[embedding], ids=[doc_id])

def recall(query: str, n_results: int = 3) -> list[str]:
    """Retrieve the most relevant memories for a given query."""
    embedding = client.embeddings.create(
        model="text-embedding-3-small", input=query
    ).data[0].embedding
    results = collection.query(query_embeddings=[embedding], n_results=n_results)
    return results["documents"][0]
```

Inject recalled memories into the system prompt at the start of each agent run, and save important outputs as memories after each run completes.

## Step 4 — Handle Errors and Timeouts

Agents that run in production need guardrails.

```python
import time

MAX_ITERATIONS = 15  # prevent infinite loops
TOOL_TIMEOUT = 10    # seconds per tool call

def run_agent_safe(user_message: str) -> str:
    messages = [...]  # same setup as before
    iterations = 0

    while iterations < MAX_ITERATIONS:
        iterations += 1
        response = client.chat.completions.create(...)
        msg = response.choices[0].message
        messages.append(msg)

        if not msg.tool_calls:
            return msg.content

        for tool_call in msg.tool_calls:
            fn_name = tool_call.function.name
            fn_args = json.loads(tool_call.function.arguments)
            start = time.time()
            try:
                result = TOOL_REGISTRY[fn_name](**fn_args)
                if time.time() - start > TOOL_TIMEOUT:
                    result = "Tool call timed out."
            except Exception as e:
                result = f"Tool error: {e}"
            messages.append({"role": "tool", "tool_call_id": tool_call.id, "content": str(result)})

    return "Agent exceeded maximum iteration limit. Last state preserved."
```

Always log every tool call and its result. Agents fail in surprising ways and you will need the trace.

## What to Build Next

With a working agent, the natural next investments are:

- **Structured output validation** — use Pydantic or Instructor to guarantee the LLM returns parseable schemas from tool parameters
- **Streaming** — stream the agent's reasoning token-by-token for better UX
- **Multi-agent routing** — spawn specialized sub-agents and have an orchestrator route tasks to them (see our upcoming comparison of LangChain, CrewAI, and AutoGen)
- **Human-in-the-loop** — add an approval tool that pauses the loop until a human confirms a destructive action
- **Observability** — integrate LangSmith, Arize, or Helicone to trace every decision and cost

## Summary

An AI agent is fundamentally a loop: the LLM reasons, decides on a tool, the tool runs, the result feeds back. That cycle repeats until the task is done. Everything in every agent framework — LangChain, CrewAI, AutoGen, or your own — is scaffolding around this loop.

Build the loop yourself first. Understanding it at this level is what separates developers who can debug and extend agent systems from those who are stuck waiting for the framework to add a feature.

---

**Ready to go deeper?** Our next guide covers the major AI agent frameworks — LangChain, CrewAI, and AutoGen — compared head-to-head so you can pick the right tool for your use case. [Read the comparison →](/blog/langchain-vs-crewai-vs-autogen)
