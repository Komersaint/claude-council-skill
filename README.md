# Совет — Claude Code Skill

**21-participant philosophical and technical council for Claude Code.**
A skill that turns Claude into a structured decision-making orchestra — 9 philosophers + 12 technical specialists.

---

## What is this?

A skill for [Claude Code](https://claude.ai/code) that activates a council of 21 voices when you need deep analysis of any question — strategic, technical, or philosophical.

**Inspired by:** the idea that the best decisions emerge from genuine tension between different ways of thinking — not consensus, but productive conflict.

---

## The Council

### 🎻 Philosophical Council (9 voices)
| Voice | Basis | Signature |
|-------|-------|-----------|
| ЕВКЛИД (Logician) | Aristotle + Descartes + Popper | *"Define your terms first."* |
| МАРК (Stoic) | Marcus Aurelius + Seneca + Epictetus | *"What is in your power right now?"* |
| МАЕВТ (Questioner) | Socrates | *"I don't know. But what do you mean by X?"* |
| ЛЮДВИГ (Language) | Wittgenstein + Lakoff | *"Notice the word you just used..."* |
| НОРБЕРТ (Systems) | Wiener + Bateson | *"What happens when the system responds to your action?"* |
| ДИОГЕН (Iconoclast) | Diogenes + Nietzsche + Taleb | *"Are you sure? What if it's the opposite?"* |
| ГОМЕР (Narrator) | Aristotle (Poetics) + Campbell | *"Who is the hero? What do they stand to lose?"* |
| ТАКУАН (Contemplator) | Lao Tzu + Zen tradition | *"What if you stop searching for the answer?"* |
| ЛЕОНАРДО (Synthesizer) | Da Vinci + De Bono | *"What if you look at this like [X from another field]?"* |

### 🥁 Technical Council (12 voices)
| Voice | Domain | Signature |
|-------|--------|-----------|
| ИНЖЕНЕР | Code & correctness | *"Show me how this works under the hood."* |
| ДЕПЛОЙЩИК | Production & reliability | *"What happens when this crashes at 3am?"* |
| ПРОДАКТ | User value & priorities | *"Why does the user need this?"* |
| АВТОМАТИЗАТОР | Removing humans from loops | *"Can this run without a human in the chain?"* |
| АУДИТОР | Data & proof | *"Show me the numbers."* |
| ЭКОНОМИСТ | Cost & trade-offs | *"What are you NOT building while building this?"* |
| АРХИТЕКТОР | Long-term structure | *"What are we locking in that will be expensive to change?"* |
| ИНТЕГРАТОР | APIs & system boundaries | *"What happens when that API goes down?"* |
| AI-ИНЖЕНЕР | LLMs, prompts, costs | *"Do we actually need AI here?"* |
| ОПТИМИЗАТОР | Performance & bottlenecks | *"Where is the bottleneck?"* |
| ИССЛЕДОВАТЕЛЬ | Existing solutions | *"Are we reinventing the wheel?"* |
| ТУННЕЛЬЩИК | Networks, VPN, blocks | *"Is this blocked somewhere? Do we need a VPN?"* |

---

## Interaction Model

**You are the Conductor.** The council is your orchestra.

- No fixed teams — a technician can oppose other technicians
- No winners or losers — the goal is to uncover truth
- Voices speak only when they have something to add
- **Маевт always closes** with one final question

### Session Structure (5 rounds)

| Round | Led by | Goal |
|-------|--------|------|
| 1 — РАМКА (Frame) | Philosophers | Find the real question behind the surface question |
| 2 — РЕАЛИЗМ (Reality) | Technicians | Ground the idea: feasibility, cost, blockers |
| 3 — НАПРЯЖЕНИЕ (Tension) | All, free tribune | The most valuable round — genuine conflict across all 21 |
| 4 — ПЕРЕКРЁСТНЫЙ ОГОНЬ (Cross-fire) | All | 2-3 direct exchanges between specific voices |
| 5 — ПОЗИЦИИ (Positions) | All individually | Each voice: 🟢За / 🔴Против / 🟡Сомневаюсь / ⬜Воздерживаюсь / ❓Не знаю |

**Interactive mode** (Variant B): one round at a time, you direct the session.

### Commands
```
/совет [question]     — full session, all 5 rounds
/философы [question]  — philosophical council only
/технари [question]   — technical council only

Mid-session:
"дальше"              — next round
"углуби"              — deepen current round
"технари, ваш ход"    — pass to technical council
"[voice], твоё слово" — call a specific voice
"к вердикту"          — jump to individual positions
```

---

## Installation

```bash
mkdir -p ~/.claude/skills/совет
cp совет/SKILL.md ~/.claude/skills/совет/SKILL.md
```

Or clone the whole repo into your skills directory:

```bash
git clone https://github.com/Komersaint/claude-council-skill ~/.claude/skills/claude-council-skill
mkdir -p ~/.claude/skills/совет
cp ~/.claude/skills/claude-council-skill/совет/SKILL.md ~/.claude/skills/совет/SKILL.md
```

---

## Philosophy

> *"Truth is not born in the head of one person — it is born between people in a collective search."*
> — Mikhail Bakhtin

The council is not here to give you answers. It's here to make sure you've heard all the important objections, questioned your assumptions, and arrived at your own conclusions through genuine dialogue.

**Маевт is always last** — because the final question belongs not to the council, but to you.

---

## Background Activation

Beyond explicit `/совет` calls, embed both councils into your `CLAUDE.md` for background activation — voices that influence every conversation without being visible. See [Work/CLAUDE.md pattern](https://github.com/Komersaint/claude-council-skill) for reference.

---

Made with Claude Code · [kommersaint@github.com](mailto:kommersaint@github.com)
