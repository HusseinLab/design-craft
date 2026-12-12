# ![Design Craft by HusseinLab — An agent skill for interfaces, motion and data stories](assets/wordmark.png)

[![v0.1.0 · MIT](assets/release.png)](https://github.com/HusseinLab/design-craft/releases/tag/v0.1.0)  **[Install](#install-v010)** · [Try it](#try-it) · [Catalogue](design-craft/references/catalogue-index.md) · [Evaluation](#what-we-tested) · [Credits](#credits-and-licence)

A booking request times out. Should the button say **Retry save** or **Check status**?

If the booking might already exist, a second save could create a duplicate. Keep the draft and keyboard focus, explain the uncertainty and check the original request. That’s the kind of design decision this skill helps an agent make.

![A booking save gets no reply. The same button offers Check status, checks the original request and shows Saved only after confirmation.](assets/booking.gif)

*Illustration · [Four stills](assets/booking.png) · [Replay](assets/booking.gif)*

The button stays in place while the action changes. The moving dots mean work is pending. The check mark appears only after confirmation. This original animation illustrates [error recovery](design-craft/references/interaction-design.md) and [button states](design-craft/references/micro-interactions.md). It was created for this page, independently of the experiments below.

Design Craft helps coding agents design, implement and critique interfaces, motion graphics and data stories. It pairs visual choices like type hierarchy and composition with practical checks for interaction states, accessibility and motion. The [catalogue](design-craft/references/catalogue-index.md) covers 127 techniques in 15 categories. The agent selects the ones that fit the task.

## Install v0.1.0

To install from the repository with the [Skills CLI](https://github.com/vercel-labs/skills), run this in your project and choose your client when prompted.

```sh
npx skills add HusseinLab/design-craft --skill design-craft
```

For the exact v0.1.0 release, use the ZIP instead.

Extract [`design-craft-v0.1.0.zip`](https://github.com/HusseinLab/design-craft/releases/download/v0.1.0/design-craft-v0.1.0.zip) into the skills directory for **one** scope below. Alternatively, copy the [design-craft folder](design-craft/) from the repository and place the root [LICENSE](LICENSE) inside the copy. Preserve any existing installation before replacing it.

| Client | Project directory | Personal directory | Invoke |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | `$design-craft` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/design-craft` |

Check that the directory contains `design-craft/SKILL.md` and `design-craft/references/`. Start a fresh session in your project. Other [Agent Skills](https://agentskills.io/specification) clients may use different directories or commands.

## Try it

Use the invocation above followed by a brief like either of these.

> Review the mobile booking editor. Walk through a failed save using only the keyboard. Give me the smallest fix, exact copy and a test that would catch a regression.

> Design a 15-second sequence explaining why the total changed. Show the key frames, budget time to read the numbers and propose a reduced-motion version.

The skill is Markdown only. Rendering, file access and testing depend on your client and its permissions. Ask the agent which states it actually inspected.

## What we tested

Five local comparisons paired builds with and without earlier drafts of the skill. Assisted builders were explicitly directed to read the skill. We used fictional data, rendered output and interaction checks. In the final record editor pair, the assisted build kept one write after a failed status check and preserved later edits. The control sent a second request.

In label-blinded AI reviews, the assisted festival page was preferred for visitor tasks, while the control was preferred for composition. The control also won the motion review. These small trials informed revisions. They don’t establish a general advantage or measure the final v0.1.0 package.

Codex CLI 0.177.1 discovered the packaged skill and applied it in an explicitly invoked design review. Its sandbox blocked the follow-up reference reads. Automatic skill selection was not tested.

In a separate Claude Code session with Sonnet 5.5, the project skill appeared in the command menu. An explicit invocation loaded the catalogue and four relevant references. The review covered all seven design criteria and supplied four acceptance checks, but ran to about 375 words against a 260-word limit. The Desktop build was unconfirmed. Neither client rendered or ran the fictional editor in these checks.

## Credits and licence

[Source notes](design-craft/references/sources.md) credit the examples that informed the guidance. No third-party media is bundled. [MIT](LICENSE) © 2026 HusseinLab.
