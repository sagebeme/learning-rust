# Learning with AI tools

An AI tool can write code for this course's tasks faster than you can. That makes it a good tutor and a bad substitute: on TWA you'll have to explain your code to a reviewer, and find the bug when it's wrong. You don't need any AI tool to finish this course, and you never need to pay for one.

**The short version:** try first, ask for hints, never paste secrets or client data, and keep nothing you can't explain.

## Why try by yourself first

Anthropic, the company that makes Claude, [tested this](https://www.anthropic.com/research/AI-assistance-coding-skills) with 52 mostly junior developers. Each did a small job with a Python library they didn't know, one group with an AI assistant and one without. In a quiz straight afterwards, the AI group averaged 50% and the group that coded by hand averaged 67%. The biggest gap was in finding bugs.

How people used the AI mattered too. Those who leaned on it to write or fix their code averaged under 40%. Those who asked it to explain things averaged 65% or more.

Don't read too much into it. It was one small study of one library, it wasn't about Rust, and the quiz came minutes later, not months. The authors also say it doesn't prove that asking for explanations *causes* better scores.

So give each task a real try, say 20 minutes. Read the compiler's message, then the project's "When you're stuck" section. The free first stop is already on your machine: `rustc --explain E0382` explains that error code with examples, even offline. Then ask.

## Good questions, and ones that cheat you

| Ask this | Because |
| --- | --- |
| "Explain this borrow checker error in plain words. Don't fix my code: `error[E0502]: cannot borrow ...`" | You learn to read the next one yourself |
| "Here's my function and the failing test. Give me one hint, not the answer." | The last step stays yours |
| "When would I take `&str` instead of `String`? Use an example that isn't my task." | You get the idea, not the solution |
| "My tests pass. What did I miss? Tell me which inputs to think about, not the code." | You practise finding the edge cases |
| "Quiz me on ownership, one question at a time. Wait for my answer." | Remembering is what makes it stick |

These feel quick, but teach you little:

- "Write `expiry_label` for me", before you've tried.
- Pasting every error in, and every fix out, until the tests go green.
- "Is this right?" Run the tests and clippy instead: they check, while a chat app gives an opinion.

If you do take an answer from an AI, treat it like `solution/`: read it, close it, and write your own from memory.

## The tools

Plans change often, so follow the links for prices and limits. Checked on 29 December 2026.

| Tool | What it is | Free or paid |
| --- | --- | --- |
| A chat app, such as [Claude](https://claude.ai) or [ChatGPT](https://chatgpt.com) | You type or paste questions. It sees only what you share | Both have a free version, which is enough for this course |
| [Claude Code](https://code.claude.com/docs/en/setup) | A coding tool that reads and edits files and runs commands in your folder | Paid: a paid Claude plan or a Console account. The free Claude plan doesn't include it |
| [Codex](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) | OpenAI's coding tool | Included with free ChatGPT, says that page. The [pricing page](https://learn.chatgpt.com/docs/pricing) lists only the desktop app under Free, so the terminal version may not be covered |
| [GitHub Copilot](https://docs.github.com/en/copilot/get-started/plans) | GitHub's assistant, in your editor and terminal | A limited free version, and a free plan for verified students |
| [OpenCode](https://opencode.ai/docs/) | An open source coding tool that connects to an AI model you choose | The tool is free. The model may not be |

**Claude Code's Learning style.** It [leaves some pieces for you to write](https://code.claude.com/docs/en/output-styles), marked `TODO(human)`. Turn it on with `/output-style Learning`.

**The instruction file.** The four coding tools' docs say they read [AGENTS.md](../AGENTS.md), a file of instructions in this repo (Claude Code gets it through `CLAUDE.md`). Ours asks the tool to be a tutor: hints first, and no opening `solution/`. That's a request, not a lock, and the tool may not always follow it. If it starts writing your answer, stop it and say "hint only". A chat app won't see the file, so tell it yourself: "Be my tutor. One hint at a time, and don't write the answer."

## What never to paste

What you paste goes to another company's computers. Never send:

- **Passwords, keys, tokens or `.env` files.** If it happens, change the password or key straight away, and tell your lead.
- **Staff or client data**: names, staff numbers, phone numbers, certificates, an HR export. Make up two or three rows instead, as this course does.
- **The client's code, without asking.** This course is public, but TWA belongs to a client. Ask your lead before you paste any of it into an outside tool, or open its folder with a coding tool, which can read files you never pasted.

## Check its work

AI-written code can look tidy, come with a confident explanation, and be wrong. Before you keep any of it:

1. **Read every line**, and say what each one does. Can't explain it? Don't keep it: ask about that part, or write it a simpler way.
2. **Run the tests and clippy**, the same three commands as in [Before you call it done](coding-rules.md#before-you-call-it-done). Then read the tests themselves: one written by an AI may check nothing.
3. **Look for things that don't exist.** The compiler catches a made-up function. A made-up crate is riskier, because someone may have published a different crate under that name. Before you add one, open its page on [crates.io](https://crates.io) and [docs.rs](https://docs.rs), and check that it does what the AI said, who publishes it and when it was last updated.
4. **Be suspicious of quick ways to quiet the compiler.** A `.clone()` may be right, but ask what it copies and why borrowing didn't work. An `.unwrap()` turns an error into a crash. In this repo clippy warns about `.unwrap()` outside tests, and the compiler refuses `unsafe`. Nothing warns you about a needless `.clone()` every time, so that one is on you.
5. **Keep the change small.** Look at `git diff`. Anything you didn't ask for goes back out, above all a changed test or business rule.

Practise on [pull request 6 in 0x0E](../0x0E-architecture-clients/review/README.md), a change its author made with an AI tool.

## Sources

Opened on 29 December 2026. We read what these pages say; we haven't tested how each tool behaves with this course.

- Anthropic: [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills)
- Claude Code: [setup](https://code.claude.com/docs/en/setup), [output styles](https://code.claude.com/docs/en/output-styles), [instruction files](https://code.claude.com/docs/en/memory)
- OpenAI: [Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan), [pricing](https://learn.chatgpt.com/docs/pricing), [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- GitHub Copilot: [plans](https://docs.github.com/en/copilot/get-started/plans), [repository instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)
- OpenCode: [introduction](https://opencode.ai/docs/), [instructions](https://opencode.ai/docs/instructions/)
