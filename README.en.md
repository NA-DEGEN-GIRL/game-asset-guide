# Game Asset Guide

[한국어](README.md) · **English**

Use an AI agent to create **3D models and animations, visual effects (VFX), and audio** for games. You can start from scratch, edit existing assets, or connect several assets to the same gameplay event.

[Repositories and skills](#repositories-and-skills) · [Workflow](#workflow) · [Hub and Bridge](#hub-and-bridge) · [Example requests](#example-requests)

## Repositories and skills

A **skill** gives the agent instructions for choosing tools and checking the result. Choose one of the three production skills below or combine them based on what you want to make.

| Repository | Skills and deliverables |
| --- | --- |
| [**3d-asset-auto**][3d]<br>[Quick start][3d-start] | [`3d-assets`][model] creates props and characters, rigs them and animates them as needed. You get a **GLB and editable source files**.<br>[`game-vfx`][vfx] creates effects for your game's renderer. You get the **shaders, particles, playback code** and other resources the effect needs. |
| [**game-audio-auto**][sound]<br>[Setup][audio-start] | [`game-audio`][audio] creates and edits sound effects, ambience, dialogue and music. You get **WAV and OGG files**, with loop points and cue timing where relevant. |

Connect these **supporting tools** as needed to prepare references, run AI models or review results.

| Repository | Role |
| --- | --- |
| [**ai-account-hub**][hub]<br>[Quick start][hub-start] | Connects AI accounts and tools. [Hub skills][hub-skills] generate images, video and sound, and analyze recordings and footage. |
| [**comfy-bridge**][bridge]<br>[Try without a GPU][bridge-test] | A client that sends mesh generation, rigging, segmentation and motion jobs to the [Comfy3D gateway][gateway] on your GPU server and retrieves the results. |

In a chat with the skills installed, try `$3d-assets help`, `$game-vfx help` or `$game-audio help`. Asking for help alone won't start production or trigger paid calls.

## Workflow

![An agent picks the 3D, VFX and audio skills needed for the request. AI Account Hub and comfy-bridge provide optional support. The agent reviews the results for file delivery or integration into the game.](assets/workflow.en.svg)

1. **Define the goal and where the asset will be used.** Describe what players should see or hear and when. For standalone files, specify the format. For game integration, identify the project and the conditions that should trigger playback.
2. **Start with what you have.** Review existing models, artwork, footage, recordings and project files. Decide what to keep, what to change and what needs to be made from scratch.
3. **Choose the skills you need.** For a single asset, work directly on that file. When combining assets, agree on scale, attachment points and timing. If the result depends on player actions, let the game decide when to trigger the effects and sounds.
4. **Review under the intended conditions.** Inspect models and motion from several angles. Watch effects at gameplay scale and speed. Listen to sounds, check loop boundaries and compare audio timing with the picture.
5. **Deliver files or integrate them into the game.** For standalone assets, include editable sources and playback instructions. For integration, test the result in the target project both when a cue should play and when it should stay off.

## Hub and Bridge

The dashed lines show optional connections. The agent passes files between tools. You can edit an existing GLB in Blender or trim a WAV without either service.

- **References and review.** Use `hub-imagegen` and `hub-videogen` to create reference material, `hub-audio-understanding` to compare recordings, and `hub-video-understanding` to check motion and audio timing in footage. Hub skills prefer a tool in the current chat when it can handle the request. Say “via Hub MCP” to use your connected Hub accounts.
- **Sound generation and editing.** Effects, ambience and instrumental music default to `hub-soundgen`. When you ask for a sound effect with your visuals, `game-vfx` can use it directly. For editing and loop checks, `game-audio` imports the resulting WAV. Dialogue and songs with vocals default to ElevenLabs.
- **Inference on your server.** Through `comfy-bridge`, `3d-assets` can generate a mesh from a reference image or get a first pass at a rig or motion clip, then refine the result in Blender. You supply a compatible Comfy3D gateway, ComfyUI nodes and models. [Local dialogue][speech] requires a Bridge version with the `speech` command and a speech worker.

## Example requests

Describe **what you want, what you already have and how to check the result**. Include any constraints, such as upload restrictions or spending limits.

### Single tasks

| Task | Example request |
| --- | --- |
| New 3D prop | `$3d-assets` Make a kerosene lantern from the attached drawing. It should be 30 cm tall including the handle. Give me the GLB and editable source. |
| Character edit | `$3d-assets` Add a two-second wave to this character GLB. Keep the existing walk and run clips intact. |
| Visual effect | `$game-vfx` In this project, make a green ring spread out from the character's feet when healing succeeds. Keep the health bar visible from the default camera. |
| Ambience edit | `$game-audio` Pick a section of this rain recording without thunder and turn it into a 20-second loop. Check that the seam is inaudible over three repeats. |
| Gameplay review | `$hub-video-understanding` Find the moments in this gameplay recording where footsteps are out of sync with the feet hitting the ground. Give me timestamps. |

### Combined tasks

**Add effects and audio to an existing model**

> Keep this portal model. While it's open, loop a swirl of light and a low hum. If I reopen it before it finishes closing, make sure the hum doesn't overlap itself.

Drive the swirl from `game-vfx` and the loop from `game-audio` with the same portal state. Reopen it mid-transition and check for duplicate effects or overlapping audio.

**Build a model, animate it and add impact effects**

> Make a two-handed hammer and an overhead swing. Give the swing a blue trail and a whoosh. Only throw up stone chips and play a heavy thud when the hammer hits the stone floor.

After `3d-assets` prepares the hammer and swing, `game-vfx` traces the hammerhead's path. `game-audio` keeps the whoosh and the thud in separate files. Trigger the chips and thud from the same collision event and check that neither plays on a miss.

[3d]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto
[3d-start]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/QUICKSTART.en.md
[model]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/3d-assets/references/user-guide.en.md
[vfx]: https://github.com/NA-DEGEN-GIRL/3d-asset-auto/blob/main/.agents/skills/game-vfx/references/user-guide.en.md
[sound]: https://github.com/NA-DEGEN-GIRL/game-audio-auto
[audio-start]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/execution-setup.md
[audio]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/SKILL.md#choose-the-tool
[speech]: https://github.com/NA-DEGEN-GIRL/game-audio-auto/blob/main/.agents/skills/game-audio/references/local-voices.md
[hub]: https://github.com/NA-DEGEN-GIRL/ai-account-hub
[hub-start]: https://github.com/NA-DEGEN-GIRL/ai-account-hub#quick-start
[hub-skills]: https://github.com/NA-DEGEN-GIRL/ai-account-hub#included-skills
[bridge]: https://github.com/NA-DEGEN-GIRL/comfy-bridge
[bridge-test]: https://github.com/NA-DEGEN-GIRL/comfy-bridge#try-it-without-a-gpu
[gateway]: https://github.com/NA-DEGEN-GIRL/comfy-bridge/blob/main/docs/protocol.md#gateway-contract
