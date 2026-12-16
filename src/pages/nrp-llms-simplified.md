---
layout: ../layouts/MarkdownLayout.astro
title: NRP LLMs, Simplified
---

# A Simplified Guide to Free (!) LLM Access on the National Research Platform

**TL;DR:** US instructors can get API keys for strong open-weight models like DeepSeek, GLM, and
Qwen through the [National Research Platform (NRP)](https://nrp.ai) for free, which lets you use coding agents yourself or give your entire class access to coding agents.

_Last updated December 2026._

## Backstory

At the time of writing (Dec 2026), AI coding agents like Claude Code and Codex have already taken
over software development. As a computing instructor, you might have considered teaching students to
work with coding agents. However, unlike free chatbots like ChatGPT, students can't use these tools
without a paid subscription. You've also probably heard of open-weight models like DeepSeek and
Qwen, which are pretty good: by some measures, [less than 6 months behind commercial
models](https://artificialanalysis.ai/models/open-source). But these models are large, so they come
with expensive hardware requirements to run locally.

To solve this problem, the National Research Platform (NRP) hosts open-weight models for research
and education at no cost to instructors. The NRP is run by the San Diego Supercomputer Center
currently directed by Frank Wuerthwein. I've spoken to Frank about the NRP's goals a few times over
the past year, and from what I understand, the premise of this endeavor is to show that hosting
costs can be reduced substantially by centralizing infrastructure. For example, 100 instructors
could in theory buy their own hardware and deploy serving infrastructure to get their students LLM
access, but those same instructors could probably be supported equally well by a single full-time
sysadmin running a cluster of GPUs. Frank has told me that his goal is to get 1 million instructors
using the NRP's LLMs as soon as possible in order to start taking advantage of economies of scale,
so feel free to tell your colleagues about this resource too.

## What have I done with the NRP?

Here are a few use cases from my own experience working with the NRP:

- Getting a coding agent (in my case, Pi) to use GLM and DeepSeek for software development on a
  nontrivial project with 100k lines of code.
- Using Qwen to label qualitative data.
- Deploying a AI tutor chatbot for a introductory data science course at UC San Diego with 600
  students a year, which has enabled my research group to do research on how novice programmers use
  LLMs (we've collected over 100k student messages).

Since the NRP can also provide each student with their own API key, in the near future I'm going to
try giving my entire data visualization class access to coding agents using NRP LLMs, which I'm
hoping will reduce the gap between students who can afford the more expensive coding agent
subscriptions and those who can't.

## Limitations

- The NRP has [fair-use policies](https://nrp.ai/documentation/userdocs/ai/llm-managed/fair-use/)
  which I recommend reading, which include output token per minute limits and per-user concurrency
  limits depending on the model.
- Depending on the task, open-weight models aren't as good as frontier models. For instruction this
  might actually be a feature if, for example, you want students to critique coding agent outputs.
- The NRP models are generally slower than commercial models for similar tasks, so you'll likely
  want to play around with model sizes and reasoning levels until you get something that works for
  your use case.

## Getting Started

With all of that out of the way, let's get set up with the NRP. I'll walk you through the steps
needed to set up OpenCode (a popular open-source coding agent) using DeepSeek, which I use often for
software development. Note that the NRP also has [set up
instructions](https://nrp.ai/documentation/userdocs/start/getting-started/) which are useful to read
over. However, the instructions are more complicated than you likely care about since they also set
up Kubernetes access (which was the primary use case for the NRP before they started hosting LLMs).
So these instructions will go over the minimal steps needed to set up LLM access.

**TODO: content below this line is a work-in-progress**

You can safely skip everything in the NRP docs about `kubectl`, `kubelogin`,
pods, deployments, GPUs, storage, and JupyterHub.

## Step 1: Get an account and an LLM-enabled namespace

On the NRP, people are organized into **namespaces**, which work like groups.
To create API keys, you need to belong to a namespace that has LLM access turned
on. As an instructor, you'll create your own namespace, which also lets you
invite your students later.

1. Go to [nrp.ai](https://nrp.ai) and click **Log In** in the top right. Pick
   your institution from the list. (If it isn't listed, you can use Google,
   Microsoft, or GitHub.) Your NRP account is created the first time you log
   in.
2. While logged in, fill out the
   [namespace request form](https://get-started.nrp-nautilus.io). Choose the
   option for **hosted LLM access**. Namespace names can only use lowercase
   letters, numbers, and dashes, like `ucsd-dsc10`.
3. Wait for approval. <!-- TODO: typical turnaround time? -->

<!-- TODO: screenshot of the namespace form with the LLM option highlighted. -->

If you already have an NRP namespace without LLM access, ask in the
[NRP support chat](https://element.nrp-nautilus.io/) to turn it on.

## Step 2: Create an API key

1. Go to the [LLM API Keys page](https://nrp.ai/llmtoken/) (also under **My
   account** in the site menu).
2. Create a key and copy it.
3. Save it as an environment variable. Add this line to your `~/.zshrc` or
   `~/.bashrc`:

   ```sh
   export NRP_API_KEY="paste-your-key-here"
   ```

<!-- TODO: screenshot of the key page. Does the key expire? -->

## Step 3: Check that it works

Before setting up any tools, make sure your key works. Open a new terminal and
run:

```sh
curl -H "Authorization: Bearer $NRP_API_KEY" \
  https://ellm.nrp-nautilus.io/v1/models
```

You should see a JSON list of model names. If you get an authentication error,
double-check that your key is set (`echo $NRP_API_KEY`) and that your namespace
has LLM access.

Then, try asking a model a question:

```sh
curl https://ellm.nrp-nautilus.io/v1/chat/completions \
  -H "Authorization: Bearer $NRP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4-flash",
    "messages": [{"role": "user", "content": "Write a haiku about recursion."}]
  }'
```

I recommend doing this step before configuring a coding agent. When the key or
URL is wrong, agents tend to fail with confusing error messages, and it helps
to know that the basics work first.

## Step 4: Hook up a coding agent

Here's everything you need from the NRP to configure any tool:

| Setting                       | Value                                    |
| ----------------------------- | ---------------------------------------- |
| OpenAI-compatible base URL    | `https://ellm.nrp-nautilus.io/v1`        |
| Anthropic-compatible base URL | `https://ellm.nrp-nautilus.io/anthropic` |
| API key                       | your key from Step 2                     |
| Recommended model             | `deepseek-v4-flash`                      |

### Recommended: OpenCode

[OpenCode](https://opencode.ai) is an open-source coding agent that works well
with open-weight models, so it's the setup I recommend starting with.

1. [Install OpenCode](https://opencode.ai/docs/).
2. Create `~/.config/opencode/opencode.jsonc` with:

   ```jsonc
   {
     "$schema": "https://opencode.ai/config.json",
     "provider": {
       "nrp": {
         "npm": "@ai-sdk/openai-compatible",
         "name": "NRP",
         "options": {
           "baseURL": "https://ellm.nrp-nautilus.io/v1",
           "apiKey": "{env:NRP_API_KEY}",
         },
         "models": {
           "deepseek-v4-flash": {
             "name": "DeepSeek V4 Flash",
             "limit": { "context": 1048576, "output": 65536 },
           },
           "qwen3-small": {
             "name": "Qwen3 Small",
             "limit": { "context": 262144, "output": 32768 },
           },
         },
       },
     },
     "model": "nrp/deepseek-v4-flash",
     "small_model": "nrp/qwen3-small",
   }
   ```

   <!-- TODO: verify against the NRP's OpenCode config:
   https://nrp.ai/documentation/userdocs/ai/llm-managed/client-configs/ -->

3. Run `opencode` in a project folder and ask it to do something.

### Claude Code

Claude Code also works, through the NRP's Anthropic-compatible endpoint. Add
this to `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://ellm.nrp-nautilus.io/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "paste-your-key-here",
    "ANTHROPIC_MODEL": "deepseek-v4-flash",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-flash",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-flash",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-v4-flash",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1048576",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "ENABLE_TOOL_SEARCH": "false"
  }
}
```

A few caveats:

- **Auto mode doesn't work well.** Claude Code's auto mode relies on a
  permission check that doesn't behave reliably with open-weight models. Stick
  with the default mode, where Claude Code asks before running commands.
- **No web search.** Claude Code's built-in web search tool isn't available on
  the NRP.
- Claude Code is tuned for Anthropic's own models, so expect it to feel a bit
  rougher than OpenCode with open-weight models.

<!-- TODO: more detail on the auto mode issue? -->

### Python

The NRP works with the standard `openai` package:

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["NRP_API_KEY"],
    base_url="https://ellm.nrp-nautilus.io/v1",
)

response = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": "Explain Big-O notation in one paragraph."}],
)
print(response.choices[0].message.content)
```

### Other tools

The NRP's [client configuration page](https://nrp.ai/documentation/userdocs/ai/llm-managed/client-configs/)
has setups for VS Code, Crush, GitHub Copilot CLI, Kimi Code, and others. For
a browser-based chat, the NRP hosts an
[Open WebUI instance](https://openwebui.nrp-nautilus.io) that needs no setup.

## Choosing a model

The NRP's lineup changes over time, so check the
[current model list](https://nrp.ai/documentation/userdocs/ai/llm-managed/models/)
before you commit to one for a course. As of this writing:

| Model               | Good for                                        | Parallel requests per person |
| ------------------- | ----------------------------------------------- | ---------------------------- |
| `deepseek-v4-flash` | Coding agents. My default.                      | 16                           |
| `glm-5`             | The strongest coding model, but heavily limited | 2                            |
| `qwen3`             | General use, images and video as input          | 16                           |
| `gpt-oss`           | Reproducibility; a long-term-support candidate  | 16                           |

I default to `deepseek-v4-flash` because it's strong at coding _and_ allows
plenty of parallel requests, which matters for agents that run subagents.
`glm-5` scores higher on coding benchmarks, but only allows 2 requests at a
time.

Some models, including `deepseek-v4-flash` and `glm-5`, are marked as
"evaluating" by the NRP, which means they could be swapped out. If you need a
model to stay the same for a whole term, ask in the support chat.

## Using the NRP with your students

Once your own setup works, getting your students set up is quick. The NRP has
**training join links**: you create a link, share it with your class, and every
student who clicks it gets their own API key. Students don't need to fill out
any forms, and their access ends automatically when your course does.

### Create a join link

1. Go to [nrp.ai/namespaces](https://nrp.ai/namespaces) and select your
   namespace.
2. Open the **Join links** tab.
3. Under **Training join links**, fill in:
   - A name for the training, like `DSC 10 Fall 2026`.
   - The maximum number of students.
   - When the link stops accepting new students.
   - When access ends. This can be at most 90 days away.
   - Check **Also give each attendee an LLM API key**. (Without this, students
     join your namespace but don't get keys.)
4. Click **Create join link** and copy the link from the table.

<!-- TODO: screenshot of the join link form. -->
<!-- TODO: what to do for courses longer than 90 days, like semesters? -->

### What students do

1. Click the join link.
2. Log in with their university account. This creates their NRP account and
   adds them to your namespace.
3. Copy the API key and base URL shown on the page.

If a student loses their key, they can open the link again to get a new one.
This doesn't use up another seat.

### When the course ends

At the end date, students are removed from your namespace and their keys are
revoked automatically. You'll get an email summary. If you need to cut off
access early, click **End now** on the join link. To stop new sign-ups without
affecting students who already joined, click **Revoke**.

### Tips for your class

- **Give students a starter config.** Hand out the OpenCode config file above,
  or a notebook with the Python snippet already filled in, so students only
  need to paste in their key.
- **Explain the parallel request limit.** Each student's key has its own limit,
  so one student's heavy usage won't slow down their classmates. But a student
  who launches many agents at once will start seeing errors.
- **Have a backup plan for high-stakes moments.** The NRP is research
  infrastructure, not a commercial service with uptime guarantees. Don't make
  an exam depend on it. You can check the current status on the
  [LLM status page](https://nrp.ai/llm-status).

<!-- TODO: a day-one handout for students. -->

## Limits and fine print

- **Parallel requests.** Each person can run a fixed number of requests at the
  same time, depending on the model (see the table above). On top of that,
  each key can generate up to 48,000 output tokens per minute per model. When
  you go over either limit, you get an HTTP 429 error. Wait and try again.
- **Very long prompts.** A request that uses more than 35% of a model's context
  window counts against a stricter limit of one at a time.
- **Don't set `max_tokens` unless you need to.** If your tool requires it, set
  it to about a quarter of the model's context window. Setting it to the full
  context length causes errors.
- **Privacy.** By default, the NRP's prompt cache is shared across users. For
  sensitive work, use the `cache_salt` option described on the
  [API access page](https://nrp.ai/documentation/userdocs/ai/llm-managed/api-access/).
  Either way, don't send student records or other protected data.
- **Acceptable use.** The NRP is for non-profit, non-commercial use. All use is
  covered by the [Acceptable Use Policy](https://nrp.ai/NRP-AUP.pdf).

Full details are on the NRP's
[fair use page](https://nrp.ai/documentation/userdocs/ai/llm-managed/fair-use/).

## Troubleshooting

**`401` or authentication errors.** Make sure `NRP_API_KEY` is set in the
terminal you're using. Run `echo $NRP_API_KEY` to check. If you just added it
to your shell config, open a new terminal.

**`429` errors.** You've hit the parallel request limit. Run fewer agents or
subagents at once, or switch to a model with a higher limit.

**`400` errors mentioning reasoning or effort.** Models accept different
reasoning effort levels. For example, `deepseek-v4-flash` accepts `low`, `high`,
and `max`, but rejects `medium`. Change the effort level in your tool's
settings.

**The model doesn't exist.** The model lineup changes over time. Run the
`curl` command from Step 3 to see which models are available now.

<!-- TODO: add problems as I and others run into them. -->

## Getting help

- [NRP support chat](https://element.nrp-nautilus.io/) on Matrix. There's also
  an AI/ML channel for questions about the hosted models.
- [NRP office hours](https://nrp.ai/contact/) over Zoom.
- [Teaching with the NRP](https://nrp.ai/education), the NRP's own page for
  instructors.
- [The full LLM documentation](https://nrp.ai/documentation/userdocs/ai/llm-managed/),
  once you outgrow this guide.

<!-- TODO: how to contact me with feedback on this guide. -->
