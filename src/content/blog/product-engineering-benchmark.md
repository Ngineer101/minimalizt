---
title: "I gave five AI models the same product engineering task (aka the slop evals)"
pubDate: 2026-07-18
tags: ["AI", "Cloudflare", "TanStack"]
draft: false
description: "A home experiment comparing GPT-5.6 Sol, Fable 5, Kimi K3, GLM-5.2 and DeepSeek V4 Pro on code quality, time and cost."
heroImage: "/blog-cover-16.jpg"
---

Most AI coding benchmarks are too clean.

They ask a model to solve a small, isolated problem with a clear answer. That is useful for measuring coding ability, but it is not how product engineering works.

Real product work is messy. Requirements are incomplete. The existing codebase has opinions. Security, billing, tests and UX all matter at the same time. The difficult part is often not writing the code, but making dozens of small decisions without breaking something else.

So I ran a small home experiment. I gave five AI models the same product engineering task three times each. Fifteen runs and fifteen pull requests later, the differences in quality, time and cost were bigger than I expected.

This is not a scientific benchmark. The models ran through different coding tools, the tools report tokens differently and three runs per model is a small sample. But it is close to how I actually use coding agents, which makes the results useful to me.

## The idea

I started with a [TanStack and Cloudflare boilerplate](https://github.com/Ngineer101/tendon-tanstack-template) that already included authentication, billing and an existing dashboard.

The task was to add MCP server connections to the dashboard. Users needed to be able to connect, reconnect, edit, test and disconnect an MCP server. Free users could connect three servers, while paying users had no limit.

This was deliberately not just a UI task. The prompt also required each model to:

- implement the database, API, domain logic and interface
- discover OAuth configuration and complete the authentication flow
- encrypt credentials before storing them
- enforce billing limits on the server
- protect against SSRF, unsafe redirects and credential leakage into logs
- add useful tests and document its assumptions
- use the existing design patterns
- test the feature in a browser and create a pull request

The prompt was specific about the important security boundaries but left enough ambiguity for the model to make product and engineering decisions. That was the point. I wanted to see how each model handled the gaps, not only whether it could generate code.

<details>
<summary>View the original prompt</summary>

```text
Add a feature to the dashboard page (/dashboard) that allows a user to connect MCP servers to this application. Free users are allowed to connect 3 MCP servers max, paying users can connect unlimited servers. Showcase the already configured MCP servers in a grid format. Follow the existing design and UI patterns in this project.

The MCP server connection flow should include configuring the server URL, OAuth discovery, and allowing the user to authenticate with their MCP server. The state should then be saved in the database so the user can utilize the MCP server in their chat sessions. Encrypt the auth data before saving it in the database. Put extra focus on creating a smooth user experience by providing clear feedback and error handling. Add subtle micro animations to enhance the user experience when the user interacts with the MCP server connection flow.

Ideal customer profile:
A technically skilled user who wants to automate parts of their workflow using MCP servers.

As part of the implementation, create a markdown doc and list all the micro-decisions or assumptions made during the implementation. And document anything that couldn't be fully verified.

Important:
- Do not weaken existing authentication, billing, or security controls to simplify the implementation.
- Do not expose secrets or authentication tokens to the client.
- Enforce limits server-side, using the project’s existing billing/entitlement system.
- Include connect, reconnect, edit, test, and disconnect states.
- Require protection against SSRF, unsafe redirects, and leaking credentials in logs.
- Encryption keys must be configured in environment secrets, not the database or source code.
- Add meaningful tests for domain logic, API errors, authorization, and the three-server limit.
- Don't run DB migrations automatically
- Don't auto deploy this project
- Implement the entire feature end-to-end including DB migrations, API, domain logic and UI
- Follow the existing design and UI patterns in this project
- Once the implementation is complete, create a PR in github

Nice to have:
- Screenshot the newly built feature and save the screenshots in the repo
```

</details>

## Methodology

All fifteen runs started from the same baseline commit and the same prompt. Each run used a fresh working directory and had access to [agent-browser](https://agent-browser.dev/) for browser testing.

I treated each model and its coding harness as one package. I did not try to normalize context management, tool use or permission flows because those are part of the experience. Human intervention was limited to permissions and operational prompts; I did not guide the implementation decisions or fix the generated code.

You can inspect [all fifteen pull requests and implementations on GitHub](https://github.com/Ngineer101/tendon-tanstack-template/pulls).

## The models

I tested a mix of expensive frontier models and cheaper alternatives:

| Model           | Harness         | Runs |
| --------------- | --------------- | ---: |
| GPT-5.6 Sol     | Codex CLI       |    3 |
| Fable 5         | Claude Code CLI |    3 |
| Kimi K3         | OpenCode CLI    |    3 |
| GLM-5.2         | OpenCode CLI    |    3 |
| DeepSeek V4 Pro | OpenCode CLI    |    3 |

Using different harnesses makes this less controlled, but also more realistic. A model is only as useful as the agent around it. Tool use, permissions, context management and cost visibility are part of the product.

## A note on the numbers

The tools do not report tokens in exactly the same way.

Codex reports total input tokens with the cached portion included. Claude Code reports input, cache reads and cache writes separately. OpenCode reports input and cache reads separately. Its JSON exports also provide exact wall time and reported cost.

The Codex and Claude Code screenshots use rounded `K` and `M` values. I kept that precision instead of inventing precision the tools did not report.

Codex did not expose a dollar cost. The GPT figures below are lower-bound, API-equivalent estimates - not actual Codex spend. Time and cost are useful, but they do not tell us whether the result was good. That required reviewing the code.

## Results at a glance

| Model           | Average session time | Average input |        Average cache read | Average output | Average reasoning | Average spend | Spend across 3 runs |
| --------------- | -------------------: | ------------: | ------------------------: | -------------: | ----------------: | ------------: | ------------------: |
| GPT-5.6 Sol     |              38m 20s |   13.1M total | 12.8M (included in input) |          61.2K |             17.3K |  Not reported |        Not reported |
| Fable 5         |         2h 15m 19s\* |         33.9K |                     21.0M |         131.0K |      Not reported |        $34.16 |             $102.49 |
| Kimi K3         |             1h 9m 26s |        203.8K |                     20.3M |          67.7K |             32.4K |         $8.19 |              $24.57 |
| GLM-5.2         |              49m 32s |        343.9K |                     16.7M |          70.2K |        0 reported |         $5.14 |              $15.43 |
| DeepSeek V4 Pro |              13m 14s |         80.1K |                      6.6M |          27.1K |              7.6K |         $0.09 |               $0.27 |

†Codex did not report spend. The GPT figures estimate what the same tokens would cost at standard API rates and exclude unreported cache-write costs.

The range is ridiculous. Fable averaged more than two hours of wall time and $34 per run. DeepSeek averaged thirteen minutes and nine cents.

The code review explains part of that difference. Fable produced the best output. DeepSeek produced the weakest. Cheap and fast did not mean better in this experiment.

## GPT-5.6 Sol: fast, active and hard to price

GPT finished every run in 38–39 minutes. It made between 87 and 110 tool calls, and its reasoning output grew across the three sessions.

That is a useful profile for product work. It moved quickly, used the available tools and did not require hours to finish. My main frustration is cost visibility. Codex did not expose a dollar cost for these sessions, which makes a proper value comparison impossible.

| Run | Session time |   Total input (cached) |       Output (reasoning) |        Spend |
| --- | -----------: | ---------------------: | -----------------------: | -----------: |
| 1   |          38m | 10.40M (10.03M cached) | 59,331 (12.9K reasoning) | Not reported |
| 2   |          38m | 12.51M (12.26M cached) | 55,208 (17.5K reasoning) | Not reported |
| 3   |          39m | 16.41M (16.13M cached) | 68,983 (21.5K reasoning) | Not reported |

![GPT-5.6 Sol telemetry for all three runs](/model-evals/Screenshot%202026-07-18%20at%2000.53.02.png)

**Where it probably fits:** complex product work with an engineer in the loop, especially when iteration speed matters more than knowing the exact marginal cost.

## Fable 5: consistent, exhaustive and expensive

Fable was remarkably consistent. All three runs took about two hours and fifteen minutes, produced 127K–133K output tokens and cost roughly $34. Each run also added around 3,800–3,900 lines of code.

Consistency is valuable, but a 3,900-line diff is not automatically a good thing. Someone still has to review and maintain it.

Fable also created the most operator friction. One session repeatedly asked for approval to run git and GitHub commands even though the commands had already been allowed. Safe defaults are good. Repeatedly asking the same question is not.

| Run | Session time (wall / API) | Input | Cache read / write | Output |  Spend |
| --- | ------------------------: | ----: | -----------------: | -----: | -----: |
| 1   |      2h 15m 57s / 28m 17s | 40.7K |     22.2M / 314.4K | 132.3K | $35.47 |
| 2   |      2h 15m 22s / 27m 44s | 31.6K |     20.2M / 316.0K | 133.4K | $33.50 |
| 3   |      2h 14m 38s / 26m 25s | 29.4K |     20.7M / 307.2K | 127.2K | $33.52 |

The wall-clock times deserve a caveat. Fable's API time was only 26–28 minutes per run, so most of those two hours were the session sitting idle, waiting for me to approve commands. Measured by active model time, Fable was actually faster than GPT.

![Fable 5 telemetry from the first run](/model-evals/Screenshot%202026-07-17%20at%2023.25.55.png)

**Where it probably fits:** large, loosely defined tasks where persistence matters more than cost or speed, and a human is available to handle permissions.

## The OpenCode models

Kimi, GLM and DeepSeek ran through the same OpenCode setup, so they provide the cleanest direct cost comparison in this experiment.

![OpenCode telemetry for the Kimi K3, GLM-5.2 and DeepSeek V4 Pro runs](/model-evals/Screenshot%202026-07-17%20at%2023.47.46.png)

This one screenshot covers all nine sessions. The exact per-run numbers are broken out in each model's section below.

## Kimi K3: the deliberate thinker

Kimi was the slowest OpenCode model and used the most reported reasoning tokens. Its runs took roughly an hour and cost between $6.95 and $10.19.

That can be a reasonable trade for an ambiguous task with many interacting requirements. It makes less sense when the work is already well specified and fast feedback matters.

| Run |   Session time |   Input | Cache read |        Output (reasoning) |       Spend |
| --- | -------------: | ------: | ---------: | ------------------------: | ----------: |
| 1   |  1h 14m 0.234s | 190,514 | 17,955,034 | 68,491 (29,792 reasoning) |  $7.4322972 |
| 2   | 1h 14m 32.332s | 232,820 | 26,082,307 | 73,343 (37,518 reasoning) | $10.1860671 |
| 3   |    59m 46.193s | 188,181 | 16,733,859 | 61,277 (30,018 reasoning) |  $6.9541257 |

[View the shared OpenCode telemetry screenshot.](/model-evals/Screenshot%202026-07-17%20at%2023.47.46.png)

**Where it probably fits:** ambiguous product or architecture work where additional reasoning time is acceptable.

## GLM-5.2: the middle ground

GLM averaged just under 50 minutes and $5.14 per run. It also produced the highest average output of the three OpenCode models, although its telemetry reported zero reasoning tokens.

Its runs varied from 39 to 60 minutes and $4.15 to $6.33. It looks like the pragmatic option when DeepSeek feels too lightweight and Kimi feels too slow.

| Run | Session time |   Input | Cache read | Output |  Reasoning |       Spend |
| --- | -----------: | ------: | ---------: | -----: | ---------: | ----------: |
| 1   |  50m 11.643s | 513,613 | 20,265,088 | 77,538 | 0 reported | $6.32914828 |
| 2   |  59m 42.085s | 222,942 | 13,397,632 | 79,829 | 0 reported | $4.14675072 |
| 3   |  38m 40.943s | 295,093 | 16,556,864 | 53,147 | 0 reported | $4.95176164 |

[View the shared OpenCode telemetry screenshot.](/model-evals/Screenshot%202026-07-17%20at%2023.47.46.png)

**Where it probably fits:** substantial autonomous work where you want a balance between cost, speed and persistence.

## DeepSeek V4 Pro: absurdly cheap and fast

DeepSeek is the economic outlier. The average run took just over thirteen minutes and cost less than nine cents. All three runs together cost $0.266694556.

It also used fewer turns and produced far fewer output tokens. That could mean excellent efficiency. It could also mean missing functionality. That is why, for this kind of task, I would only use it with a strict review afterwards.

| Run | Session time |  Input | Cache read |        Output (reasoning) |        Spend |
| --- | -----------: | -----: | ---------: | ------------------------: | -----------: |
| 1   |   9m 11.806s | 69,528 |  3,105,792 |  16,016 (5,554 reasoning) | $0.060269076 |
| 2   |  12m 34.042s | 92,708 |  5,680,384 |  19,875 (5,867 reasoning) | $0.083314912 |
| 3   |  17m 56.067s | 78,202 | 10,909,056 | 45,555 (11,396 reasoning) | $0.123110568 |

[View the shared OpenCode telemetry screenshot.](/model-evals/Screenshot%202026-07-17%20at%2023.47.46.png)

**Where it probably fits:** prototypes, first passes and well-specified tasks where cost and feedback speed matter most.

## Which model should you use?

I have not picked a winner yet. I still need to review the pull requests for feature completeness, security, tests, UX, maintainability and consistency across all three runs.

Based only on the process data, my current view is:

- use **DeepSeek V4 Pro** when you want a cheap and fast first attempt
- use **GLM-5.2** when you want the most balanced OpenCode option
- use **Kimi K3** when the task is ambiguous enough to justify more reasoning
- use **Fable 5** when you want persistence and do not care much about cost
- use **GPT-5.6 Sol** when an engineer is actively collaborating with the agent and iteration speed matters

My guess is that **GPT-5.6 Sol will produce the strongest overall product implementation**, while **GLM-5.2 will offer the most interesting balance of capability and measured cost**.

DeepSeek is the wildcard. If its pull requests cover the full brief, its economics are hard to ignore.

## What this experiment already taught me

The best model is not necessarily the smartest model. It is the model that produces code you are comfortable shipping at a cost and speed that make sense for the task.

A nine-cent run is expensive if it creates a week of cleanup. A $34 run is cheap if it produces a secure implementation that only needs a quick review.

This experiment is too small to settle the model debate, and that was never the goal. It is a practical snapshot of how five models behave when asked to do something closer to real product work.

That is more interesting to me than another leaderboard.
