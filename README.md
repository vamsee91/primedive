# 🌊 PrimeDive

**Don't just be right. Dive deeper.**

PrimeDive is a Krillion-inspired daily rare-answer math game you can play right in your desktop or mobile browser—no accounts, no installs, no backend required.

**Play live:** [https://vamsee91.github.io/primedive/](https://vamsee91.github.io/primedive/)

---

## 🎯 Core Gameplay & Rules

- **7 prompts per round** drawn deterministically from a balanced pool (3 Bounded Number Hunts, 2 Expression Builders, 2 Everyday Math Traps, shuffled).
- **45-second countdown timer** per prompt with a smooth progress bar. Under **8 seconds**, the timer pulses subtly and plays soft warning ticks.
- **Anti-cheese bounds** are explicitly stated on every prompt so players can't enter arbitrarily huge numbers.
- **Programmatic validation (no `eval`):** Any mathematically valid answer inside the stated bounds is accepted. Expressions run through a custom recursive-descent parser backed by exact `BigInt` rational arithmetic (`+`, `-`, `*`, `/`, `^`, `!`, parentheses, and decimal inputs—zero `eval()` or `Function()` calls and zero floating-point drift on fractions).
- **Instant feedback:** After each submission (or timeout), PrimeDive shows why your answer passed or failed, your depth earned, a concise math insight, and 1–2 examples of **1,000m Legendary** answers.

---

## 🕹️ Game Modes & Features

- **Daily Dive (`DAILY-YYYY-MM-DD`):** Everyone playing on the same local date gets the exact same 7 prompts via a deterministic FNV-1a hash + Mulberry32 PRNG.
- **Challenge Link / Room Seed (`?seed=...`):** One-click **Copy Challenge Link** generates a custom URL query parameter so friends opening the link play the exact same 7-prompt round. You can also type any friend's room seed directly on the home screen.
- **Practice Dive:** Unlimited solo rounds with a fresh random seed every time.
- **Shareable Results Card:** One-click copy (using the Web Share API when available, with clipboard fallback) formatted with an emoji depth grid, score out of 7,000m, dive rank, and your challenge link.
- **Local Friends Scoreboard & Stats:** Tracks daily streak, best dive, dives played, average depth, and recent history. Paste a friend's share card on the summary screen to compare prompt-by-prompt depth side-by-side and save them locally.
- **How to Play Modal & Audio Toggle:** In-app rules overlay plus synthesized Web Audio API ocean chimes scaled to your depth tier (with a mute toggle in the header).

---

## 🏅 Scoring & Depth Tiers

Each prompt awards depth deterministically based on how obvious versus surprising your valid answer is (**max 7,000m** per round):

| Emoji | Depth | Tier | Meaning |
| :---: | :---: | :--- | :--- |
| ⬛ | `0m` | Miss / Invalid | Outside bounds, mathematically invalid, or timed out |
| 🟦 | `100m` | Common | The first obvious answer most players pick |
| 🟩 | `250m` | Uncommon | Solid valid pick slightly off the default path |
| 🟨 | `500m` | Rare | Less obvious pattern or clever structure |
| 🟪 | `750m` | Deep Cut | Sneaky edge case or harder-to-spot triple/pair |
| 💎 | `1,000m` | Legendary | Maximum depth for the rarest valid picks |

### Example: Right-Angled Triangle (Pythagorean Triple)
Prompt: *Enter three distinct integer side lengths from 1 to 30 such that $a^2 + b^2 = c^2$.*
- The validator checks distinctness, bounds (`1–30`), triangle inequality, $a^2 + b^2 = c^2$, and computes $\gcd(a,b,c)$ to label whether the triple is primitive or a scaled multiple.
- **100m Common:** classic `(3, 4, 5)` and `(6, 8, 10)`
- **250m Uncommon:** scaled multiples like `(9, 12, 15)`, `(12, 16, 20)`, `(15, 20, 25)`
- **500m Rare:** `(5, 12, 13)`, `(10, 24, 26)`, `(18, 24, 30)`
- **750m Deep Cut:** `(8, 15, 17)`
- **1,000m Legendary:** less obvious primitives like `(7, 24, 25)` and `(20, 21, 29)`

---

## 🧩 Prompt Pool (22 Total)

- **Bounded Number Hunts (8):** Two-digit emirps (primes that stay prime when reversed), numbers under 100 with exactly 6 positive divisors, numbers under 1,000 whose digits multiply to 24, even-digit perfect squares under 10,000, two-digit Harshad numbers (excluding multiples of 10), strictly increasing three-digit primes, multiples of 7 under 500 with digit sum 10, and composite numbers in 10–200 avoiding 2, 3, and 5.
- **Expression Builders (7):** Make 24 using only `4` (1–6 fours), two distinct proper fractions with denominators under 12 summing to `5/6` (unreduced allowed), make 12 using only `3`, Goldbach prime pairs summing to 100, make 10 using only `9`, make 15 using 3 distinct integers from 1–9, and make 100 using digits 1–5 (each at most once).
- **Everyday Math Traps (7):** 24-hour clock times whose digits sum to 15, right-angled triangle side lengths (Pythagorean triples, 1–30), regular polygons (3–20 sides) with exact integer interior angles, 12-hour analog clock times with hand angles $\ge 150^\circ$, valid 2026 calendar dates (`MM/DD`) whose digits sum to 15, making 75¢ in US coins with at most 10 coins, and Celsius temperatures (`-40°C` to `100°C`) whose Fahrenheit equivalents are multiples of 5.

---

## 👥 How to Play With Friends

1. Open **[PrimeDive](https://vamsee91.github.io/primedive/)** and run the **Daily Dive** (or tap **Challenge Link** to share a custom `?seed=` URL).
2. Finish your 7-prompt round and tap **Copy Share Card**.
3. Paste your card into a group chat. Friends can open the link to play the same prompts, and you can paste their share card into **Compare with a Friend** to see who won each question side-by-side.

---

## 🔒 Privacy & Architecture

PrimeDive is a single self-contained static file (`index.html`). All stats, streaks, dive history, and saved friend comparisons live solely in your browser's `localStorage` (`primedive_v1_state`). No personal data leaves your device, and no backend or API keys are required.
