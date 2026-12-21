# Anton at the Front Desk

**Skill trained:** emotional intelligence and self-regulation in a live customer conflict  
**▶ Play:** https://shilpakibe.github.io/branching_scenarios/anton-front-desk/ (turn your sound on)

![Anton at the Front Desk start screen](images/screenshot.png)

## The scenario

A patient coordinator at a pediatric neurology clinic faces Anton, a father whose daughter's neurology appointment was deleted. The learner has 10 seconds to respond. Answering in under 3 seconds counts as a reaction, not a response. Two meters track both people: Anton's anxiety and the learner's own pulse. Anton's face briefly shows worry, and he mutters a hidden cue. A reflection screen asks what the learner noticed before revealing it: this is fear, not anger.

## Design decisions

These are the same notes the learner can open with the **Design notes** button.

1. **Timing measures how, not just what.** A correct response in the first 3 seconds earns only partial credit: Anton calms a little, but the learner's pulse rises, because they reacted instead of pausing.
2. **Two meters, two people.** Anton's face and Anxiety meter track his state; the Pulse meter tracks the learner's. The skill is self-regulation, not picking the right script.
3. **Defensive vs. placating.** Both raise Anton's anxiety equally, but a defensive answer raises the learner's pulse twice as fast. The placating option is the EQ trap: polite and corporate, but it gives the customer nothing.
4. **One consistent rule set.** Every decision follows the same scoring rules and options are shuffled, so position never gives the answer away.
5. **Notice before you respond.** During his first outburst Anton's face flickers to worry for one second, with a quiet line under his subtitle. The reflection asks what the learner noticed, then reveals both cues.
6. **Silence is a response too.** No answer in 10 seconds and Anton snaps "Are you even listening?" Freezing leaves the customer alone with the problem.
7. **End on reflection, not a score.** No percentage, no pass or fail. The meters and the learner's path are the result.
8. **Same structure, different emotion.** Escalations after defensive and placating answers share logic, but Anton feels attacked after one and dismissed after the other.
9. **Depth where learning happens.** The first decision has the deepest branching; the second tests whether patterns transfer.
10. **The face is the feedback.** Anton's expression changes with every choice, as in real life.
11. **One place to look.** All feedback appears in one inner-voice popup over Anton, with both meters still visible.

## Logic diagrams and design assets

See the [design folder](design/) for the branching logic diagram and other design files.

## Built with Claude and Gemini

- **My part:** the design approach, draft storyboard and GUI wireframes, based on my corporate experience. This includes the timed pause, the pulse and anxiety meters, the inner voice and the reflection ending.
- **Claude and Gemini:** fine-tuned the dialogue and wrote the answer options and EQ-trap distractors from my storyboard.
- **Claude:** assembled everything and built the course in HTML, CSS and JavaScript, including the spoken voices.

Full breakdown: [AI-assisted process](../docs/ai-assisted-process.md).

[← Back to all samples](../README.md)
