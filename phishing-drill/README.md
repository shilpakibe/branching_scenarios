# Terraforge Phishing Drill

**Skill trained:** attention and impulse control when reading email  
**▶ Play:** https://shilpakibe.github.io/branching_scenarios/phishing-drill/ (Marathi version planned)

![Terraforge Phishing Drill start screen](images/screenshot.png)

## The scenario

The learner starts inside a work inbox at Terraforge, a fictional mining group that lost millions to two phishing attacks this year. Every action button stays locked for 4 seconds. A Zen Meter shows the learner's impulse, and a Risk gauge shows what the company stands to lose. One urgent email is genuine. One phish is polite, familiar and typo-free. A "Second Thought" voice asks what to look for, and reveals the cue only after a second miss.

## Design decisions

These are the same notes the learner can open with the **Design Notes** button.

- **Classify with the real buttons.** Learners report, delete or keep from the email itself, the same actions they have at work. Practising the real action makes it the reflex.
- **A 4-second pause before any action.** Phishing works by rushing people. The locked buttons make the pause physical; the Zen Meter shows learners their own impulse.
- **Two gauges.** Risk shows what Terraforge stands to lose; Zen shows the learner's state. Fewer elements, less split attention (Mayer's coherence principle).
- **One voice for all feedback.** Second Thought asks what to notice and only reveals after a second miss, so learners find the cue themselves.
- **A genuine email that sounds urgent.** Without it, learners learn "urgent means phish" and start blocking customers.
- **A spear phish with no obvious mistakes.** "Ramona" is warm, uses a real detail and has no typos. Polite and familiar is the emotional trap.
- **The clone copies an email the learner already trusted.** Seeing the original first lets learners compare, which is how clones are caught.
- **Find every indicator that is really there.** Each phish holds only the 3 to 5 clues it would naturally have, so learners build judgement, not a checklist.
- **Missing one phish matters.** One failure earns a second chance on a fresh email; two go to a workshop. No retake loop.
- **Start in the inbox.** No theory screens.

## Logic diagrams and design assets

See the [design folder](design/) for the branching logic diagram and other design files.

## Built with Claude and Gemini

- **My part:** the content, draft storyboard, GUI wireframes and a checklist for identifying phishing emails. This includes the 4-second pause, the Risk and Zen meters and the second-chance rule.
- **Gemini:** researched phishing tactics and red flags, which fed the content and the indicator checklist.
- **Claude and Gemini:** fine-tuned the content and wrote the fictitious phishing emails and indicators from my storyboard and checklist.
- **Claude:** assembled everything and built the course in HTML, CSS and JavaScript.
- **Phase 2:** a full Marathi version. The language switch is already in place.

Full breakdown: [AI-assisted process](../docs/ai-assisted-process.md).

[← Back to all samples](../README.md)
