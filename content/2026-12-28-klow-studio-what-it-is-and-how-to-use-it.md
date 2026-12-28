Title: Klow Studio: What It Is and How to Use It
Date: 2026-12-24
Category: GenAI
Tags: klow-studio, low-code, automation, workflows, no-code, ai
Slug: klow-studio-what-it-is-and-how-to-use-it
# Klow Studio: An Overview and Getting-Started Guide

Plenty of routine jobs follow one pattern: an event occurs, you collect some information, adjust it, and pass it on. A daily morning report, a response to a customer, an overdue-invoice reminder or a social post based on a blog article all fit this mould.

You could write a separate script for each, but you would then need to host and schedule it, protect its credentials, record its runs and repair it when it fails. **Klow Studio** takes care of that work so you can concentrate on the steps themselves.

This guide covers what Klow Studio is, how it is structured and how to create your first workflow.

## What is Klow Studio?

Klow Studio is a **low-code tool for designing workflows**. You create an automation by arranging **nodes** on a canvas and linking them in sequence. Each node has a single task, and together they make a **workflow** that runs automatically when triggered.

The editor is a React application built with React Flow. A FastAPI backend executes the workflows and saves them in MongoDB.

### Capabilities

- Connect to any REST or GraphQL API and work with its response
- Reshape data using no-code nodes or a small, safe expression language
- Read CSV and Excel files, scrape websites and query databases
- Send messages through email, Telegram, Slack, Discord or WhatsApp
- Post to LinkedIn, Facebook and Instagram
- Add AI models (OpenAI, Gemini, Groq, Ollama, llama.cpp) as steps, with tools and memory
- Generate a workflow from a plain-English description

## Who is it for?

- **Developers** who want automation without building and hosting a new service every time.
- **Operations and business teams** who need reports, reminders and alerts without coding. The work is mostly completing forms.
- **Teams experimenting with AI assistants** that must call APIs, read data and respond in chat apps.

## Core components

### 1. Workflows

A workflow starts with **one trigger**, followed by steps that run from left to right.

```
[Trigger] → [Step] → [Step] → [Step]
```

### 2. Triggers: what starts a workflow

| Trigger | Starts when | Typical use |
|---|---|---|
| **Manual** | You click **Run** (it can request inputs) | Testing and one-time tasks |
| **Webhook** | An external system calls the workflow's URL | Website form entries |
| **Schedule** | Once, at intervals of minutes or hours, or daily at a chosen time | Reports and reminders |
| **Telegram** | A user messages your bot | Chat assistants |

### 3. Nodes: the actions

You choose nodes from the **+** menu, where they are organised by category.

| Category | Examples | Purpose |
|---|---|---|
| **HTTP** | HTTP Request, GraphQL, Check Links | API calls |
| **Data** | Code, Edit Fields, Filter, Sort, Limit, Merge, Aggregate, Remove Duplicates, Date & Time, Crypto | Transforming and calculating |
| **Flow** | Continue If, Stop and Error, Wait, Loop Until, For Each, Execute Workflow, Run Workflow Later | Control and branching |
| **Web** | HTML Scrape, Extract Links | Collecting web page data |
| **Files and spreadsheets** | CSV, Read Excel, Convert to File, Extract from File | File handling |
| **Messaging** | Send Email, Slack, Discord, Telegram, WhatsApp | Notifications |
| **Apps** | LinkedIn, Facebook, Instagram, Shopify, Brave Search | External services |
| **Database** | MongoDB | Storing and retrieving your data |
| **AI** | AI Agent, Classify, Text to Workflow | Working with language models |

### 4. Credentials: secure key storage

You save each API key or token once under **Credentials**, then select it from a dropdown in any node that needs it. Keys are **encrypted** in the database (AES-256-GCM) and are never displayed in full again, only their last four characters. Every credential belongs to a single user.

### 5. Activity: run history

Each run is logged with its trigger and status (**Running**, **Succeeded** or **Failed**). Opening a run shows the inputs and outputs of every step, which makes this the place to troubleshoot.

## Passing data: `body` and aliases

This concept is central to Klow Studio.

- Each node has a short name, known as its **alias**. The trigger is always called `start`.
- Each node saves its result under its alias in a shared object named **`body`**.
- Later nodes can access earlier results using a **path** inside double braces.

```
body
├── start      ← trigger data (message, form fields, inputs)
├── http       ← HTTP node: output, statusCode, headers
└── code       ← Code node: result
```

| Expression | Returns |
|---|---|
| `{{body.start.name}}` | The trigger input called `name` |
| `{{body.http.output.city}}` | The `city` field in the API's JSON response |
| `{{body.http.statusCode}}` | The HTTP status code, such as `200` |
| `{{body.code.result}}` | The Code node's computed value |

Paths mirror the structure of the data: a dot moves into an object (`.city`), and `[0]` selects the first item in a list. You can also combine paths with ordinary text:

```
Hello {{body.start.name}}, your order {{body.start.orderId}} has shipped.
```

## The Code node

If no dedicated node suits your need, the **Code** node calculates a value using a small, **sandboxed** language similar to Python.

```
t = strip(body.start.name)
greeting = "Hello " + upper(t)
{"text": greeting, "length": len(t)}
```

- Every `name = ...` line defines a variable.
- The **final line becomes the result**, which later nodes read as `body.code.result`.
- Within Code, write `body...` **without** `{{ }}`.
- List comprehensions are supported: `[r.name for r in body.csv.rows if number(r.age) > 30]`.
- Only an approved set of functions is available, including `len`, `str`, `number`, `upper`, `lower`, `strip`, `split`, `join`, `replace`, `contains`, `sum`, `min`, `max`, `sorted`, `unique`, `json_parse`, `now`, `date` and `today`.
- Imports and method calls such as `text.upper()` are **deliberately blocked** to keep shared servers safe.

## AI features

### AI Agent

The **AI Agent** node responds to a prompt and returns the answer as `body.<alias>.output`. It has three connectors at the bottom:

- **Chat Model** (required): OpenAI, Gemini, Groq, Ollama or llama.cpp, each with its own credential.
- **Memory** (optional): retains recent exchanges for each session so conversations can continue.
- **Tools** (optional): used at the agent's discretion. They include an HTTP Request Tool, Read Web Page Tool, Calculator, MongoDB Tool, Brave Search, Data Analysis Tool for spreadsheet rows and Workflow Tool for running another workflow.

With the Data Analysis Tool, the model writes a short query such as "top segment by sales" and the application performs the exact calculation. The model never does the arithmetic itself.

### Text to Workflow

Add a **Text to Workflow** node, describe your goal (for example, "Every morning, fetch the weather and email me a summary"), connect a chat model and click **Generate workflow**. Before displaying the design, the server checks that:

- every node is one it can run
- all fields are valid
- references point only to earlier steps

You receive the nodes along with a checklist of remaining tasks, such as choosing credentials.

## Building your first workflow

This example sends a word to a text-reversing API and returns the result. Assume the API behaves as follows:

```
curl "https://api.example.com/reverse?input=one"
# {"input": "one", "output": "eno"}
```

### 1. Create a workflow

Go to **Workflows** and start a new one. You will see a single **+** on the canvas.

### 2. Add a trigger and input

1. Click **+** and select **Manual Trigger**.
2. Open the trigger and add a **text** input called `name`.

### 3. Add an HTTP node

1. Click the **+** after the trigger and select **HTTP**.
2. Set **Method** to `GET`.
3. Enter `https://api.example.com/reverse` as the **URI**.
4. Expand **Advanced parameters**, open **Queries**, and add the key `input` with the value `{{body.start.name}}`.

### 4. Test it

Click **Run**, type `hello` and open the HTTP step's output:

```
{ "input": "hello", "output": "olleh" }
```

The reversed word is available at `{{body.http.output.output}}`. From here, you can send it by email, post it to Slack or return it as a chat reply.

## Going live: Draft, Published and Enabled

- **Draft:** the workflow is still being edited and can only be run manually.
- **Published and Enabled:** the workflow is live. Webhook, Schedule and Telegram triggers work only in this state.

**Published and Enabled are separate switches.** A workflow that is Published but not Enabled will not respond, a frequent reason why nothing seems to happen.

## Troubleshooting with Activity

1. Open **Activity** and locate the run.
2. Check the canvas, where each step shows ✓ or ✕ and its duration.
3. Select the failed step to view its **error** and **inputs**, with path values filled in.

| Symptom | Probable cause |
|---|---|
| No run appears | Workflow not enabled, or trigger not configured |
| HTTP error 401 or 403 | Missing or incorrect API key |
| `No field 'x'` | A path refers to a nonexistent alias or field |
| Successful run but nothing sent | A **Continue If** node halted it |

## Common uses

- **Scheduled digests:** gather news or data each morning, summarise it with AI and share it in a chat or channel.
- **Chat assistants:** answer questions on Telegram or WhatsApp, check orders or hand over to a person.
- **E-commerce follow-ups:** send order updates, reorder reminders, abandoned-cart prompts and review requests.
- **Lead capture:** receive a website form through a webhook, qualify the lead with AI and alert the owner.
- **Content pipelines:** turn blog articles into social drafts, approve them in chat and publish.
- **Spreadsheet Q&A:** upload sales data and ask questions in everyday language.
- **Simple APIs:** pair a webhook with **Respond to Webhook** to create an HTTP endpoint.

## Tips for building workflows

1. **Summarise the idea in one sentence first:** "When X happens, get Y, and send Z." Each part becomes a node.
2. **Try APIs outside Klow first** using curl or their documentation. The JSON returned is what appears in `body.<alias>.output`.
3. **Add one node at a time,** running the workflow and checking Activity after each.
4. **Choose dedicated nodes** such as Filter, Sort or Edit Fields over Code where possible, as they are easier to read.
5. **Store secrets in Credentials,** never in ordinary fields.
6. **Prepare for bad input,** such as blank values, unexpected text or "not found" responses.

## Limitations

- **Waiting time:** each step can wait for at most **5 minutes**.
- **Nested workflows:** workflows can call others up to **3 levels** deep.
- **Webhook and Schedule triggers:** the workflow must be Published and Enabled. On serverless hosting, schedules depend on a cron job calling the server every minute.
- **Telegram bots:** a bot linked to one Klow server cannot also be polled by another.

## Summary

- **Triggers** start workflows.
- Each **node** performs one task.
- **`body`** carries results forward under each node's alias.
- **Activity** shows exactly what happened.

Once you understand these ideas, you can turn most "when this happens, do that" tasks into workflows without hosting any code yourself.