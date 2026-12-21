
# Branching Scenarios

Interactive, branching-scenario learning prototypes for behaviour change. 
They showcase my approach as a learning strategist: needs analysis, branching logic, feedback design and learner decision points. They also show how LLMs can be used across ADDIE, from analysis and design to development, while the instructional decisions stay with the designer. The visuals are kept functional on purpose, so the design thinking stays front and center. Final visual polish would follow a team's brand guidelines.

**▶ Play them live:** https://shilpakibe.github.io/branching_scenarios/

| Sample | Skill trained | Play | Design write-up |
|---|---|---|---|
| **Anton at the Front Desk** | Emotional intelligence and self-regulation in a live customer conflict | [Open](https://shilpakibe.github.io/branching_scenarios/anton-front-desk/) | [Read](anton-front-desk/README.md) |
| **Terraforge Phishing Drill** | Attention and impulse control when reading email | [Open](https://shilpakibe.github.io/branching_scenarios/phishing-drill/) | [Read](phishing-drill/README.md) |

---

## Sample 1: Anton at the Front Desk (emotional intelligence)

![Anton at the Front Desk start screen](anton-front-desk/images/screenshot.png)

A patient coordinator faces Anton, a father whose daughter's neurology appointment was deleted. The learner has 10 seconds to respond. Answering in under 3 seconds counts as a reaction, not a response. Two meters track both people: Anton's anxiety and the learner's own pulse. Anton's face briefly shows worry, and he mutters a hidden cue. A reflection screen asks what the learner noticed before revealing it: this is fear, not anger.

## Sample 2: Terraforge Phishing Drill (attention and impulse control)

![Terraforge Phishing Drill start screen](phishing-drill/images/screenshot.png)

The learner starts inside a work inbox. Every action button stays locked for 4 seconds. A Zen Meter shows the learner's impulse, and a Risk gauge shows what the company stands to lose. One urgent email is genuine. One phish is polite, familiar and typo-free. A "Second Thought" voice asks what to look for, and reveals the cue only after a second miss. A Marathi version is planned.

## Same principles, different problems

Anton trains regulation in a live human conflict. Terraforge trains attention in a quiet, solo task. One reads faces; the other reads details. Yet both share the same mechanics:

- Start in the middle of the action, with no theory screens.
- A forced pause before acting.
- A meter for the learner's own state, not just the outcome.
- EQ traps: answers that sound polite but help no one.
- A guide that asks what to notice, never gives the answer.
- A **Design notes** button explaining the reasoning behind each element.

HTML prototypes run in any browser with nothing to install, so anyone can test the full flow in seconds. I design and build in Articulate Storyline 360 and other authoring tools, and I can rebuild these same experiences in whichever tool a team uses.

## LLM Support

I designed both scenarios from my professional experience: the design approach, draft storyboards, GUI wireframes and the behaviour-change mechanics such as the pulse, anxiety and risk meters. I took LLM assistance to fine-tune the language and write the fictitious phishing emails and distractors. Gemini for research on phishing tactics and red flags. Claude to assemble everything and built both courses in HTML.

Full breakdown: **[AI-assisted process](docs/ai-assisted-process.md)**.

## Run locally

1. Download or clone this repository.
2. Open `anton-front-desk/index.html` or `phishing-drill/index.html` in Chrome or Edge.
3. For Anton, turn your sound on. The characters speak.
4. Click **Design notes** (top right) at any time to see why each element exists.
5. Play twice. Choices shuffle, and different answers lead to different endings.

Each sample is a single self-contained HTML file with no build step. Fonts load from Google Fonts; everything else works offline.

## Repository structure

```
index.html                  Landing page (GitHub Pages)
anton-front-desk/
  index.html                The playable scenario
  README.md                 Design and AI write-up
  design/                   Logic diagrams and design assets
  images/                   Screenshots
phishing-drill/             Same layout as above
docs/ai-assisted-process.md How the LLMs were used
```

## Disclaimer

Terraforge, Anton and all people, companies, email addresses and domains in these samples are fictional and used for training purposes only.

## License

© 2026 Shilpa Kibe. Licensed under [CC BY-NC-ND 4.0](LICENSE): you may view and share these samples with credit, but not use them commercially or publish modified versions.
