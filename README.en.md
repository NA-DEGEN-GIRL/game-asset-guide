# Game Asset Guide

[한국어](README.md) · **English**

Use an AI agent to **create game assets or review RPG balance**. Choose a repository based on what you want to do.

- **Create assets** — Start with [3d-asset-auto][3d] for 3D models, animation, and visual effects (VFX), or [game-audio-auto][sound] for sound effects, dialogue, and music.
- **Review game design and playtests** — Use [game-dev-skills][dev] to assess progression, combat difficulty, and how rewards affect the player's next choice.
- **Connect optional tools** — Use [AI Account Hub][hub] to create or analyze images, video, and sound, or [comfy-bridge][bridge] to run models on your GPU server.

[Repositories and skills](#repositories-and-skills) · [Workflow](#workflow) · [Hub and Bridge](#hub-and-bridge) · [Example requests](#example-requests)

## Repositories and skills

A **skill** gives the agent instructions for choosing tools and checking its work. Each row links to the skill's guide or instructions and the repository that contains it.

| Skill and repository | What it does and what you get |
| --- | --- |
| [`3d-assets`][model]<br>[3d-asset-auto][3d] | Create props and characters. Add a skeleton and animate the model if needed. Get a **GLB and editable source files**. |
| [`game-vfx`][vfx]<br>[3d-asset-auto][3d] | Build spells, trails, and impacts for your game's renderer. Get the **shaders, particles, and playback code** the effect needs. |
| [`game-audio`][audio]<br>[game-audio-auto][sound] | Create or edit sound effects, ambience, dialogue, and music. Get **WAV and OGG files**, with loop points and cue timing where relevant. |
| [`rpg-balance-review`][balance]<br>[game-dev-skills][dev] | Review leveling pace, combat difficulty, and opportunities to choose gear and abilities in an action RPG. Get **findings backed by evidence and a change to test**. |

**Getting started?** Follow the [3D and VFX quick start][3d-start], [audio setup guide][audio-start], or [game development skill setup guide][dev-start]. [game-dev-skills][dev] currently includes one skill, `rpg-balance-review`. You only need to copy or link that folder.

Type `$` before the skill name in chat to call it. For help with production skills, try `$3d-assets help`, `$game-vfx help`, or `$game-audio help`. Asking for help alone won't start production or trigger paid calls.

| Supporting tool | When to connect it |
| --- | --- |
| [**AI Account Hub**][hub]<br>[Quick start][hub-start] | Use your connected accounts to generate images, video, and sound or to analyze recordings and footage. [Explore Hub skills][hub-skills] |
| [**comfy-bridge**][bridge]<br>[Try without a GPU][bridge-test] | Run mesh generation, rigging, or segmentation jobs on your GPU server. You can also extract motion from video or generate it from text. |

## Workflow

You can request either task independently. A balance review can start with design notes, even before you have a playable build.

![The top path shows the agent selecting skills, creating assets, and checking them for delivery. The bottom path shows how design notes or gameplay evidence inform an RPG balance review and the next experiment.](assets/workflow.en.svg)

### Asset creation

1. **Describe what you want.** Tell the agent what you're making and where it will be used. For standalone files, name the format. For game integration, identify the project and tell the agent when the asset should appear or play.
2. **Share what you already have.** Provide any models, artwork, footage, or recordings. Point out what to keep and what to change so the agent can fill in what's missing.
3. **The agent builds the assets.** When combining assets, the agent aligns scale, attachment points, and timing. If an effect and sound should play only on a hit, the agent connects both to the game's hit detection.
4. **The agent checks the result.** It inspects models and motion from several angles, plays effects at gameplay scale and speed, and listens for audible loop seams and sounds that fall out of sync with the visuals.
5. **Get the files or see the result in the game.** Standalone delivery includes editable sources and playback information. For integration, the agent tests the target project to check that effects and sounds play only when they should.

### RPG balance review

1. **State the decision.** You might be deciding whether to adjust leveling speed or give players more time to dodge an attack.
2. **Share the evidence that fits the question.** Design notes or code can show when an ability becomes available. To check when players actually used it, share gameplay footage or event logs.
3. **Use the findings to choose a test.** The agent separates observations from possible explanations and suggests what to record or change to resolve open questions. A review leaves game files and settings untouched.

## Hub and Bridge

The dashed lines in the diagram mark optional connections to **AI Account Hub (Hub)** and **comfy-bridge (Bridge)**. You can edit a GLB in Blender or trim a WAV file without either service.

### Preparing references and reviewing results

Use `hub-imagegen` and `hub-videogen` for reference images and footage, `hub-audio-understanding` to compare recordings, and `hub-video-understanding` to check motion and audio timing in a video.

If the current chat already has a tool that can handle the request, Hub skills use it first. To use the accounts you've connected to Hub, add **“via Hub MCP”** to your request.

### Creating and editing sound

Effects, ambience, and instrumental music default to `hub-soundgen`. When you ask for a sound effect alongside visuals, `game-vfx` can call it directly. For editing or loop checks, `game-audio` imports the resulting WAV. Dialogue and songs with vocals default to ElevenLabs.

### Running models on your GPU server

`3d-assets` uses Bridge to send jobs to your server. It can turn a reference image into a 3D model or get a first pass at a rig or motion clip, then refine the result in Blender.

Bridge is the client that submits jobs and retrieves the results. You supply a compatible [Comfy3D gateway][gateway], ComfyUI nodes, and models. [Local dialogue][speech] requires a Bridge version with the `speech` command and a speech worker.

## Example requests

Mention any upload restrictions or spending limits in your request.

### Single tasks

To call a specific skill, start your request with `$skill-name`.

| Task | Example request |
| --- | --- |
| New 3D prop | `$3d-assets` Make a kerosene lantern from the attached drawing. It should be 30 cm tall including the handle. Give me the GLB and editable source. |
| Character edit | `$3d-assets` Add a two-second wave to this character GLB. Keep the existing walk and run clips intact. |
| Visual effect | `$game-vfx` In this project, make a green ring spread out from the character's feet when healing succeeds. Keep the health bar visible from the default camera. |
| Ambience edit | `$game-audio` Pick a section of this rain recording without thunder and turn it into a 20-second loop. Check that the seam is inaudible over three repeats. |
| Gameplay review | `$hub-video-understanding` Find the moments in this gameplay recording where footsteps are out of sync with the feet hitting the ground. Give me timestamps. |
| RPG balance review | `$rpg-balance-review` From these logs, count the players who unlocked the dodge ability and reached the next fight. How many of them used it in that fight? Count unlocks and uses separately. |

### Combined tasks

You can describe a whole scene without naming every skill. The agent picks the skills and coordinates their work.

**Add effects and audio to an existing model**

> Keep this portal model. While it's open, loop a swirl of light and a low hum. If I reopen it before it finishes closing, make sure the hum doesn't overlap itself.

- **How it works.** The portal's open or closed state controls both the swirl from `game-vfx` and the loop from `game-audio`.
- **What to check.** Reopening the portal as it closes should leave one swirl and one hum playing.

**Build a model, animate it, and add impact effects**

> Make a two-handed hammer and an overhead swing. Give the swing a blue trail and a whoosh. Only throw up stone chips and play a heavy thud when the hammer hits the stone floor.

- **How it works.** `3d-assets` makes the hammer and swing, `game-vfx` traces the hammerhead's path, and `game-audio` keeps the whoosh and thud in separate files. The same collision event triggers both the chips and the thud.
- **What to check.** On a miss, only the trail and whoosh should play.

**Check whether players have time to dodge the hammer**

> Players say the boss's hammer slam is hard to dodge. Use this footage and combat log to measure the time from the first visible warning to the damage check. How could we test whether an earlier warning helps?

- **How it works.** `hub-video-understanding` finds the first visible warning in the footage. `rpg-balance-review` compares that timestamp with the damage check in the log. If the timelines can't be aligned, the agent explains what information is missing.
- **What to test.** Move the warning effect earlier and keep the swing speed the same. Compare the two versions to see when players start dodging and how often they succeed.

[3d]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto
[3d-start]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/QUICKSTART.en.md
[model]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/3d-assets/references/user-guide.en.md
[vfx]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/game-vfx/references/user-guide.en.md
[sound]: https://github.com/NA-DEGEN-GIRL/game-audio-auto
[audio-start]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/execution-setup.md
[audio]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/SKILL.md#choose-the-tool
[speech]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/local-voices.md
[dev]: https://github.com/NA-DEGEN-GIRL/game-dev-skills
[dev-start]: https://github.com/NA-DEGEN-GIRL/game-dev-skills/blob/main/README.en.md#using-a-skill
[balance]: https://github.com/NA-DEGEN-GIRL/game-dev-skills/blob/main/.agents/skills/rpg-balance-review/SKILL.md
[hub]: https://github.com/NA-DEGEN-GIRL/ai-account-hub
[hub-start]: https://github.com/NA-DEGEN-GIRL/ai-account-hub#quick-start
[hub-skills]: https://github.com/NA-DEGEN-GIRL/ai-account-hub#included-skills
[bridge]: https://github.com/NA-DEGEN-GIRL/comfy-bridge
[bridge-test]: https://github.com/NA-DEGEN-GIRL/comfy-bridge#try-it-without-a-gpu
[gateway]: https://github.com/NA-DEGEN-GIRL/comfy-bridge/blob/main/docs/protocol.md#gateway-contract
