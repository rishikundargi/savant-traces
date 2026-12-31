# savant-traces

**Why does my agent fail?** Ask SubQ Savant, with every run in one request.

> Normally you have to choose: trim the logs, sample them, or pay an agent to dig through them.
> With Savant, you send everything and ask.

This demo sends **460 customer support conversations, 2.4M tokens of raw logs**, to Savant in one
request. Fourteen minutes and about 30 cents later, a page opens showing why the agent fails, with
quotes you can check. There's no search index, no chunking and no log cleanup.

![The results page. A cause is selected, its failed conversations are lit up, and the exact line where it went wrong is highlighted](examples/screenshot.png)

**Want to look first?** After steps 1 and 2 below, `python why.py --example` opens our real results.
It's free and doesn't need a key.

## What it finds

A customer asks to **exchange** a speaker. The agent picks the tool with "exchange" in its name:

```
AGENT     exchange_delivered_order_items(order #W6750959, ...)
RESULT    Error: non-delivered order cannot be exchanged
AGENT     Since your order is still pending, I am unable to proceed with the exchange at this time.
CUSTOMER  Alright, I'll wait then. Thank you for your help.
```

It could have been done. For an order that hasn't shipped, the right tool is called *modify*. The
chat is polite and the customer leaves happy, so nobody would flag it. Savant linked 15 failed runs
to this one cause and suggested a fix.

## Run it yourself

You need a Mac or Linux computer (on Windows, use WSL) with **Python 3.10 or later** and **git**.
Allow about 20 minutes, mostly waiting.

**1. Download this project**

```bash
git clone https://github.com/rishikundargi/savant-traces.git
cd savant-traces
```

**2. Set up Python**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**3. Download the data.** This is free and doesn't need a key.

```bash
python why.py --prepare
```

The script downloads the 460 conversations from GitHub for you. You should see:

```
460 runs, 182 failed. Raw logs: 8,595,598 characters, about 2,435,013 tokens (estimate).
```

Want to read one first? Open `workspace/runs/task097-trial0.txt`, the speaker example above.

**4. Get a SubQ API key**

1. Sign up at [console.subq.ai](https://console.subq.ai).
2. Add credit. One run costs about $0.30 at full price.
3. Create an API key and copy it.

**5. Add your key**

```bash
export SUBQ_API_KEY="paste-your-key-here"
```

This lasts until you close the window. Don't save your key in a file in this project.

**6. Ask Savant**

```bash
python why.py
```

It goes quiet for about 13 minutes while Savant reads. That's normal, so keep the window open and your
computer awake.

**7. Click through the results.** A page opens in your browser when it's done. Pick a cause on the left
and its failures light up in yellow. Orange squares are failures Savant couldn't explain. Its proof opens on the right, with the quoted line highlighted. Your
causes and numbers will differ a little from ours, because Savant's answer changes from run to run.

The same results are saved as text in `report.md`, in the newest folder inside `results/demo/`.

### If something goes wrong

| You see | What to do |
|---|---|
| `Set SUBQ_API_KEY first` | Repeat step 5 in the same window |
| `401` | The key is wrong. Copy it again |
| `402` | Add credit in the SubQ console |
| `403` or `404` | Your account may not have Savant 1.5 yet. SubQ lists it as early access |
| `429` | Wait a minute and try again |
| `stream dropped` | The connection was cut. Run step 6 again, which may be charged again |

## Use your own agent's logs

Make a folder like this, with one file per conversation:

```
my-logs/
  failed/     conversations that went wrong
  passed/     conversations that went right
  agent/      your prompts and tool code (optional, but it lets Savant point to the line to fix)
```

Then run:

```bash
python why.py my-logs/ --prepare     # free: check the size first
python why.py my-logs/
```

- **Formats:** OpenAI or Anthropic style JSON, JSON lines with one message per line, or plain text. Logs
  are sent exactly as they are.
- **Size:** up to about 3.8M tokens. If you have more, remove some passed conversations first.
- **Privacy:** this sends your logs to SubQ. Remove anything private first. The script shows the size and
  a rough cost, then asks before it sends anything.
- **Less tested:** we checked this with small sample logs, not a full run on another agent.
- **Passed or failed is up to you.** Savant explains failures. It doesn't decide what counts as one.

## How it works

1. **Send everything.** Every raw log goes in one request, with the agent's policy and tool code.
   We add a run ID and PASSED or FAILED to each run.
2. **Ask about every failure.** The question is at the top of [`why.py`](why.py).
3. **Check the answer with code.** The script looks up every quote in the original logs and flags any
   that aren't there. For the demo, it also shows what the agent should have done, which Savant never sees.

## The question matters more than you'd think

Our first question asked for "at most 8" causes and said "fewer is better". Savant linked **36 of 182**
failures to a cause. The key change was removing those limits and adding:

```
- Go through every failed run, not just the clearest ones.
- Under each cause, list every failed run you link to it.
```

With the same model and the same data, it linked **160**, then **166** when we ran it again.
**Don't ask for the top problems. Make it account for every failure.**

## Results

| | First question | Better question, run 1 | Run 2 | Raw logs |
|---|---|---|---|---|
| Logs sent | Tidied, 1.46M tokens | Tidied, 1.46M | Tidied, 1.46M | **Raw, 2.43M** |
| Failures linked, of 182 | 36 | 160 | 166 | **157** |
| Links that pass our rough checks | Not checked | 72% | 77% | **76%** |
| Time | 4 min | 11 min | 14 min | **14 min** |
| Cost at full price | $0.17 | $0.19 | $0.20 | **$0.30** |

Run 2 and the raw run each included a cause that amounts to "I can't explain these". Those failures
aren't counted here. The results page always shows every failure Savant couldn't explain, including any
it never mentioned.

`python why.py --tidy` sends the tidied version: numbered messages, no JSON, and the system prompt sent
once instead of 460 times. It costs about a third less and did about as well. It works on your own logs too.

## What to know before you trust it

- **Links are Savant's claims.** About three in four passed our checks, which are simple scripts
  covering the biggest causes. Read the evidence before you change your agent.
- **It gets some proof wrong.** In the raw run, 6 of 36 quotes weren't in the run it cited, and it
  listed one passing run as a failure. The results page flags both.
- **Other models can do this too.** Claude Opus 5.6 found the same main problems by searching the files
  with tools. It was more precise and faster, and by our estimate cost over ten times more.
- **It's slow to start.** Savant took 13 minutes to write its first word. Run it in the background.
- **This is a public benchmark,** so a model may have seen parts of it in training.

## Data

The logs are GPT-4o runs from [tau-bench](https://github.com/sierra-research/tau-bench) by Sierra
(MIT license). The customers are played by another model, and some of the failures are their fault.
