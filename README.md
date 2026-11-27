# English Mastery — The Trail & The Arena

A single-file, offline-first web application for mastering English grammar and fluency. Study structured grammar rules on **The Trail**, practice under pressure in **The Arena**, and connect with study partners in a live peer-to-peer **Speaking Exchange Studio** — all wrapped in an archival torn-paper editorial interface with zero build steps required.

---

## Table of Contents

- [Overview](#overview)
- [Core Modes & Features](#core-modes--features)
  - [1. Gateway](#1-gateway)
  - [2. The Trail (35-Topic Grammar Curriculum)](#2-the-trail-35-topic-grammar-curriculum)
  - [3. Interactive Lesson Studio](#3-interactive-lesson-studio)
  - [4. The Arena (Smart-Shuffle Quiz Engine)](#4-the-arena-smart-shuffle-quiz-engine)
  - [5. Grammar Coach (Offline + Optional Gemini AI)](#5-grammar-coach-offline--optional-gemini-ai)
  - [6. Speaking Exchange Studio (Live P2P WebRTC)](#6-speaking-exchange-studio-live-p2p-webrtc)
- [Question Bank & Coverage](#question-bank--coverage)
- [Getting Started](#getting-started)
- [Optional Configuration](#optional-configuration)
  - [External `questions.js` Override](#external-questionsjs-override)
  - [Gemini 3.5 Flash-Lite API Key](#gemini-35-flash-lite-api-key)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Browser Storage & Privacy](#browser-storage--privacy)
- [Tech Stack](#tech-stack)

---

## Overview

**English Mastery** is built around two complementary learning loops:

1. **Learn Deeply (*The Trail*)** — Climb an 8-tier visual grammar pyramid covering 35 core topics, complete with rules, examples, common traps, fill-in-the-blank drills, audio read-aloud, and real-world scenario practice.
2. **Drill Relentlessly (*The Arena*)** — Test your instincts with a built-in bank of **5,257 multiple-choice questions across 28 topics**, powered by cross-session Smart-Shuffle, difficulty rulesets, topic filtering, and targeted mistake recovery.

Everything runs client-side in `index.html` and works offline out of the box.

---

## Core Modes & Features

### 1. Gateway
The landing cover introduces both learning paths side by side and displays live progress indicators:
- **Trail Mastery Pill**: Tracks how many of the 35 grammar topics you have marked complete.
- **Arena Bank Badge**: Displays the total loaded questions and unique topic categories.

---

### 2. The Trail (35-Topic Grammar Curriculum)
An 8-tier visual pyramid organized from foundational building blocks to advanced structures:

| Tier | Focus | Topics Included |
| :--- | :--- | :--- |
| **Tier I** | Core Foundations | Parts of Speech |
| **Tier II** | Building Blocks | Nouns & Pronouns, Verbs & Tenses Intro |
| **Tier III** | Modifiers & Articles | Adjectives, Adverbs, Articles & Determiners |
| **Tier IV** | Simple Tenses & Agreement | Simple Present, Simple Past, Simple Future, Subject-Verb Agreement |
| **Tier V** | Continuous & Perfect Core | Present Continuous, Past Continuous, Future Continuous, Present Perfect, Past Perfect |
| **Tier VI** | Complex Time & Connectors | Future Perfect, Present/Past/Future Perfect Continuous, Prepositions, Conjunctions |
| **Tier VII** | Conditionals & Voice | Zero, First, Second, Third & Mixed Conditionals, Passive Voice, Reported Speech |
| **Tier VIII** | Advanced Mastery | Modal Verbs, Gerunds vs Infinitives, Relative Clauses, Question Formation, Negation, Sentence Structure, Phrasal Verbs |

Additional Trail tools:
- **Live Topic Search**: Filter across topic titles, descriptions, and definitions.
- **Curriculum Progress Bar**: Persists mastered topics locally in your browser.
- **Custom Learning Path Generator**: Enter any goal (e.g., *"Job interviews"*, *"IELTS Task 2 writing"*, *"Client emails"*, *"Travel speaking"*) to curate a focused 8–12 topic roadmap—instantly offline via keyword matching, or dynamically curated via Gemini 3.5 Flash-Lite if an API key is set.

---

### 3. Interactive Lesson Studio
Clicking any topic card opens a dedicated study sheet featuring:
- **5 Study Tabs**:
  1. **Overview**: Clear definition and a quick rule highlight.
  2. **Core Rules**: Numbered key grammar principles.
  3. **Examples**: Real-world model sentences.
  4. **Common Traps**: Side-by-side incorrect vs. correct comparisons with explanations.
  5. **Interactive Drill**: Fill-in-the-blank exercises with smart answer normalization and instant feedback.
- **Listen (Text-to-Speech)**: Uses the browser's Web Speech API (`speechSynthesis`) to read the current lesson section aloud.
- **Mark Complete**: Saves mastery status for the lesson.
- **Drill in Arena**: Automatically matches the lesson to relevant Arena question categories and launches a targeted quiz session.
- **Apply to a Real-World Scenario**: Type any everyday context (e.g., *"Writing a formal email"*) to generate a tailored scenario prompt (powered by Gemini 3.5 Flash-Lite when enabled, or an offline model pattern & rule reminder).
- **Previous / Next Stepping**: Navigate sequentially through all 35 lessons.

---

### 4. The Arena (Smart-Shuffle Quiz Engine)
An archival torn-paper multiple-choice quiz environment designed for speed, retention, and zero repetition:

- **Difficulty Rulesets**:
  - **Easy**: Infinite lives (`∞`), untimed.
  - **Medium** *(Default)*: 3 heart-lamp lives, untimed.
  - **Hard**: 5-minute (`05:00`) countdown timer + 3 lives (timer pauses cleanly if you open Settings or the Grammar Coach).
- **Custom Session Length**: Choose presets (`10`, `20`, `30`, `50`, `All`), step by `±5`, or enter a custom count.
- **Topic Filter Dropdown**: Searchable multi-select checklist showing exact question counts per category, plus **Select All** and **Clear** controls.
- **Cross-Session Smart-Shuffle**:
  - Tracks seen questions across browser sessions using compact FNV-1a hashes stored in `localStorage`.
  - Always deals unseen questions first; once every question in the selected pool has been seen, it automatically resets that pool for a fresh zero-repeat cycle.
  - Includes in-session **Shuffle** (re-deals remaining unanswered slots), **Restart Set** (replays the current question set from Question 01), and **Reset History** in Settings.
- **Instant Inline Feedback**: Reveals whether your choice is right or wrong along with a grammar rule explanation. On mistakes, a one-click **"Still confused? Ask Grammar Coach →"** button sends the exact question to the coach drawer.
- **End-of-Session Report**:
  - Final score and accuracy percentage.
  - Per-topic accuracy progress bars.
  - **Practice My Mistakes**: Immediately launches a *Mistake Recovery Drill* (with infinite lives) containing only the questions you missed.
  - **View Explanations**: Expandable review log of every missed question, your choice, the correct answer, and the rule explanation.

---

### 5. Grammar Coach (Offline + Optional Gemini AI)
A slide-over assistant drawer accessible from both **The Trail** and **The Arena**:
- **Offline Mode (Default)**: Matches your question to the 35 built-in grammar topics, explains Arena mistakes using question explanations and rule memory hooks, and provides quick grammar guidance with zero external API calls.
- **Live AI Mode (Optional)**: When a Google AI Studio key is added in Settings, the coach uses `gemini-3.5-flash-lite` to provide 3-point mistake breakdowns, personalized Q&A, custom Trail paths, and scenario MCQs.

---

### 6. Speaking Exchange Studio (Live P2P WebRTC)
An invite-only peer-to-peer practice room built on **PeerJS** (`peerjs@1.5.2`):
- **Video & Audio Calls**: Generates a unique Room ID and one-click `?room=<id>` invite link. Opening an invite URL automatically pre-fills your partner's Room ID.
- **Live Notes & Chat**: Send vocabulary and grammar notes over the P2P data channel—even if camera or microphone access is unavailable or blocked.
- **Media Controls**: Toggle microphone and camera on/off at any time.
- **Speaking Prompts**: Built-in rotating conversation prompts tied to grammar targets (e.g., Simple Past, Conditionals, Sequence Words, Modal Verbs).
- **Privacy**: Direct peer-to-peer connection with zero video recording.

---

## Question Bank & Coverage

The built-in fallback bank in `index.html` contains **5,257 multiple-choice questions** across **28 categories**, including:

- **Grammar & Structure**: Conditionals, Tenses, Articles, Articles & Quantifiers, Relative Clauses, Gerunds vs. Infinitives, Causatives, Active vs. Passive Voice, Reported Speech, Modals, Question Tags, Prepositions, Connectors & Linking Words, Adjectives & Adverbs, Comparatives & Superlatives, Countable vs. Uncountable Nouns, Phrasal Verbs, Collocations, Expressing Hypotheticals, Past Perfect, Subject-Verb Agreement
- **Conversational & Spoken English**: Making Suggestions & Offers, Greeting & Introductions, Agreeing & Disagreeing, Asking for Clarification, Intonation, Sentence Stress, Connected Speech

---

## Getting Started

No installation, bundler, or backend server is required.

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/ibu112/english_learn_practice.git
   cd english_learn_practice
   ```
2. **Open `index.html`** directly in any modern browser, or serve it with any static file server (recommended if testing camera/microphone permissions in the Speaking Exchange Studio):
   ```bash
   npx serve .
   # or
   python -m http.server 8000
   ```

> **Note:** WebRTC camera/microphone access in the Speaking Exchange Studio requires `https://` or `localhost` in most browsers.

---

## Optional Configuration

### External `questions.js` Override
`index.html` attempts to load `<script src="questions.js"></script>` before falling back to the built-in 5,257-question bank. To supply your own custom question set, place a `questions.js` file next to `index.html` defining a global `questions` array:

```js
const questions = [
  {
    q: "She ______ to the office every morning.",
    options: ["walk", "walks", "walking", "walked"],
    correct: 1, // 0-based index of the correct option
    category: "Tenses",
    explanation: "Third-person singular subjects take -s in the Simple Present."
  }
];
```

### Gemini 3.5 Flash-Lite API Key
1. Click the **Settings (`tune`)** icon in the top-right bar of **The Trail**.
2. Paste a Google AI Studio API key (`AIza...`), optionally click **Test Key** to verify connectivity, and click **Save Key**.
3. The key is saved exclusively in your browser's `localStorage` and can be cleared at any time.

---

## Keyboard Shortcuts

Available while active in **The Arena** (when no modal, dropdown, or text input is focused):

| Key | Action |
| :--- | :--- |
| `A` / `B` / `C` / `D` or `1` / `2` / `3` / `4` | Select option A–D |
| `Enter` or `→` | Advance to Next question (or open Results when finished) |
| `←` | Go to Previous question |
| `Esc` | Close open modals, dropdowns, or the Grammar Coach drawer |

---

## Browser Storage & Privacy

All user progress and preferences are stored locally in your browser's `localStorage`:

| Key | Purpose |
| :--- | :--- |
| `em_completed_lessons` | Array of mastered Trail lesson IDs (`1`–`35`) |
| `em_seen_qs` | FNV-1a hashes of seen Arena questions for Cross-Session Smart-Shuffle |
| `em_gemini_key` | Optional Gemini API key (never sent anywhere except Google's Gemini API when configured) |

---

## Tech Stack

- **Core**: Vanilla HTML5, CSS3, and ES6+ JavaScript (single-file architecture in `index.html`)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) (CDN) + custom archival paper/cardstock CSS & SVG grain textures
- **Typography & Icons**: Google Fonts (`Fraunces`, `Plus Jakarta Sans`, `JetBrains Mono`) & Material Symbols Outlined
- **Real-Time P2P**: [PeerJS](https://peerjs.com/) (`v1.5.2`) over WebRTC
- **Speech**: Browser Web Speech API (`window.speechSynthesis`)
- **Optional AI**: Google Generative Language API (`gemini-3.5-flash-lite`)
