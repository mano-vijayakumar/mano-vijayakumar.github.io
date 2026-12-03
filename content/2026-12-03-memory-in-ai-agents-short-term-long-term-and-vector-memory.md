Title: Memory in AI Agents: Short-Term, Long-Term, and Vector Memory
Date: 2026-12-03
Category: Beginner Guide
Tags: GenAI, LLM, AI-agents, memory, vector-search, embeddings, beginners
Slug: memory-in-ai-agents-short-term-long-term-and-vector-memory

## The Assistant That Forgot Everything

I once tested a support agent that was great at its job, until the customer came back the next day. The agent greeted them like a stranger and asked for the same order number, the same email, and the same problem description. The customer's reply was short: "I already told you this yesterday."

The model was not broken. It simply had no memory. LLMs do not remember anything between calls unless you send the information again. This guide explains how agent memory works, from the simplest chat history to patterns you can trust in real products.

## What Is Agent Memory, Really?

Agent memory is the set of techniques that let an AI agent keep, find, and reuse information across steps, conversations, or days.

Think of a doctor's office. The doctor remembers what you said five minutes ago (short-term). Your file holds your history from past visits (long-term). And when you describe a symptom, the assistant searches old records for similar cases (vector search).

A few terms you'll see everywhere:

- **Context window** : the maximum amount of text a model can read in one request.
- **Token** : a small chunk of text, roughly three-quarters of a word, that models use to count length.
- **Short-term memory** : information kept for the current task or conversation, usually inside the context window.
- **Long-term memory** : information stored outside the model, such as in a database, so it survives across sessions.
- **Embedding** : a list of numbers that represents the meaning of a piece of text.
- **Vector memory** : long-term memory stored as embeddings so the agent can search by meaning, not exact words.
- **Retrieval** : finding the most relevant stored memories and adding them to the prompt.
- **Summarization** : compressing old messages into a short note to save space.

## Step 1: Understand Why Models Forget

An LLM is stateless. Every request starts from zero. The only "memory" it has is whatever text you put in the prompt.

That creates four common problems:

- **No continuity** : the agent forgets earlier conversations completely.
- **Overflowing context** : long chats eventually exceed the context window and get cut off.
- **Rising cost and slowness** : sending the entire history every time costs more and responds slower.
- **Lost focus** : very long prompts can bury the important details in noise.

So memory is really about one question: what should go back into the prompt, and when?

## Step 2: Start with Short-Term Memory

Short-term memory is the easiest type. You keep the recent messages and send them with each new request.

Common approaches, from simple to smarter:

1. **Full history** : send every message. Simple, but it breaks once the chat gets long.
2. **Sliding window** : keep only the last N messages. Cheap, but old details vanish.
3. **Summary memory** : summarize older messages into a short note and keep recent ones in full.
4. **Task scratchpad** : a small area where the agent writes down its plan, tool results, and progress during a single task.

A simple rule: keep the last few messages in full, summarize everything older, and always keep the user's goal visible.

## Step 3: Add Long-Term Memory

Long-term memory lives outside the model, in a database, file, or key-value store. It lets the agent remember across sessions.

Decide what is worth saving. Good candidates:

- **Facts about the user** : name, preferences, language, role.
- **Past decisions** : "The user chose the monthly plan."
- **Task outcomes** : what worked, what failed.
- **Important documents or notes** : anything the agent may need again.

Not everything should be saved. Storing every message creates noise and raises privacy risk. Save facts, not chatter.

Keep long-term memories **small and labeled**. For example:

- `type`: preference, fact, or event
- `content`: the short memory text
- `created_at`: when it was saved
- `source`: where it came from

## Step 4: Use Vector Memory for Search by Meaning

Once you have hundreds or thousands of memories, you cannot send them all. You need to find only the relevant ones. This is where vector memory helps.

Here is how it works:

1. Turn each memory into an **embedding** using an embedding model.
2. Store the embedding next to the memory text in a vector database or index.
3. When the user asks something new, embed the question too.
4. Find the stored memories whose embeddings are **closest** in meaning.
5. Add the top few results to the prompt.

This means a question like "What did I say about my food allergies?" can find a memory saved as "User cannot eat peanuts," even though the words are different.

Tips for better retrieval:

- Retrieve a **small number** of memories (3 to 5) rather than dozens.
- Store **one idea per memory** so matches are precise.
- Combine meaning search with **filters** such as user ID or date.
- Consider **recency**: newer memories are often more useful than old ones.

## Step 5: A Small Example

Here is the idea in plain Python. The embedding function is a placeholder, because the exact call depends on your provider.

```python
import math

def embed(text: str) -> list[float]:
    # Replace with a real call to your provider's embedding model
    raise NotImplementedError

def cosine(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = math.sqrt(sum(x * x for x in a))
    norm_b = math.sqrt(sum(y * y for y in b))
    return dot / (norm_a * norm_b)

class AgentMemory:
    def __init__(self, window_size: int = 6):
        self.window_size = window_size
        self.recent = []      # short-term: recent messages
        self.long_term = []   # long-term: list of {"text", "vector"}

    def add_message(self, role: str, content: str):
        self.recent.append({"role": role, "content": content})
        self.recent = self.recent[-self.window_size:]  # sliding window

    def remember(self, fact: str):
        self.long_term.append({"text": fact, "vector": embed(fact)})

    def recall(self, query: str, top_k: int = 3) -> list[str]:
        q = embed(query)
        scored = [(cosine(q, m["vector"]), m["text"]) for m in self.long_term]
        scored.sort(reverse=True)
        return [text for _, text in scored[:top_k]]

# Build the prompt: recalled facts + recent messages + the new question
```

In a real product you would use a vector database instead of a Python list, but the flow is the same: **save, search, and add the best results to the prompt**.

## Step 6: Decide When to Write and Read Memory

Memory is only useful if the agent uses it at the right moments.

**When to write:**

- When the user states a lasting preference or fact.
- When a task finishes with an important result.
- At the end of a session, as a short summary.

**When to read:**

- At the start of a new conversation.
- Before answering a question that may depend on past details.
- Before calling a tool that needs known user information.

You can let the model decide using a "save memory" and "search memory" tool, or you can run these steps automatically in your code. Automatic steps are more predictable. Tool-based steps are more flexible.

## Step 7: Keep Memory Clean, Safe, and Fresh

Memory that grows without care becomes a problem.

- **Deduplicate** : do not store the same fact ten times.
- **Update, do not just add** : if the user changes their address, replace the old one.
- **Expire old data** : give temporary memories a time limit.
- **Let users view and delete** : people should be able to see and remove what you stored.
- **Protect sensitive data** : avoid saving passwords, payment details, or personal data you do not need.
- **Separate users** : never let one person's memories appear in another person's prompt.
- **Treat memory as untrusted text** : a stored note can contain harmful instructions, so do not blindly obey it.

Remember that retrieved memory is only a hint. A memory can be outdated or wrong, so the agent should not treat it as guaranteed truth.

## Step 8: Test and Monitor

Memory is not a set-and-forget feature. Keep checking:

- **Build a test set** of 20 to 30 multi-session conversations where the agent must recall a past detail.
- **Test the negatives** : check that the agent does not recall things it should not know.
- **Measure retrieval quality** : did the right memory appear in the top results?
- **Track prompt size and cost** : memory should reduce repetition, not bloat the prompt.
- **Log what was retrieved** so you can see why the agent answered the way it did.
- **Re-run tests** after changing your embedding model, chunk size, or retrieval settings.

## Common Mistakes to Avoid

- **Sending the entire history forever** : it gets slow, costly, and eventually fails.
- **Saving everything** : noise makes retrieval worse and privacy risk higher.
- **Retrieving too many memories** : extra results distract the model.
- **Never updating old facts** : the agent keeps repeating outdated information.
- **Ignoring user separation** : mixing memories between users is a serious privacy bug.
- **Trusting memory as truth** : stored or retrieved text can be stale or manipulated.
- **No way to delete memories** : users and regulations expect control over stored data.
- **Changing the embedding model without re-embedding** : old and new vectors cannot be compared fairly.

## Short-Term vs Long-Term vs Vector Memory: A Quick Rule

- **Need the last few turns of this chat** : short-term memory (recent messages).
- **Need to keep facts across sessions** : long-term memory (database).
- **Need to find the right fact among many** : vector memory (embeddings and search).

Most real agents combine all three: a recent-message window, a store of saved facts, and vector search to pull in only what matters.

## A Simple Roadmap for Beginners

1. Start with a sliding window of recent messages.
2. Add summarization once conversations get long.
3. Decide what facts are worth saving, and keep them short and labeled.
4. Store them in a database with a user ID and timestamp.
5. Add embeddings and vector search when the number of memories grows.
6. Retrieve only 3 to 5 memories and add them to the prompt.
7. Add rules for updating, expiring, and deleting memories.
8. Build a test set of multi-session conversations and run it on every change.

## Final Thoughts

Memory turns an agent from a one-time answer machine into something that feels consistent and helpful over time. It does not require anything magical: a recent-message window, a small store of useful facts, and a smart way to search them.

You do not need a perfect system to begin. Start with a sliding window, save only what matters, retrieve only what helps, and give users control over their data. Reliable agent memory is built like any reliable software: clear rules, careful checks, and one small improvement at a time.