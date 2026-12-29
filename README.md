# Get to done

Seven steps for walking into a messy business and getting something real finished. They work with a pen, or with an AI agent.

I've spent my career building systems for businesses that run on people, places and paperwork. These are the steps I keep coming back to.

## Try the strategy test first

It takes two minutes. Take each line of your plan and say the opposite out loud.

> **"We'll delight our customers."**
> Opposite: "We'll annoy our customers." Nobody would choose that. It's a **to-do**, not a strategy.
>
> **"We'll fix the back office before the website."**
> Opposite: "We'll fix the website first." Plenty of smart people would choose that. It's a **choice**.

If nobody would argue for the other option, it isn't a strategy. It's a to-do. To-dos still matter. They just don't tell anyone what you decided.

The test comes from Roger Martin's essay, [Is the Opposite of Your Choice Stupid on Its Face?](https://rogerlmartin.substack.com/p/2020-10-12_is-the-opposite-of-your-choice-stupid-on-its-face-5b247ffd7f94html)

## The seven steps

| | Step | You're done when |
|---|---|---|
| 1 | [Sit with the people doing the work](templates/1-how-work-flows.md) | You can draw how the work flows, and they agree with the drawing |
| 2 | [Agree on the outcome, and what done looks like](templates/2-what-done-looks-like.md) | Everyone would call the same thing finished |
| 3 | [Get the facts straight](templates/3-the-facts.md) | Two people ask the same question and get the same answer |
| 4 | [Lay out the ways to get there, then choose](templates/4-options-and-choice.md) | A smart person could argue for the option you turned down |
| 5 | [Tell the story until it makes sense to everyone](templates/5-tell-the-story.md) | People can explain the plan, and their part in it, without you |
| 6 | [Ship one piece, measured from day one](templates/6-first-piece.md) | The team has stopped using the old way, and you can see if it worked |
| 7 | [Hand off the routine, own the number, widen](templates/7-hand-off-and-own.md) | The number holds without you watching it daily |

See all seven filled in for [a made-up window cleaning company](examples/fern-and-ladder.md).

## Use it

**On paper.** Copy a template and fill it in. Each one is a page. Skip what doesn't help.

**With an AI agent.** There are two skills, written as plain text files:
- [`strategy-test`](skills/strategy-test/SKILL.md) checks a plan, line by line.
- [`get-to-done`](skills/get-to-done/SKILL.md) asks you the questions and fills in the templates with you.

For Claude Code, run this from your project's folder:

```bash
git clone https://github.com/tmawsr/get-to-done /tmp/get-to-done
mkdir -p .claude/skills
cp -r /tmp/get-to-done/skills/* .claude/skills/
cp -r /tmp/get-to-done/templates .claude/skills/get-to-done/
```

Then ask it to "run the strategy test on this plan" or "walk me through get to done". Using something else? Paste the skill file into the chat, followed by your plan.

## Make it yours

Change the words, drop steps, add your own. If a step didn't survive a real business, open an issue and tell me what happened. That's the feedback I want most.

MIT license. Made by [Tom Schneider](https://www.tom-ideas.com/).
