
Title: Klow Studio: What It Is and How to Use It
Date: 2026-12-24
Category: GenAI
Tags: klow-studio, low-code, automation, workflows, no-code, ai
Slug: klow-studio-what-it-is-and-how-to-use-it

A lot of daily work boils down to this: something happens, you grab some data, tweak it and send it on. Think of morning reports, customer replies, invoice reminders or social posts drafted from a blog.

Scripting each of these is possible, but the script is only the start. It needs a server, a schedule, safe storage for secrets, logs and ongoing fixes. Klow Studio looks after all of that, leaving you to design the steps.

## Meet Klow Studio

Klow Studio is a low-code workflow builder. You drop **nodes** onto a canvas, wire them together and get a **workflow** that runs whenever its trigger fires. The editor is built with React and React Flow, while a FastAPI server runs the workflows and stores them in MongoDB.

With it, you can:

- Call REST and GraphQL APIs
- Reshape data with no-code nodes or a safe mini-language
- Work with CSV and Excel files, web pages and databases
- Message people on email, Telegram, Slack, Discord or WhatsApp
- Publish to LinkedIn, Facebook and Instagram
- Use OpenAI, Gemini, Groq, Ollama or llama.cpp models, with tools and memory
- Describe what you want in plain English and have the workflow built

It suits developers tired of hosting small services, business teams who prefer forms to code, and anyone prototyping AI assistants.

## The basics

Every workflow has **one trigger** followed by steps, read from left to right.

| Trigger | When it runs | Good for |
|---|---|---|
| **Manual** | You press **Run**, with optional inputs | Tests and one-off jobs |
| **Webhook** | Another system calls its URL | Website forms |
| **Schedule** | Once, every few minutes or hours, or daily | Reports and reminders |
| **Telegram** | Someone messages your bot | Chatbots |

Nodes live in the **+** menu:

| Group | Includes |
|---|---|
| **HTTP** | HTTP Request, GraphQL, Check Links |
| **Data** | Code, Edit Fields, Filter, Sort, Limit, Merge, Aggregate, Remove Duplicates, Date & Time, Crypto |
| **Flow** | Continue If, Stop and Error, Wait, Loop Until, For Each, Execute Workflow, Run Workflow Later |
| **Web** | HTML Scrape, Extract Links |
| **Files and spreadsheets** | CSV, Read Excel, Convert to File, Extract from File |
| **Messaging** | Send Email, Slack, Discord, Telegram, WhatsApp |
| **Apps** | LinkedIn, Facebook, Instagram, Shopify, Brave Search |
| **Database** | MongoDB |
| **AI** | AI Agent, Classify, Text to Workflow |

**Credentials** hold your API keys and tokens. Save one once, then pick it from a list in any node. Each is private to its owner, encrypted with AES-256-GCM and only ever shown as its last four characters after saving.

**Activity** is your run history. It records what started each run, whether it is Running, Succeeded or Failed, and what went into and out of every step.

## How data travels

This is the most important idea to learn. Each node has an **alias**, a short name, and the trigger's is always `start`. Results are stored under these names in a shared object called **`body`**. Later steps fetch them using paths in double braces.

| Path | What you get |
|---|---|
| `{{body.start.name}}` | The trigger's `name` input |
| `{{body.http.output.city}}` | `city` from the API response |
| `{{body.http.statusCode}}` | The status code, such as `200` |
| `{{body.code.result}}` | The Code node's answer |

Use a dot to go into an object and `[0]` for the first item in a list. Paths can sit inside normal sentences:

```
Hello {{body.start.name}}, your order {{body.start.orderId}} has shipped.
```

## The Code node

Use this when no ready-made node fits. It runs a small, sandboxed, Python-like language.

```
t = strip(body.start.name)
greeting = "Hello " + upper(t)
{"text": greeting, "length": len(t)}
```

The last line is the output, available as `body.code.result`. Write `body` paths here without braces. List comprehensions work, for example `[r.name for r in body.csv.rows if number(r.age) > 30]`.

You get a fixed set of functions, including `len`, `str`, `number`, `upper`, `lower`, `strip`, `split`, `join`, `replace`, `contains`, `sum`, `min`, `max`, `sorted`, `unique`, `json_parse`, `now`, `date` and `today`. Imports and method calls like `text.upper()` are blocked for safety.

## Adding AI

The **AI Agent** node answers a prompt and saves the reply as `body.<alias>.output`. It accepts:

- **A chat model (required):** any of the providers listed earlier, with its own credential.
- **Memory (optional):** keeps recent messages for each session.
- **Tools (optional):** HTTP Request, Read Web Page, Calculator, MongoDB, Brave Search, Data Analysis and Workflow. The agent decides when to call them.

For spreadsheet questions, the Data Analysis tool has the model write a small query while the app does the maths, so totals are calculated exactly.

**Text to Workflow** builds a draft from your description. Attach a chat model and click **Generate workflow**. The server rejects unsupported nodes, invalid fields and references that don't point to earlier steps. You also get a to-do list, such as choosing credentials.

## Try it: your first workflow

Suppose an API reverses any word you send it:

```
curl "https://api.example.com/reverse?input=one"
# {"input": "one", "output": "eno"}
```

1. Open **Workflows** and create a new one.
2. Click **+**, choose **Manual Trigger** and add a text input called `name`.
3. Click the next **+** and choose **HTTP**.
4. Set **Method** to `GET` and **URI** to `https://api.example.com/reverse`.
5. Under **Advanced parameters**, open **Queries** and add `input` with the value `{{body.start.name}}`.
6. Click **Run** and type `hello`.

The HTTP step returns:

```
{ "input": "hello", "output": "olleh" }
```

Use `{{body.http.output.output}}` to pass the result to an email, Slack message or chat reply.

## Going live

A **Draft** only runs manually. For Webhook, Schedule and Telegram triggers to fire, the workflow must be both **Published** and **Enabled**. These are two separate switches, so check both if nothing happens.

## When things go wrong

Open the run in **Activity**. Each step shows ✓ or ✕ and its duration. Click the failed one to see its inputs and error.

| Problem | Check |
|---|---|
| No run listed | Is the trigger set up and the workflow live? |
| Status 401 or 403 | Is the API key correct? |
| `No field 'x'` | Does the alias or field exist? |
| Success, but nothing sent | Did **Continue If** stop it? |

## Ideas to build

- A daily AI summary of news or data
- A Telegram or WhatsApp assistant that checks orders or hands over to a person
- Shop follow-ups such as order updates, cart nudges and review requests
- Lead capture that qualifies form entries and alerts the owner
- Social drafts from blog posts, approved in chat before publishing
- Plain-language questions about a sales spreadsheet
- A simple API using a webhook and **Respond to Webhook**

## Handy habits

1. Describe the job in one line: "When X happens, get Y and send Z."
2. Test APIs with curl or their documentation first.
3. Add one node at a time and check Activity.
4. Prefer ready-made nodes over code.
5. Keep secrets in Credentials.
6. Plan for empty, odd or missing data.

## Limits

- Each step can wait for up to 5 minutes.
- Workflows can call other workflows up to 3 levels deep.
- On serverless hosting, schedules need a cron job that calls the server every minute.
- A Telegram bot connected to one Klow server can't be polled by another.

## In short

Triggers start the flow, nodes do the work, `body` carries results forward and Activity shows what happened. With those four ideas, you can automate most "when this, do that" jobs without hosting code yourself.