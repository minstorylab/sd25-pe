# Seedance 2.5 Prompt Engineering Skill

A reusable `SKILL.md` for reviewing, improving, and optimizing prompts for **Seedance 2.5**.

## Source

This skill is adapted from the **official Dreamina Seedance 2.5 Prompt Writing Guide**.

The original guide has been reorganized into a reusable skill format so it can be used more conveniently with ChatGPT, Codex, and other AI assistants.

This repository is an independent community resource and is not an official Dreamina repository.

## Get the skill

### For no-code users — ChatGPT

If you don't code, the easiest way is to save the skill manually in ChatGPT.

1. Download or open the `SKILL.md` file from this repository.
2. Copy the full content of `SKILL.md`.
3. In ChatGPT, create a new custom skill and paste the content into it.
4. Name the skill:

```text
sd25-pe
```

5. Save it.

You can then use the skill whenever you want to optimize a Seedance 2.5 prompt.

For example:

```text
@sd25-pe

Optimize this prompt for Seedance 2.5:

Create a 15-second animated shooter game trailer...
```

You can also ask it to focus on specific problems:

```text
@sd25-pe

Review this prompt for:
- pacing
- camera continuity
- reference consistency
- action logic
- shot transitions

Then rewrite the full prompt.
```

This method requires **no terminal, NPX, or coding knowledge**.

---

### For users comfortable with code

You can install the upstream skill package directly with NPX:

```bash
npx --yes skills@latest add \
  "https://arkdocs-en.tos-ap-southeast-1.volces.com/skills/" \
  --skill sd25-pe \
  --yes
```

Then invoke the skill using the syntax supported by your AI client. For example, in Codex:

```text
$sd25-pe

Optimize your prompt here...
```

Invocation syntax may differ between clients.

## About Seedance 2.5 prompting

Dreamina Seedance 2.5 supports both text-only video generation and generation using:

- Image references
- Video references
- Audio references
- Multiple reference materials
- Existing video editing

A useful prompt structure is:

```text
What you want to generate
+ reference materials
+ event progression
+ visual treatment
+ camera direction
+ audio requirements
```

Start by clearly stating what you want to generate, then add reference materials, event progression, visual treatment, camera behavior, and audio instructions as needed.

## What this skill helps with

The skill can help improve:

- Prompt structure
- Reference usage
- Character consistency
- Camera movement
- Shot continuity
- Event progression
- Action logic
- Timing and pacing
- Scene transitions
- Visual treatment
- Audio instructions
- Multi-shot prompts
- Video editing prompts

## Example

```text
@sd25-pe

Create a 15-second animated shooter game trailer.

@Image1 = main hero
@Image2 = weapon
@Image3 = enemy
@Image4 = arena

Make the pacing extremely fast, but keep the action visually coherent.
Add game-style weapon switching, UI prompts, and cinematic camera transitions.
```

The skill can then review the prompt and restructure it using the Seedance 2.5 prompt-writing guidance.

## Credits

The core prompt-writing guidance comes from the **official Dreamina Seedance 2.5 Prompt Writing Guide**.

This repository packages and restructures that guidance into a reusable `SKILL.md` format for easier use with ChatGPT, Codex, and similar AI workflows.

## Disclaimer

Seedance and Dreamina are products or trademarks of their respective owners.

This repository is an independent community resource and is not affiliated with or endorsed by Dreamina.
