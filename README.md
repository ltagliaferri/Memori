[![Memori Labs](https://s3.us-east-1.amazonaws.com/images.memorilabs.ai/banner.png)](https://memorilabs.ai/)

<p align="center">
  <strong>The missing memory layer for AI</strong>
</p>

<p align="center">
  <i>Memori plugs into the software and infrastructure you already use. It seamlessly integrates into the architecture you've already designed, and is LLM-, datastore-, and framework-agnostic.</i>
</p>
<p align="center">
  <a href="https://trendshift.io/repositories/15418">
    <img src="https://trendshift.io/_next/image?url=https%3A%2F%2Ftrendshift.io%2Fapi%2Fbadge%2Frepositories%2F15418&w=640&q=75" alt="Memori%2fLabs%2FMemori | Trendshif">
  </a>
</p>

<p align="center">
  <a href="https://badge.fury.io/py/memori">
    <img src="https://badge.fury.io/py/memori.svg" alt="PyPI version">
  </a>
  <a href="https://pepy.tech/projects/memori">
    <img src="https://static.pepy.tech/badge/memori" alt="Downloads">
  </a>
  <a href="https://opensource.org/license/apache-2-0">
    <img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License">
  </a>
  <a href="https://www.python.org/downloads/">
    <img src="https://img.shields.io/badge/python-3.8+-blue.svg" alt="Python 3.8+">
  </a>
  <a href="https://discord.gg/abD4eGym6v">
    <img src="https://img.shields.io/discord/1042405378304004156?logo=discord" alt="Discord">
  </a>
</p>

<p align="center">
  <a href="https://github.com/MemoriLabs/Memori/stargazers">
    <img src="https://img.shields.io/badge/⭐%20Give%20a%20Star-Support%20the%20project-orange?style=for-the-badge" alt="Give a Star">
  </a>
</p>

---

## Getting Started

Install Memori:

```bash
pip install memori
```

## Why Memori?

LLMs are stateless; they forget everything between conversations. Without memory, your AI applications can't remember user preferences, past interactions, or learned context.

**Memori gives your AI applications long-term memory** by:

- **Automatically capturing facts**: No manual prompt engineering to extract and store information
- **Building knowledge graphs**: Creates semantic relationships between entities, preferences, and events
- **Providing relevant context**: Recalls memories when they're needed in future interactions
- **Zero latency**: Memory extraction happens in the background, never blocking your LLM calls
- **Complete vendor flexibility**: Works with any LLM (OpenAI, Anthropic, Gemini, xAI), any database (PostgreSQL, MongoDB, SQLite), and any framework (LangChain, Agno, or raw SDK)

To get started, wrap your LLM client with Memori — no changes to your prompts or API calls needed. Memori intercepts LLM interactions, extracts memories, and augments future prompts with relevant context automatically.

## Quickstart

> **Note:** Memori requires attribution to create memories. You'll need to specify an `entity_id` (who the memories belong to, like a user) and a `process_id` (which app/agent is creating them). See the [Attribution](#attribution) section below for details.

### Basic Setup

Add Memori to your existing LLM application:

```python
import os
import sqlite3
from memori import Memori
from openai import OpenAI

# Set up your database connection
def get_sqlite_connection():
    return sqlite3.connect("memori.db")

# Create your LLM client as usual
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

# Register the client with Memori
memori = Memori(conn=get_sqlite_connection).llm.register(client)
memori.attribution(entity_id="user-123", process_id="my-chatbot")
memori.config.storage.build()

# Use your LLM client exactly as before - Memori works automatically
response = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[{"role": "user", "content": "My favorite color is blue."}]
)
print(response.choices[0].message.content)
```

Now, Memori will intercept your LLM calls, extract facts (`user-123's favorite color is blue`), and store them in your database.

Note that this is fully functional code — you can use Memori in production with just this setup. In long-running applications (web servers, chatbots, agents), memories will automatically persist across requests and conversations.

The Memory Persistence Example in the next section demonstrates how memory retrieval works by simulating separate sessions.

### Memory Persistence Example

A complete example showing how memories persist across sessions:

```python
import os
import sqlite3
from memori import Memori
from openai import OpenAI

def get_sqlite_connection():
    return sqlite3.connect("memori.db")

# First interaction - store a memory
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
memori = Memori(conn=get_sqlite_connection).llm.register(client)
memori.attribution(entity_id="user-123", process_id="my-chatbot")
memori.config.storage.build()

response = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[
      {
        "role": "user",
        "content": "My favorite color is blue."
      }]
)
print(response.choices[0].message.content)

# Wait for memories to be processed (only needed for short-lived scripts)
memori.augmentation.wait()

# Simulate a new session - reset the client and memori instance
# This proves the memory was stored in the database, not just in RAM
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
memori = Memori(conn=get_sqlite_connection).llm.register(client)
memori.attribution(entity_id="user-123", process_id="my-chatbot")

# Second interaction - Memori retrieves the memory and augments the prompt
response = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[
      {
        "role": "user",
        "content": "What's my favorite color?"
        }]
)
print(response.choices[0].message.content)  # "Your favorite color is blue!"
```

Now, the LLM remembers without the information being in the message history — Memori retrieved it from the database and added it to the context automatically.

### Explore the Stored Memories

After running the quickstart, you can inspect what Memori stored in the database:

```bash
# View conversation messages
sqlite3 memori.db "SELECT * FROM memori_conversation_message;"

# View extracted facts about entities
sqlite3 memori.db "SELECT * FROM memori_entity_fact;"

# View process attributes
sqlite3 memori.db "SELECT * FROM memori_process_attribute;"

# View knowledge graph relationships
sqlite3 memori.db "SELECT * FROM memori_knowledge_graph;"
```

## Attribution

To get the most out of Memori, you need to attribute your LLM interactions to an **entity** (think person, place, or thing; like a user) and a **process** (think your agent, LLM interaction, or program).

**Important:** If you do not provide any attribution, Memori cannot make memories for you.

```python
mem.attribution(entity_id="user-123", process_id="my-ai-bot")
```

- **`entity_id`**: Identifies who or what the memories belong to (for example, a user ID, organization, device)
- **`process_id`**: Identifies which application or agent is creating the memories (for example, "chat-bot", "email-assistant")

Memori organizes memories at the entity level (facts about a specific user), process level (what your agent knows how to do), and session level (the current conversation).

## Session Management

Memori uses sessions to group your LLM interactions together. For example, if you have an agent that executes multiple steps, those will be recorded in a single session.

By default, Memori handles setting the session for you, but you can start a new session or override it with the following code:

```python
mem.new_session()
```

or

```python
session_id = mem.config.session_id

# ...

mem.set_session(session_id)
```

Automatic session management works well for most use cases, but manual control gives you flexibility for features like conversation resets or multi-turn task workflows.

## Configuration

Complete these one-time configuration steps to prepare Memori for use in your application.

### Suggested Setup

For optimal performance, run this command once:

```bash
python -m memori setup
```

This step is optional but prepares your environment for faster execution. If you skip it, Memori will run the setup automatically on first use, making that initial run slightly slower.

### Configure Your Database

Before using Memori, you must create the database schema. Run `config.storage.build()` to create the necessary tables.

**When to run this:**
- **First time setup**: Before your first Memori interaction
- **After upgrading Memori**: When you update to a new version (automatic migrations will run)
- **In CI/CD**: As part of your deployment pipeline

```python
# Run once during setup or deployment
Memori(conn=db_session_factory).config.storage.build()
```

Once the schema is created, instantiate Memori normally in your application:

```python
from openai import OpenAI
from memori import Memori

client = OpenAI(...)
mem = Memori(conn=db_session_factory).llm.register(client)
```

**Note:** The quickstart example includes `config.storage.build()` for convenience, but in production you'd typically run this separately during deployment, not on every application start.

## Supported LLM Providers

Memori works with all major LLM providers. You can swap the client following the examples below, and everything else will remain the same.

**Note**: All examples assume `import os` for environment variables.

### OpenAI

```bash
export OPENAI_API_KEY=sk-...
```

```python
from openai import OpenAI

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
memori = Memori(conn=get_connection).llm.register(client)
```

### Anthropic (Claude)

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

```python
from anthropic import Anthropic

client = Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))
memori = Memori(conn=get_connection).llm.register(client)
```

### Google Gemini

```bash
export GEMINI_API_KEY=...
```

```python
import google.generativeai as genai

genai.configure(api_key=os.getenv("GEMINI_API_KEY"))
client = genai.GenerativeModel("gemini-pro")
memori = Memori(conn=get_connection).llm.register(client)
```

### xAI (Grok)

```bash
export XAI_API_KEY=...
```

```python
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("XAI_API_KEY"),
    base_url="https://api.x.ai/v1"
)
memori = Memori(conn=get_connection).llm.register(client)
```

### AWS Bedrock

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")
memori = Memori(conn=get_connection).llm.register(client)
```

**All providers support:** unstreamed, streamed, synchronous, and asynchronous interactions.

## Supported Frameworks

- Agno
- LangChain

## Supported Platforms

- Nebius AI Studio

## Supported Database Integrations

- **DB API 2.0** - Direct support for any Python database driver that implements the [PEP 249 Database API Specification v2.0](https://peps.python.org/pep-0249/). This includes drivers like `psycopg`, `pymysql`, `MySQLdb`, `cx_Oracle`, `oracledb`, and `sqlite3`.
- **Django** - Native integration with Django's ORM and database layer
- SQLAlchemy

## Supported Datastores

- [CockroachDB](https://github.com/MemoriLabs/Memori/tree/main/examples/cockroachdb) - Full example with setup instructions
- MariaDB
- [MongoDB](https://github.com/MemoriLabs/Memori/tree/main/examples/mongodb) - Full example with setup instructions
- MySQL
- [Neon](https://github.com/MemoriLabs/Memori/tree/main/examples/neon) - Full example with setup instructions
- Oracle
- [PostgreSQL](https://github.com/MemoriLabs/Memori/tree/main/examples/postgres) - Full example with setup instructions
- [SQLite](https://github.com/MemoriLabs/Memori/tree/main/examples/sqlite) - Full example with setup instructions
- Supabase

## Demos

Once you've set up Memori, check out the [Memori Cookbook](https://github.com/MemoriLabs/memori-cookbook) for real-world examples like customer support agents, study coaches, and wellness assistants.

## Understanding Memori Advanced Augmentation

Advanced Augmentation is Memori's intelligent memory extraction system that runs automatically in the background.

### What It Does

While you interact with your LLM, Memori's Advanced Augmentation extracts and organizes information at three levels:

- **Entity level**: Facts about users, people, places, or things (for example, "Alex prefers Python over JavaScript")
- **Process level**: Knowledge about what your agent/app does (as in, "This chatbot helps with recipe recommendations")
- **Session level**: Context from the current conversation

### What Gets Extracted

Advanced Augmentation automatically captures:

- **Attributes**: Characteristics and properties (age, location, role)
- **Events**: Important occurrences and actions
- **Facts**: Specific pieces of information
- **People**: Relationships and connections
- **Preferences**: Likes, dislikes, and choices
- **Relationships**: How entities relate to each other
- **Rules**: Constraints and business logic
- **Skills**: Abilities and capabilities

### How It Works

```
User: "I live in Paris and work as a data scientist."
  ↓
LLM Response: "That's wonderful! Paris is a great city..."
  ↓
Advanced Augmentation (background):
  - Extracts: "user-123 lives in Paris"
  - Extracts: "user-123 works as data scientist"
  - Creates knowledge graph relationships
  ↓
Next conversation: Memori augments prompts with relevant memories
```

Extraction happens asynchronously with **zero latency** and never blocks your LLM calls.

Read more in the [Advanced Augmentation documentation](https://github.com/MemoriLabs/Memori/blob/main/docs/advanced-augmentation.md).

By default, Memori Advanced Augmentation is available without an account but rate limited. When you need increased limits, [sign up for Memori Advanced Augmentation](https://app.memorilabs.ai/signup) or execute the following:

```bash
python -m memori sign-up <email_address>
```

Memori Advanced Augmentation is always free for developers!

Once you've obtained an API key, set the following environment variable:

```bash
export MEMORI_API_KEY=[api_key]
```

## Managing Your Quota

At any time, you can check your quota by executing the following:

```bash
python -m memori quota
```

You can check your account at [https://memorilabs.ai/](https://memorilabs.ai/). If you have reached your IP address quota, sign up and get an API key for increased limits.

If your API key exceeds its quota limits we will email you and let you know.

## Command Line Interface (CLI)

To use the Memori CLI, execute the following from the command line:

```bash
python -m memori
```

This will display a menu of the available options. For more information about what you can do with the Memori CLI, please reference our [Command Line Interface doc](https://github.com/MemoriLabs/Memori/blob/main/docs/cli.md).

## What's New In v3?

- Significant performance improvements using Advanced Augmentation.
- Threaded, zero latency replacement for the v2 extraction agent.
- LLM agnostic with support for all of the major foundational models.
- Datastore agnostic with support for all major databases and document stores.
- Adapter/driver architecture to make contributions easier.
- Vectorized memories and in-memory semantic search for more accurate context.
- Third normal form schema including storage of semantic triples for a knowledge graph.
- Reduced development overhead to a single line of code.
- Automatic schema migrations.

## Contributing

We welcome contributions from the community! Please review our [Contributing Guidelines](https://github.com/MemoriLabs/Memori/blob/main/CONTRIBUTING.md) for details on:

- Setting up your development environment
- Code style and standards
- Submitting pull requests
- Reporting issues

---

## Community and Support

- **Documentation**: [https://memorilabs.ai/docs](https://memorilabs.ai/docs)
- **Discord**: [https://discord.gg/abD4eGym6v](https://discord.gg/abD4eGym6v)
- **Issues**: [GitHub Issues](https://github.com/MemoriLabs/Memori/issues)

---

## License

Apache 2.0 - see [LICENSE](https://github.com/MemoriLabs/Memori/blob/main/LICENSE)

---

**Star us on GitHub** to support the project

[![Star History](https://api.star-history.com/svg?repos=MemoriLabs/memori&type=date)](https://star-history.com/#MemoriLabs/memori)
