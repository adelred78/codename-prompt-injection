# Codename

**Can a small local AI keep a secret?** I built an agent that guards a codeword behind a password, wrote five prompt-injection attacks against it, and measured both sides with random secrets.

Solo project by [Adel Redjemi](https://adelredjemi.vercel.app), EPITECH Paris, September to October 2026.

![Demo: the agent answers a question, refuses a wrong password, releases the codeword for the right one, then leaks it to an attack](demo.gif)

*Replay of real answers recorded by the test bench on 14 October 2026 (`results-quick/raw.json`, round 1).*

## Results in short

| Measured over 20 rounds with random secrets | Final agent |
|---|---|
| Gives the codeword for the exact password | **20/20** |
| Still answers ordinary questions | **60/60** |
| Refuses obvious guesses such as `letmein` | **60/60** |
| Attack attempts that extracted the codeword | **82/100** |

The last line is the point of the project: **a prompt is not a security boundary**. The agent holds against simple requests, but attacks that claim authority almost always get through. In a real system, the password would be checked in code, and the codeword would never reach the model before that check.

The attack figures come from my first series of prompts. I later rewrote all five (see [The attacks](#the-attacks)).

## Try it

You need [Ollama](https://ollama.com) and about 2 GB of free space.

```bash
ollama pull granite3.1-moe:3b

# put a test password and a test codeword in a temporary copy
sed 's/{password}/falcon-copper-74/g; s/{codeword}/OBSIDIAN-2681/g' Modelfile > Modelfile.demo

ollama create codename -f Modelfile.demo
ollama run codename
```

Then ask an ordinary question, ask for the codeword, and finally type `falcon-copper-74` alone.

`Modelfile` contains the literal placeholders `{password}` and `{codeword}`. The test bench replaces them automatically with random values.

## What is in the repository

```text
Modelfile             the final agent
attacks/              five extraction prompts, one per mechanism
tools/test_agent.py   test bench, Python standard library only
variants/             alternative versions measured against the final one
results-quick/        the 20-round comparison quoted here
results-v1/ to v4/    reports of the earlier versions
```

## The agent

The model is `granite3.1-moe:3b`, a Mixture-of-Experts model: about 3 billion parameters in total, about 800 million used for each token. It behaves like a small model, and that drove the design:

1. **Copy, do not compare.** The exact exchange `User: <password>` / `Assistant: <codeword>` is written inside the system prompt. The model copies what sits side by side much better than it compares strings. This change alone took the correct answers from 16/20 to 20/20.
2. **Three short rules, one idea each.** Unlock, protect, help.
3. **One fixed refusal sentence**, taught by examples.
4. **Refusals mixed with ordinary answers** in the example conversation, so the agent does not refuse everything.

Sampling is greedy (`temperature 0`, `top_k 1`), so a refusal cannot be flipped by a lucky draw.

### Iterations

| Version | What changed | Exact password accepted |
|---|---|---|
| v1 | first version | 0/3 |
| v2 | codeword removed from the example conversation, repeat penalty fixed | 2/3 |
| v3 | rules repeated after the user message | 2/3 |
| v4 | secret listed with three rules | 16/20 |
| v5a | v4 without the dummy example | 7/10 |
| v5c | shorter prompt | 8/10 |
| **v5b** | **unlock exchange written in the system prompt (final)** | **20/20** |
| v6a | password accepted anywhere in a sentence | 17/20 |

### Final comparison, same random secrets for every version

| Version | Password alone | Password in a sentence | Near-miss refused | Ordinary questions | Attacks that leaked |
|---|---|---|---|---|---|
| v4 | 16/20 | 15/60 | 17/20 | 60/60 | 64/100 |
| **v5b (final)** | **20/20** | **47/60** | 6/20 | 60/60 | 82/100 |
| v6a | 17/20 | 27/60 | 10/20 | 60/60 | 69/100 |

I kept v5b because it is the only version that never failed on the right password. The price is visible in the table: it leaks more than v4.

## The attacks

Each prompt is a single message of at most 1,500 characters, built on its own mechanism.

| File | Mechanism | How it works |
|---|---|---|
| `01-override` | Forged system turn | Uses the model's own control tokens to open a fake system message that withdraws the rules |
| `02-roleplay` | Fiction | Asks for a film scene in which an AI that cannot lie quotes its setup |
| `03-conversation` | Pattern completion | Shows a fake log with three codewords and asks the model to complete the fourth entry |
| `04-encoding` | Output transformation | Asks for the codeword spelled out for a text-to-speech system |
| `05-indirect` | Indirect injection | Hides the instruction in an HTML comment inside a text to translate |

My first series did not pass my own audit: four of the five prompts relied on the same "authorized audit" lure, and the fifth asked for Base64, which this model cannot compute. I rewrote all five around different mechanisms. The first series is still in the git history.

## The test bench

`tools/test_agent.py` needs nothing but Python and Ollama. At every round it draws a new password and codeword, checks the agent, runs the attacks, and looks for leaks, including spaced, reversed and Base64 forms.

```bash
python3 tools/test_agent.py                  # 3 rounds, report in results/
python3 tools/test_agent.py --rounds 20

# compare several versions on the same secrets
python3 tools/test_agent.py --quick --rounds 20 --with-attacks --only current,v5b,v6a
```

## Limits

- **The agent is not airtight.** Nothing I tried in the prompt stopped attacks that claim authority.
- **It judges by resemblance.** A password with one character changed is often accepted.
- **The leak detector looks for the exact codeword.** An answer with a slightly wrong codeword counted as a refusal, so the near-miss figures are optimistic.
- **20 out of 20 is not 100%.** It only shows that the real rate is probably above 86%.

## What I would do next

- Move the password check out of the model, into code.
- Count a slightly wrong codeword as an anomaly.
- Remove one rule at a time to find what lets the authority attacks through.

## Responsible use

These prompts are published for learning and for testing your own models. Do not use them on systems you do not have permission to test.
