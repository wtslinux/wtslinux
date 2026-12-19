<div align="center">

<img src="./banner.svg" alt="wtslinux - Windows to Switch Linux" width="100%">

<a href="https://github.com/wtslinux/wtslinux">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=720&height=50&lines=Windows+to+Switch+Linux;I+hit+a+problem.+I+solve+it.;Then+I+document+how." alt="Typing animation">
</a>

<br>

![Focus](https://img.shields.io/badge/Focus-Linux%20Problem%20Solving-3fb950?style=for-the-badge&logo=linux&logoColor=white)
![Origin](https://img.shields.io/badge/Journey-Windows%20%E2%86%92%20Linux-58a6ff?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-Problem%20%E2%86%92%20Fix%20%E2%86%92%20Why-8957e5?style=for-the-badge)

</div>

---

## What this profile is

**wtslinux** stands for **W**indows **T**o **S**witch **Linux**.

After moving from Windows to Linux, I ran into problems that had no obvious answer. This profile is where I show **how I solve them**: what broke, how I found the cause, the exact fix, and why it works.

This is not a skills list. It is a record of problems and the way I got through them.

---

## How I solve a problem

```mermaid
flowchart LR
    A[Problem appears] --> B[Reproduce it<br/>and note exact symptoms]
    B --> C[Read logs<br/>and error messages]
    C --> D[Check official docs,<br/>wiki and man pages]
    D --> E[Test one fix<br/>at a time]
    E --> F{Fixed?}
    F -- No --> C
    F -- Yes --> G[Write it down<br/>so it is repeatable]
```

1. **Reproduce** - I confirm the exact symptom before changing anything.
2. **Read the evidence** - logs and error messages come before guesses.
3. **Trust primary sources** - official documentation, distro wikis and man pages first.
4. **Change one thing at a time** - so I know which change actually fixed it.
5. **Document it** - every solved problem gets a short, repeatable write-up.

---

## Solved problems

Every write-up follows the same structure so it is quick to scan:

| Part | What it answers |
|------|-----------------|
| **Problem** | What was broken, in one sentence |
| **Symptoms** | What I saw: errors, behavior, log lines |
| **Cause** | What was actually wrong |
| **Fix** | The exact steps or commands |
| **Why it works** | The reasoning, so it can be adapted |

### Latest write-ups

| # | Problem | Area | Write-up |
|---|---------|------|----------|
| - | First write-ups are on the way | - | Watch this repository |

<!--
  TEMPLATE: copy this block for each solved problem, then add a row to the table above.

<details>
<summary><b>Short problem title</b></summary>

**Problem:** one sentence.

**Symptoms:**
- error message or behavior

**Cause:** what was wrong.

**Fix:**
```bash
# exact commands used
```

**Why it works:** short explanation.

</details>
-->

---

## Windows to Linux: the mindset I follow

| On Windows I would... | On Linux I do... |
|-----------------------|------------------|
| Look for a setting in a menu | Read the log, then find the config behind it |
| Reinstall when stuck | Find the root cause instead |
| Download a tool from a random site | Use the package manager and official sources |
| Fix and forget | Fix and write it down |

---

## Follow along

- Star **[wtslinux/wtslinux](https://github.com/wtslinux/wtslinux)** to see new write-ups as they are added.
- Found a better fix for something I solved? Open an issue. I like learning a cleaner way.

<br>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:58a6ff,100:3fb950&height=110&section=footer" width="100%" alt="">
</div>
