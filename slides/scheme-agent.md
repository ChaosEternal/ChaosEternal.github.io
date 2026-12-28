---
marp: true
theme: paper-ink
paginate: true
---

<!-- _class: title -->

# scheme-agent

An AI agent in Chez Scheme, and the graph it remembers with

Under development. State of the code on 2026-12-28.

---

<!-- _class: section -->

# Part 1: the agent

What it is, how it runs, and how well it does

---

## What scheme-agent is

An **agent** is a program that lets a language model act. It sends the model a request, runs the
actions the model asks for, and sends the results back.

scheme-agent is one of these, written in **Chez Scheme**, a compiled dialect of Lisp.

- About 4,800 lines of Scheme, and 7,200 lines of Scheme tests.
- It talks to models over HTTP and keeps its memory in SQLite.
- It calls the libcurl and libsqlite3 libraries directly through Chez's **FFI**, the built-in way to
  call C code. No C had to be written or compiled.

---

## The parts

```mermaid
%%{init: {"themeVariables": {"fontSize": "26px"}}}%%
flowchart LR
  U([User]) <--> R["REPL<br/>reads a message,<br/>prints the reply"]
  R <--> L["Agent loop"]
  L <--> C["Model client"]
  C <--> M([Language model])
  L <--> T["Tools"]
  T --> A["rest_api_call<br/>execute_scheme_code"]
  T --> G["Graph memory<br/>SQLite"]
  L -->|records every step| G
  G -->|fills the context| R
```

The **REPL** is the prompt where the user types. The **context** is the text the model sees on one
call.

---

## The agent loop

```
request = context from memory + the user's message
repeat, at most 10 times:
    answer = call the model with the request and the tool list
    if the answer asks for tools:
        run each tool, in the order asked
        add the answer and the results to the request
    otherwise:
        return the answer
```

- A **tool** is an action the program offers the model.
- A **turn** is one user message and everything up to its reply.
- A turn can hold several model calls. `--max-iterations` sets the limit, and 10 is the default.

---

## Four ways a turn ends

| What happens | What the user sees |
|---|---|
| The model finishes its answer | The answer. If it holds only reasoning, the reasoning |
| The call limit is reached | What the model wrote along the way, or a fixed notice if it wrote nothing |
| The model stops for any other reason, such as its length limit | Whatever text came back |
| The model call itself fails | One `Error:` line. The REPL keeps running |

A tool that fails does not end the turn. The model gets the error as the tool's result and can try
something else.

---

## The model client

It speaks one protocol: the **Anthropic Messages API**, at `/v1/messages`.

| Where the model ran | What it needed |
|---|---|
| Ollama, a program that serves local models and its own cloud ones | Nothing. This is the default, with `qwen3.5:latest` |
| DeepSeek, through OrcaRouter, a paid gateway to many models | A small proxy that adds the API key |
| Claude Opus 5.6 and Haiku 5.5, direct from Anthropic | A small proxy that adds the key and version header, and drops `temperature` |
| Neutrino-2, on a home GPU | A small proxy that translates to the protocol its server speaks, and drops `temperature` |

The client always sends a `temperature` and a dummy key. So a service that checks the key still needs
a proxy in front of it.

---

## The five tools

| Tool | What it does |
|---|---|
| `rest_api_call` | Sends an HTTP GET, POST, PUT or DELETE request |
| `execute_scheme_code` | Checks a piece of Scheme code, then runs it |
| `memory_search` | Finds past steps by keyword |
| `memory_get` | Reads one past step in full |
| `memory_note` | Records something worth keeping, or corrects an older note |

`rest_api_call` accepts only `http://` and `https://` addresses. It has no other check in front of
it.

A sixth tool, `ask_user`, exists only with an experimental setting that part 2 explains.

---

## Safety: code is checked before it runs

**harness-checker** is a separate program that reads the model's code without running it.

| Check | Example it refuses |
|---|---|
| Beyond basic forms and names the code defines itself, only 132 listed names may be used | `(system "rm -rf /")` |
| Arguments must fit the function: right number, right type | `(string-length 5)` |
| The code must be shown to finish | `(define (f) (f)) (f)` |

Code that passes then runs in a sandbox. The sandbox holds only standard Scheme and a few extra
names. It stops the code after 10 million steps, in case the check missed an endless loop.

A refusal goes back to the model with the reason, so it can rewrite the code.

---

## Using it

The REPL has two commands, `/help` and `/quit`. The rest is set when it starts. The main options:

| Option | Default | Sets |
|---|---|---|
| `--model`, `--endpoint` | `qwen3.5:latest`, local Ollama | Which model, and where |
| `--graph-memory FILE` | none | Where memory is kept. Without it, memory ends with the program |
| `--max-context-chars` | 100,000 | The most memory text per turn |
| `--max-iterations` | 10 | The most model calls per turn |
| `--summaries on` or `off` | on | Group descriptions, explained in part 2 |
| `--segment input` or `group` | input | Where a conversation starts again, explained in part 2 |
| `--system-prompt FILE` | built in | The standing instructions |

---

## How the code is tested

`run-tests.sh` runs 27 test files:

- **23 need no model.** Where a test needs replies, a fake model server gives scripted ones. One
  file starts the whole program and types into it.
- **4 need a live model** on local Ollama. They are skipped when Ollama is not running.

The memory comparison tool has 220 Python tests of its own.

Tests show that the code does what it says. They do not show that the agent is any good. Two other
tools measure that, and a third measures the models it runs on.

---

## Measure 1: sealed tasks

**Sealed** tasks were written after the test program was frozen, and kept out of the repository. A
good score cannot come from tuning to them.

| Model running scheme-agent | Scheme tasks passed, public | Scheme tasks passed, sealed |
|---|---|---|
| qwen3.5 | 5 of 5 | 2 of 3 |
| gemma4 31b | 4 of 5 | 2 of 3 |
| nemotron-3-ultra | 2 of 5 | 2 of 3 |
| minimax-m3 | 4 of 5 | 3 of 3 |

A task passes only if all five runs of it are right. qwen3.5, gemma4 31b and nemotron-3-ultra all missed
the same sealed task. gemma4 31b got four of its five runs right. That task uses ordinary functions, such
as `gcd`, that the safety check does not allow.

These are June 2026 runs. The agent has changed a lot since.

---

## Measure 2: learning a hidden machine

A **DFA** is a small machine that reads a word and says yes or no. The model must work out a hidden
one by asking two kinds of question:

- Does the machine accept this word?
- Is this my machine? If not, it gets back a word that proves it wrong.

**L\*** is the textbook method for this puzzle. The number of questions L\* needs is the yardstick,
so a score means the same thing for every model.

This benchmark has its own small loop in Python. **It measures the model, not scheme-agent's code.**

---

## Measure 2: results

| Hidden machine | L\* needs | Limit | gemma4 31b | minimax-m3 | nemotron-3-ultra | qwen3.5, local |
|---|---|---|---|---|---|---|
| 3 states | 13 | 40 | solved | solved | solved | solved |
| 4 states | 33 | 60 | no | no | no | no |
| 6 states | 69 | 80 | no | solved | solved | no |
| 8 states | 191 | 240 | no | no | solved | no |

**Solved** means at least one recorded run solved it. Repeat runs often disagreed, so read the table
as examples and not as rates.

- minimax-m3 solved the 6-state machine in 65 questions, fewer than L\* needs.
- nemotron-3-ultra solved the 6-state and 8-state machines once each and repeated neither.

---

## Measure 2: two more models

These ran in December, with a longer answer limit. Each cell gives the runs solved, out of the runs made:

| Hidden machine | DeepSeek v4 flash | Claude Opus 5.5 |
|---|---|---|
| 3 states | 3 of 3 | 3 of 3 |
| 4 states | 4 of 7 | 6 of 6 |
| 6 states | 1 of 1 | not run |
| 8 states | 1 of 1 | not run |

- On the 4-state machine, DeepSeek solved 1 of its first 4 runs. In the last 3 it was told after each step
  how many questions it had left, and it solved all 3.
- With so few runs, these are examples too, and not rates.

---

## Measure 3: does it remember?

`compare/` plays short stories against the agent. Each story is three or more separate runs of the
program. An early run gives a fact, and a later run asks for it.

| Kind of fact | Example question |
|---|---|
| Stated by the user | What is my dentist's name? |
| Seen only in a tool result | How many widgets were in stock when you checked earlier? |
| Later corrected | Which colour should the poster use? |
| Joined from two facts | On which level sits the owner of the roster app? |

There are 30 stories. These four kinds cover 20 of them, five each. The other ten cover a value fetched
twice, a fact never given, and a result the user asked to keep. Part 2 uses all 30.

---

<!-- _class: section -->

# Part 2: the memory

One graph instead of three stores

---

## What the old memory could not do

Before the graph, the agent could keep the past in three places. They are called **the old stores**
from here on:

- **Memory store:** one-sentence facts, saved only when the model chose to save them.
- **Knowledge base:** longer entries, also written only by choice.
- **Conversation:** the messages of one session. The oldest were cut when it grew too long.

Three faults followed:

- A fact the model did not think to save was gone in the next session.
- Two stores could disagree. In one test the knowledge base held the new colour and the memory store
  the old one.
- Nothing linked a result to the question that led to it.

---

## The design, in six points

The design was set out on 21 December. The second half of point 3 was added on 25 December:

1. One single memory, and it is a graph.
2. No sessions. Every conversation is in the same memory.
3. Everything is a node: reasoning, tool call, tool result. What the user types is a tool result too.
4. Edges mean relatedness, and recalling a memory strengthens its edges.
5. Every node has a description that can be searched. Try it first without embeddings.
6. The context is filled with the memory that matters now.

A **node** is one recorded item and an **edge** is a link between two. **Embeddings** turn text into
numbers so that a search can match meaning. This design matches words only.

Every step is a node by default. **Only the 25 December part of point 3 is off by default.** The option
`--segment group` switches it on. The default, `--segment input`, records what the user types as a
separate kind of node, `input`.

---

## Nodes: every step is kept

| Node kind | What it holds |
|---|---|
| `reasoning` | What the model wrote before asking for a tool |
| `tool_call` | The tool and its arguments |
| `tool_result` | What the tool returned, in full. With `--segment group`, also what the user typed |
| `reply` | The final answer of the turn |
| `note` | Something the model chose to record |
| `input` | What the user typed, with the default `--segment input` only |

Each node also has a **node description**, which is the text that search reads. Up to 1,000
characters, the node is its own description. For anything longer, the agent's own model writes one
at the end of the turn, before the reply is shown.

---

## Edges: why each step is there

| Edge kind | With `--segment input`, the default | With `--segment group` |
|---|---|---|
| `follows` | Each node to the one written just before it | The same |
| `triggered_by` | A tool call to the input and the reasoning that led to it, or a note to its input | A new step, unless it is a result, to the results just received. A tool call also to its reasoning |
| `result_of` | A result to its call, a reply to its input, a note to the call that wrote it | The same, but a reply goes to the result that holds the user's words |
| `related` | A new input to its 3 best keyword matches among earlier inputs | A result or a note to at most 3 earlier ones on the same topic |
| `recalled` | An input to each older node that search brought back for it | The same, from the node that caused the search |
| `revises` | A corrected note to the old one, which is then hidden | The same |

Every edge has a **weight**, and time never changes it. The next two slides show how it is set and used.

---

## A connection stays, and a long gap makes `follows` weaker

**No edge fades with age.** An edge gets its weight when it is written, and nothing in the agent changes
it today. A `follows` edge says only that one step came right after another, which means less after a day
than after a minute. So its weight comes from the **time between the two steps**:

| Time between the two steps | Weight of `follows` |
|---|---|
| None | 1 |
| 1 minute | 0.98 |
| 1 hour | 0.50 |
| 1 day | 0.18 |
| 30 days | 0.10 |

- The formula is 1 / (1 + log2(1 + gap / 1 hour)). It never reaches 0, so a long gap does not cut the link.
- The 1-hour scale is a guess. No test has measured it.
- The store has a way to strengthen an edge: writing the same edge again would add to its weight and give
  it the later time.

---

## How edges are chosen

The weights are read when the agent fills the context. Keyword search gives each node it finds a score.
The agent then follows edges from those nodes to others.

1. From each node it follows at most 5 edges, the ones with the highest weight.
2. **Among edges of similar weight, the newer one goes first.** Similar means within about 10%.
3. The node at the other end gets a share of the score: weight / (1 + weight).
4. Nodes go into the context in order of score, until the budget is full.

| Edge from a node that scored 10 | Share | Score passed on |
|---|---|---|
| `related`, weight 1 | 1 / 2 | 5 |
| `follows`, steps 1 day apart, weight 0.18 | 0.18 / 1.18 | 1.5 |

No edge is ever deleted. Splitting the graph into groups uses the stored weights, and leaves out `follows` and `recalled`.

---

## Writing: what one turn adds

```mermaid
%%{init: {"themeVariables": {"fontSize": "26px"}}}%%
flowchart RL
  I["input<br/>How many widgets are in stock?"]
  C["tool_call<br/>GET /inventory/widgets"] -->|triggered_by| I
  T["tool_result<br/>in_stock: 4183"] -->|result_of| C
  P["reply<br/>4,183 widgets"] -->|result_of| I
  I -->|related| O["an earlier input<br/>about widgets"]
  I -->|recalled| N["an older note"]
```

- Steps are saved as the turn runs, not at the end. With a memory file, a crash loses at most the
  tool results that were waiting to be written.
- Nobody decides what is worth keeping.
- The picture shows the default, `--segment input`. With `--segment group` the user's words are a
  `tool_result`, not an `input`.
- The `follows` edges are left out of the picture. They join all the nodes in time order.

---

## Reading: how the context is filled

```mermaid
%%{init: {"themeVariables": {"fontSize": "26px"}}}%%
flowchart LR
  Q["The user's<br/>new message"] --> S["Keyword search:<br/>10 best nodes"]
  S --> X["Follow the strongest<br/>edges, 2 steps out"]
  X --> B["Add best first,<br/>up to the budget"]
  N["Newest nodes,<br/>up to a quarter"] --> B
  B --> M["Text the<br/>model sees"]
```

- The budget is 100,000 characters by default.
- The newest nodes keep "what did I just say" working without sessions.
- The model sees node descriptions, never a long original. It reads the original with `memory_get`.

---

## What was built, in three days

| What it added | Merged |
|---|---|
| The graph store: nodes, edges, search, edge weights | 21 Dec |
| Recording every step of a turn | 21 Dec |
| Filling the context from the graph | 21 Dec |
| Node descriptions written by the model | 21 Dec |
| The three memory tools | 21 Dec |
| Import of files from the old stores | 21 Dec |
| The old stores deleted. The graph is the only memory | 23 Dec |

The first comparison with the old stores ran on 22 December, before they were deleted.

---

## The first comparison

**LongMemEval** is a public benchmark for memory. It gives long chats, then asks about them.

The model was DeepSeek v4 pro, and the stories were graded by hand.

| Test | Old stores | Graph memory |
|---|---|---|
| 12 LongMemEval questions, 8 chats each | 9 of 12 | 10 of 12 |
| The 30 stories, first pass | 21 of 30 | 30 of 30 |
| The 30 stories, second pass | 20 of 30 | 30 of 30 |

- LongMemEval is the only set here from outside the project. **9 against 10 is too close to call.**
- The stories separate the two clearly, but they favour the graph. Ten of them test facts that the old
  stores tend not to save.
- On Claude Opus 5.6 the same stories gave 26 and 28 for the old stores, and 30 both times for the
  graph.

---

## The long-history test

In the first tests of the 30 stories, every history fitted whole in the context. So a harder test was
built:

- One long history: the facts of all 30 stories, mixed with 110 unrelated messages.
- 524 nodes at the end, and no fact among the newest nodes. Search had to find it.
- 60 questions: each of the 30 facts asked two ways.

**Plain** questions share words with the fact. **Reworded** questions mostly do not:

| Plain | Reworded |
|---|---|
| What is my dentist's name? | Who looks after my teeth? |
| On which level sits the owner of the roster app? | I need to walk over to whoever looks after the shift-planning software. Which floor do I go to? |

---

## Graph memory against the old stores

DeepSeek v4 pro on the long history, graded by hand:

| Questions | Old stores | Graph memory |
|---|---|---|
| Plain | 22 of 30 | 30 of 30 |
| Reworded | 17 of 30 | 26 of 30 |

- **The graph wins by saving, not by finding.** Eight of the old stores' misses in each row are facts
  they never saved.
- **All four graph misses are search misses.** The fact was stored, and no search brought it back.
  In two of the four, the model never searched for itself.
- The old stores matched meaning as well as words. They found three facts the graph missed.

---

## The improvement: group descriptions

The graph can be split into parts, each with a short description, so that the agent need not recall every
detail.

1. Once 50 nodes are new, the graph is split into **groups** of closely linked nodes.
2. The agent's model writes each group a **group description** of about 300 characters.
3. The context lists the group descriptions first, in up to a quarter of the budget.
4. The model opens a group with `memory_get` when it needs the detail.

A group description is **an index, not a replacement**. The model is told to write "the code of the
user's locker" and leave the code out. It stands in for its nodes when the message does not match
them, and that is what saves text. The program calls it a `summary`.

---

## Group descriptions on DeepSeek

The same 60 questions, on a freshly rebuilt graph, with and without group descriptions:

| | Without | With |
|---|---|---|
| Plain, right answers | 30 of 30 | 30 of 30 |
| Reworded, right answers | 22 of 27 | 26 of 27 |
| Plain, input tokens per question | 12,412 | 11,045 |
| Reworded, input tokens per question | 33,148 | 28,570 |
| Reworded, median seconds | 10.5 | 36.4 |

- A **token** is a piece of a word, and the unit that models charge by. The figures are averages.
- The spending limit stopped the test three reworded questions early, so 27 are compared.
- Two of the gained answers look firm. The other two may be luck.

---

## Group descriptions on Claude Opus 5.6

| | Without | With |
|---|---|---|
| Plain, right answers | 30 of 30 | 30 of 30 |
| Reworded, right answers | 30 of 30 | 30 of 30 |
| Plain, input tokens per question | 16,123 | 14,396 |
| Reworded, input tokens per question | 29,227 | 26,472 |

- **This test cannot show a gain in right answers.** Opus was already perfect without the group
  descriptions.
- The 11% saving on plain questions is steady. The 9% on reworded ones could be chance.
- Opus did use them. On reworded questions it called `memory_get` in 23 of 30, against 2 of 30
  without.

Group descriptions have been on by default since 23 December.

---

## Why the turn had to change

With the default, `--segment input`, every user message starts a new turn. The turn does three jobs:

| Job of the turn | What is wrong with it |
|---|---|
| Edges point at it. Every tool call and the reply link to the turn's input | Each input becomes a **hub**, a node that many edges point at |
| It fills the context again, and drops the messages of the turn before | This happens even when the message is "Yes, do it" |
| Its end is when missing node and group descriptions are written | In a long turn, none is written until the end |

Two changes were designed on 25 December:

1. Record what the user types like any other tool result.
2. Let the groups in the graph decide where one piece of work ends.

Both are built, and **both are off by default.** The next four slides show how the agent works with them
on.

---

## Change 1: the user's words are a tool result

A **user line** is one line that the user typed. With the change on, it is recorded as the result of a
tool named `ask_user`.

- **A node still says which tool produced it.** The user's words are instructions, and a fetched page is
  only data. The context labels them `[12 user]` and `[13 result rest_api_call]`.
- **Nodes point at what the model had just received,** and no longer all at one input.
- **A reply keeps a direct edge to the user line it answers.** Without it, a long chain of tool calls
  would put the answer too far from its question for recall.
- **Results and notes get `related` edges too,** to at most 3 earlier ones that share at least three
  topic words with them. Before, only inputs did.
- **The model can call `ask_user` itself,** to ask a question in the middle of its work.

---

## Change 2: groups decide where work ends

```mermaid
%%{init: {"themeVariables": {"fontSize": "26px"}}}%%
flowchart LR
  N["A new node<br/>is recorded"] --> G["It joins the group<br/>its edges favour most"]
  G --> Q{"Same group<br/>as before?"}
  Q -->|yes| S["The conversation<br/>goes on"]
  Q -->|no| B["Boundary"]
```

- The **current group** is the group of the newest node.
- A **boundary** is the moment the current group changes. The conversation then starts again, as it did
  at each new turn.
- A new user line that shares no topic with older nodes starts a new group. A short line such as "Yes, do
  it" stays where it is.
- After every reply the whole graph is split into groups again. This split overrules the group that a
  node was first given. It needs no model call, and it is never a boundary itself.

---

## What happens at a boundary

1. The agent's model writes any missing node descriptions.
2. It writes the group description of the group it just left. This is skipped if the group has fewer
   than 4 nodes or has not changed.
3. The context is filled again, by a search with the words of the node that moved the work.
4. A new conversation with the model starts. It holds the context, then the new user line or tool
   results in full.

If a tool result caused the boundary, the user line being worked on is also shown in full.

The context is also filled again when the conversation grows past half the context budget, so that long
work in one group cannot grow without limit.

Descriptions are still written after a reply as well. Group descriptions are written in rounds, and a
round begins once 50 nodes are new.

---

## What changes for the user

One option switches both changes on. **`--segment input` is the default,** and `--segment group` is
the new design.

| | `--segment input` | `--segment group` |
|---|---|---|
| "Yes, do it" | Starts again from memory | The conversation goes on |
| A question on another topic | Starts again from memory | Usually a boundary: starts again from memory |
| A tool result that moves the work to another group | The conversation goes on | Boundary: starts again from memory |
| The graph is split into groups | Once 50 nodes are new | After every reply |
| The model can ask in the middle of its work | No | Yes, with `ask_user` |

---

## The new design on three models

Right answers on the 30 reworded questions, each asked up to three times:

| Model | Questions per run of the program | `--segment input` | `--segment group` |
|---|---|---|---|
| Neutrino-2 | 1 | 85 of 90, on older code | 76 of 90 |
| Neutrino-2 | 10 | 78 of 90 | 81 of 90 |
| Haiku 5.5 | 1 | 87 of 90 | 86 of 90 |
| Haiku 5.5 | 10 | 86 of 90 | 81 of 90 |
| DeepSeek v4 pro | 1 | 58 of 60 | 55 of 60 |
| DeepSeek v4 pro | 10 | 30 of 30 | 29 of 30 |

- **`group` would become the default only if it lost no more than 3 in 90 on every row.** It lost more, so
  `input` stays.
- Most of these gaps are small enough to be chance.
- Neutrino-2 ran on a home GPU. DeepSeek is incomplete, because three passes did not fit in $5.
- Each `group` row also had its own graph and new group descriptions, so the setting is not measured
  alone.

---

## What the replies showed

- **The wording of a group description matters.** For `input`, DeepSeek had written the poster's colour
  into one, against the rule to leave values out. For `group` it kept the rule and wrote only that a
  colour was chosen. Asked which ink to load for the "placard", it gave the colour in 2 of 3 replies with
  `input`, and in none of 3 with `group`.
- **Haiku became more careful.** A **hedged** reply finds the right value and will not say that it
  applies. For example, it quotes the staging port but will not use it for "pre-production". Haiku
  hedged 11 of 180 replies with `group`, and none of 180 with `input`. Hedged replies count as not
  right.
- **Filling the context again can lose a search result.** The result came back as a description that
  left out the name it had found. That cost one Haiku answer.

---

## The setting apart from the graph

One more Haiku run used `--segment input` on the graph that `group` had used. The **old graph** has 25
groups. The **new graph** holds the same history in 37 groups, with new group descriptions. Right
answers of 90:

| Questions per run of the program | `input`, old graph | `input`, new graph | `group`, new graph |
|---|---|---|---|
| 1 | 87 | 85 | 86 |
| 10 | 86 | 84 | 81 |

- **The hedging came with the new graph.** It gave 11 hedged replies of 180 with either setting.
- **So did the one clear gain.** "Who should I phone if production breaks tonight?" went from 1 right of
  6 to 6 of 6.
- **The setting itself shows no firm cost.** It scored 1 more and 3 fewer, both within chance.

**`--segment input` stays the default.** The test cannot say whether the 37 groups or their new
descriptions caused the hedging.

---

## What the tests cost

| Test | Model | Cost |
|---|---|---|
| 12 LongMemEval questions, both memories | DeepSeek v4 pro | $2.51 |
| First 20 stories, both memories | DeepSeek v4 pro | $0.51 |
| All 30 stories twice, both memories | DeepSeek v4 pro | $2.79 |
| All 30 stories twice, both memories | Opus 5.6 | $10.36 |
| Long history, both memories | DeepSeek v4 pro | $2.14 |
| Group descriptions, with and without | DeepSeek v4 pro | $2.96 |
| Group descriptions, with and without | Opus 5.6 | $9.88 |
| New design, `input` and `group` | DeepSeek v4 pro | $4.06 |
| New design, then `input` on the new graph | Haiku 5.5 | $0.97 and $0.39 |

The total is about $37. The first five DeepSeek rows were billed, and the rest use list prices. Some
trial runs, restarts and an earlier Haiku test are left out. Neutrino-2 cost nothing.

---

## Known limits of the memory

- **Each long-history question ran once per setup** on DeepSeek and Opus, before the new design. Small
  differences may be chance.
- **The builder also wrote the test.** The AI agent that built this memory also wrote the 30 stories
  and the rewordings.
- **The long history is not very long:** 126,801 characters against a budget of 100,000. Ten times
  longer is untested.
- **Recall does not strengthen anything yet.** With either setting, `recalled` edges start from a node
  just recorded, so they are always new. Point 4 of the design is only half met.
- **The end of a turn can be slow.** The reply waits for up to four extra model calls, each allowed 120
  seconds. With `--segment group`, each boundary can add up to three more.
- **Some group descriptions name people who are answers,** against their own rule.

---

## Known limits of `--segment group`

- **It misjudges some user lines.** On whether a line stays in its group, it was right for 126 of 156
  lines of a chat history and 23 of 27 of a working session. Most mistakes were lines that stayed when
  the topic had changed.
- **Two causes are not separated.** The 37 groups and their new descriptions changed together in every
  test.
- **The tests do not reward a conversation that goes on.** Their questions are about unrelated things,
  and going on from one line to the next is the point of the new design.
- **A small graph has too many boundaries.** With only a few nodes, each user line and its reply form a
  group, so almost every line is a boundary.
- **`ask_user` takes the next line typed.** A script that feeds its questions to the program can lose one
  of them as an answer.
- **An answer to `ask_user` is tied to its question.** If the answer changes the topic, the work stays in
  the old group until the next split.

---

## What is not built

- **Search by meaning.** It could match "teeth" to "dentist". The code that fetches embeddings exists,
  but the agent does not use it. It is not planned.
- **Harder memory questions.** Opus is at 60 of 60, so another Opus comparison needs a new set first.
- **Direct use of paid services.** The client cannot take an API key or leave out `temperature`.
- **A stable library.** The interfaces are current and may still change.
- **New scores on the sealed tasks.** The June scores are from an older version of the agent.
