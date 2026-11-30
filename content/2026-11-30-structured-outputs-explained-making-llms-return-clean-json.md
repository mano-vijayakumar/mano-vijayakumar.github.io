Title: Structured Outputs Explained: Making LLMs Return Clean JSON Every Time
Date: 2026-11-30
Category: Beginner Guide
Tags: GenAI, LLM, structured-outputs, JSON, function-calling, beginners
Slug: structured-outputs-explained-making-llms-return-clean-json

## The Comma That Broke Production

I once saw a small app crash at 2 a.m. because of a single missing bracket. The app asked an LLM to extract order details and return JSON. For weeks it worked perfectly. Then one night the model added a friendly sentence before the JSON: "Sure! Here is the data you asked for." The parser choked, orders stopped flowing, and nobody noticed until morning.

That is the problem structured outputs solve. LLMs are built to write text for humans, but software needs data in a predictable shape. This guide shows how to bridge that gap, from the simplest tricks to patterns you can trust in real products.

## What Are Structured Outputs, Really?

Structured outputs are a way of getting a model to respond in a fixed, machine-readable format, such as JSON that matches a schema you define, instead of free-form text.

Think of it like a paper form versus a blank page. On a blank page, people write whatever they like. On a form, every answer goes in a labeled box, and the clerk can process it automatically.

A few terms you'll see everywhere:

- **JSON** : a simple text format for data, made of keys and values, like `{"name": "Asha", "age": 29}`.
- **Schema** : a description of the shape your data must have: which fields exist, their types, and which are required.
- **JSON mode** : a setting that makes the model return valid JSON, but without guaranteeing your specific fields.
- **Schema-constrained output** : a stricter feature where the model is forced to follow your exact schema.
- **Function calling (tool use)** : a feature where the model returns the name of a function and its arguments in structured form.
- **Validation** : checking that data actually matches the schema before your code uses it.

## Step 1: Know Why Plain Prompts Fail

Asking nicely ("please return only JSON") works most of the time, but not always. Common failures include:

- **Extra chatter** : sentences before or after the JSON.
- **Markdown wrappers** : the JSON wrapped in code fences your parser does not expect.
- **Broken syntax** : missing quotes, trailing commas, or unclosed brackets.
- **Wrong types** : a number returned as text, such as "42" instead of 42.
- **Missing or invented fields** : keys you did not ask for, or required ones left out.
- **Cut-off output** : the response stops mid-way because it hit the length limit.

"Most of the time" is fine for a demo. It is not fine for software that runs thousands of times a day.

## Step 2: Define a Clear Schema

Everything starts with a good schema. Decide exactly what you want back before you write any prompt.

- Keep it **small and flat** : fewer fields and shallow nesting are easier for models to get right.
- Use **clear field names** : `delivery_date` is better than `d1`.
- Use **enums** for fixed choices : for example, `"status": "shipped" | "pending" | "cancelled"`.
- Mark fields as **required or optional** on purpose.
- Add a short **description** to each field so the model knows what it means.
- Allow a safe value like `null` or `"unknown"` when the information may not exist.

That last point matters. If a field is required but the answer is not in the text, the model may invent something just to fill the box.

## Step 3: Choose the Right Technique

There are three main levels, from weakest to strongest:

1. **Prompt only** : describe the format in your instructions and show an example. Easy, but least reliable.
2. **JSON mode** : the model is forced to produce syntactically valid JSON, but the fields and types can still be wrong.
3. **Schema-constrained output or function calling** : the model's output is restricted so it must match your schema. This is the most reliable option when your provider supports it.

A simple rule: use the strongest option your model and provider offer, and still validate the result.

## Step 4: A Small Example

Here is the idea in Python, using a schema library to define the shape and validate the result:

```python
from pydantic import BaseModel
from typing import Literal, Optional

class Order(BaseModel):
    customer_name: str
    item: str
    quantity: int
    status: Literal["pending", "shipped", "cancelled"]
    notes: Optional[str] = None

# 1. Send the text plus the schema to your LLM provider
# 2. Receive the raw JSON string
raw = '{"customer_name": "Asha", "item": "Laptop", "quantity": 2, "status": "pending"}'

# 3. Validate before using it
order = Order.model_validate_json(raw)
print(order.quantity + 1)  # safe: quantity is guaranteed to be an int
```

The exact API call depends on your provider, so check its documentation for the structured output or JSON schema option. The part that never changes is step 3: **validate before you trust**.

## Step 5: Validate, Retry, and Fall Back

Even with constrained output, treat the model's response like any other outside input.

- **Validate** against the schema every time.
- **Retry** with the error message included, so the model can fix its own mistake.
- **Limit retries** to two or three, then stop.
- **Plan a fallback** : a default value, a human review queue, or a clear error message.
- **Check for truncation** : if the response was cut off by the length limit, the JSON will be incomplete, so raise the limit or shorten the task.
- **Handle refusals** : a model may decline a request, so make sure your code can deal with a response that has no data.

Remember that valid format does not mean correct content. A perfectly shaped JSON can still contain a wrong answer, so check important values against your own rules.

## Step 6: Test and Monitor

Structured output is not a set-and-forget feature. Keep checking:

- **Build a test set** of 20 to 30 messy real-world inputs, including ones with missing data.
- **Re-run it** after every prompt, schema, or model change.
- **Track the failure rate** : how often validation fails or retries are needed.
- **Log bad outputs** so you can see patterns and improve your schema.
- **Watch for schema changes** : if you rename a field, update the prompt, the validator, and the code that reads it together.

## Common Mistakes to Avoid

- **Trusting the output without validation** : always check before using the data.
- **Huge, deeply nested schemas** : complex shapes lead to more errors and slower responses.
- **Vague field names and no descriptions** : the model has to guess what you mean.
- **Forcing required fields for missing data** : this invites made-up answers.
- **Parsing with regex or string tricks** : use a real JSON parser and schema validator.
- **Ignoring length limits** : long outputs can be cut off mid-structure.
- **Skipping the retry plan** : one bad response should not crash your whole app.
- **Putting all the thinking inside the JSON** : for hard problems, let the model reason first, then extract the final structured answer in a second step.

## Structured Output vs Free Text: A Quick Rule

- **When a person reads it** (summaries, emails, explanations) : free text is usually best.
- **When code reads it** (extraction, classification, API calls, agents) : use structured outputs.

Many apps use both: structured data for the system, and a friendly sentence generated from that data for the user.

## A Simple Roadmap for Beginners

1. Write down exactly what data your app needs from the model.
2. Define a small, flat schema with clear names, enums, and descriptions.
3. Use your provider's schema-constrained output or function calling if available.
4. Validate every response with a schema library before using it.
5. Add a retry with the error message, plus a safe fallback.
6. Build a test set of 20 to 30 tricky inputs and run it on every change.
7. Track failures and refine your schema over time.

## Final Thoughts

Structured outputs turn an LLM from a chatty assistant into a dependable part of your software. Once the output has a fixed shape, you can store it, search it, display it, and pass it to other tools without guesswork.

You do not need a perfect setup to begin. Start with a small schema, validate everything, and plan for the occasional failure. Reliable AI features are built the same way as any reliable software: clear contracts, careful checks, and one small improvement at a time.