# Game Asset Guide

[한국어](README.md) · **English**

For a hammer strike, [`3d-assets`][model] makes the hammer and its swing, [`game-vfx`][vfx] draws the trail, and [`game-audio`][audio] makes the sound of breaking stone. Ask for one part or describe the whole scene and use all three skills together.

![An agent picks the 3D, VFX and audio skills needed for the request. AI Account Hub and comfy-bridge provide optional support. The agent reviews the results for file delivery or integration into the game.](assets/workflow.en.svg)

The dashed lines show optional connections to **AI Account Hub** and **comfy-bridge**. The agent passes files between tools, so you can use either service independently.

## Where to start

| Repository and setup | What to use |
| --- | --- |
| [**3d-asset-auto**][3d]<br>[Quick start][3d-start] | Build and animate models with [`3d-assets`][model]. Create visual effects in your game's renderer with [`game-vfx`][vfx]. |
| [**game-audio-auto**][sound]<br>[Setup][audio-start] | Use [`game-audio`][audio] to create, edit and review effects, ambience, dialogue and music. |
| [**ai-account-hub**][hub]<br>[Quick start][hub-start] | Use [Hub skills][hub-skills] to generate images, videos and sounds, or analyze recordings and gameplay footage. |
| [**comfy-bridge**][bridge]<br>[Try without a GPU][bridge-test] | Send mesh generation, rigging, segmentation and motion jobs to [your server's gateway][gateway] and fetch the results. |

In a chat with the skills installed, try `$3d-assets help`, `$game-vfx help` or `$game-audio help`. Asking for help alone won't start production or trigger paid calls.

## One scene, three skills

> Make a two-handed hammer and an overhead swing for my character. Give the swing a blue trail and a whoosh. Only throw up stone chips and play a heavy thud when the hammer hits the stone floor.

1. **Prepare the model and animation.** If the effect needs a new hammer, `game-vfx` asks `3d-assets` to make it. Reuse an existing model and swing if available, and check that both hands stay on the grip.
2. **Follow the swing.** `game-vfx` traces the hammerhead's path. `game-audio` keeps the whoosh and the thud in separate files so the game can play them independently.
3. **Trigger the impact on contact.** Use the game's collision event to emit chips and play the thud at the point of contact with the stone floor. Play back both hits and misses at game speed. On a miss, only the trail and whoosh should play.

## When to use Hub and Bridge

- **References and review.** Use `hub-imagegen` and `hub-videogen` for images and footage, `hub-audio-understanding` to compare recordings, and `hub-video-understanding` to check sound against picture. Hub skills prefer a tool in the current chat when it can handle the request. Say “via Hub MCP” to use your connected Hub accounts.
- **Sound generation.** Effects, ambience and instrumental music default to `hub-soundgen`. When you ask for a sound effect with your visuals, `game-vfx` can use it directly. For editing and loop checks, `game-audio` imports the resulting WAV. Dialogue and songs with vocals default to ElevenLabs.
- **Inference on your server.** For example, `3d-assets` can send a reference image through `comfy-bridge` to TRELLIS.2, then refine the mesh in Blender. Bridge is a client. You supply a compatible Comfy3D gateway, ComfyUI nodes and models. [Local dialogue][speech] requires a Bridge version with the `speech` command and a speech worker.

Editing an existing GLB in Blender or trimming a WAV works without either service. Mention any upload restrictions or spending limits in your request.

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
