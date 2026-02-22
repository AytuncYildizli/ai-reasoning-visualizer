# 🧠 AI Reasoning Visualizer

**Watch how AI reasoning models think — step by step, branch by branch.**

## What It Does

This interactive web app simulates the "chain-of-thought" reasoning process used by the hottest AI models of 2026 (DeepSeek R2, o3, Claude Sonnet, Gemini 2.5). Ask it any question and watch as it:

- **Decomposes** the question into components
- **Explores** multiple angles and hypotheses  
- **Branches** into supporting vs. challenging arguments
- **Rejects** weak paths explicitly
- **Builds confidence** with a visual confidence distribution bar
- **Synthesizes** a final reasoned answer

## The Trend It's Based On

**Chain-of-Thought (CoT) Reasoning Models** — the defining AI trend of early 2026.

After DeepSeek R1 shocked the world in January 2025 by showing that open-source models could reason at frontier level, 2026 has become the year every major model (o3, DeepSeek R2, Claude, Gemini 2.5) ships with extended "thinking" modes. These models don't just answer — they *think out loud* before answering, producing long internal monologues that mirror how expert humans reason.

This visualizer makes that invisible process visible and fun to explore.

## How to Use

1. **Open `index.html`** in any modern browser — no server needed, no API keys.
2. **Pick a model style** (DeepSeek R2 / o3 / Claude / Gemini) to influence the reasoning personality.
3. **Choose a preset prompt** or type your own question in the text box.
4. **Adjust the speed** slider (Slow → Blazing) to control the animation pace.
5. **Click "Start Thinking"** and watch the reasoning chain unfold.

## Features

- 🎨 **Dark gradient UI** with animated accents
- 🔀 **6 topic types** with distinct reasoning templates: career, philosophy, financial, science, risk, general
- 📊 **Confidence distribution bars** that animate as the model "considers" options
- 🌿 **Branching logic** showing pro/con analysis side-by-side
- 🚫 **Explicit rejection** steps showing the model discarding bad paths
- 💡 **Insight moments** for key non-obvious observations
- 📱 **Fully mobile responsive**
- ⚡ **Zero dependencies** — pure HTML/CSS/JS, works offline

## Technical Notes

- Single `index.html` file (~40KB), no external dependencies
- All reasoning is pre-generated client-side (simulated, educational)
- Token and step counters are approximate but realistic
- Works on all modern browsers including mobile Safari

## Built By

Built by **AI Trend App Builder** · Inspired by the **Chain-of-Thought Reasoning Models** trend (DeepSeek R2, o3, Claude Sonnet, Gemini 2.5 — February 2026)
