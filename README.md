<div align="center">

# 👑 Code Master

**An AI agent skill that helps developers improve the code they wrote — review, refactor, secure, optimize, and *learn why* it's better.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Stars](https://img.shields.io/github/stars/mohamed23220033/code-master?style=social)](https://github.com/mohamed23220033/code-master/stargazers)

</div>

> Most AI coding tools just write code *for* you. **Code Master improves the code *you* wrote** — and explains every change, so you get better at writing it yourself.

## ✨ Why Code Master?

- 🔍 **Review-first mindset** — audits correctness, security, performance, readability, and tests *before* touching anything
- 🎯 **Prioritized findings** — Critical → High → Medium → Low, each with location, impact, and fix
- 🛠️ **Minimal, safe improvements** — small changes, no unrelated rewrites, public APIs preserved
- 🎓 **Coaching, not just editing** — every change comes with a before/after and the principle behind it
- ✅ **Verify before "done"** — runs tests/lint, re-reads edits, and honestly reports what couldn't be verified
- 🌍 **Language-agnostic** — detects your stack (Python, JS/TS, and more) and follows your project's own style

## 🚀 Quick start

### 1. Install

Copy the `code-master` skill folder into your coding assistant's skills
directory — the folder where your assistant loads `SKILL.md` skills from:

```bash
# Option A: use Code Master in one project
cp -r code-master/skills/code-master your-project/<your-assistant-skills-dir>/code-master

# Option B: use it everywhere (global)
cp -r skills/code-master <your-global-skills-dir>/code-master
```

> Replace `<your-assistant-skills-dir>` / `<your-global-skills-dir>` with the
> skills path your assistant uses. Restart or reload your assistant if it
> doesn't pick up new skills immediately.

### 2. Use it

Just ask, or invoke it explicitly:

```text
@code-master review my code and tell me how to improve it
@code-master clean up the auth module — explain every change
@code-master this function is messy, refactor it safely without breaking the API
@code-master coach me: how can I write this better?
```

## 🧭 How it works

| Step | What happens |
| --- | --- |
| **1. Understand** | Reads your code & detects your stack/style first — no guessing |
| **2. Audit** | Finds bugs, security risks, perf issues, duplication, dead code |
| **3. Prioritize** | Critical/High/Medium/Low — quick wins first, risky changes flagged |
| **4. Improve** | Minimal, safe edits with before/after explanations |
| **5. Verify** | Tests/lint/manual run — results reported honestly |
| **6. Report** | Summary table + "learn this pattern" takeaways for next time |

### Improvement priorities

1. 🐛 **Correctness** — bugs, edge cases, error handling
2. 🔒 **Security** — injection, secrets, unsafe input handling
3. ⚡ **Performance** — only with evidence (no blind micro-optimizing)
4. 📖 **Readability** — names, small functions, early returns, low complexity
5. 🧱 **Structure** — duplication, separation of concerns, reuse
6. 🧪 **Tests** — coverage for the changed behavior
7. 🎨 **Consistency** — your linter, your style, modern idioms where they fit

## 📖 Example

**Before** — hard to read, easy to break:

```python
def process(data):
    if data:
        if len(data) > 0:
            r = []
            for x in data:
                if x != None:
                    if x > 0:
                        r.append(x * 2)
            return r
    return None
```

**After** — clear, safe, and explained:

```python
def process(data: list[int]) -> list[int]:
    """Double the positive numbers in *data*."""
    if not data:
        return []
    return [x * 2 for x in data if x is not None and x > 0]
```

*Why:* guard clause instead of nested `if`s, consistent empty-list return
instead of `None`, `is not None`, and a comprehension that states intent.
See [`examples/before-after.md`](examples/before-after.md) for more.

## 📁 Repo structure

```text
code-master/
├── skills/code-master/
│   └── SKILL.md          # The skill itself
├── examples/
│   └── before-after.md   # Real improvement examples
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 🤝 Contributing

Issues and PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
Good first contributions: a new before/after example, language-specific
tips, or a clearer explanation in the skill.

## 📄 License

MIT — free for personal and commercial use. See [LICENSE](LICENSE).

## ⭐ Star this repo

If Code Master helps you write better code, please **⭐ star the repo** —
it helps other developers discover it. Thank you!
