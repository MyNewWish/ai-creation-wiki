# MengTo/skills: Alderford game skills (README section and three SKILL.md files)

> Source: https://github.com/MengTo/skills (README.md and agent-skills/game-development/{game-vfx,character-rig,aaa-realism-persistence}/SKILL.md at commit e822e1e038c94172ed35ecf986c81249795bb7a8, 2026-12-21)
> Collected: 2026-12-22
> Published: unknown

> **Note:** MIT-licensed (Copyright (c) 2026 Meng To). The repository holds about 310 SKILL.md files; only the Alderford section of the README and the three Alderford SKILL.md files are snapshotted here. Reference files (references/*.md, scripts/) were read but not copied; the game-vfx references folder lists contact, creatures, render, spells, surfaces, verification and video. Star count not collected.

## README: Alderford section

## Alderford game skills

I spent 7 days building *Alderford*, an isometric ARPG. These are the three skills behind the spells, the characters and the work it took to make the world feel real.

1. [Game VFX](agent-skills/game-development/game-vfx/SKILL.md) — Study a spell in Muse Video 2, then build it in three.js. Make lightning travel through water and hit only the creatures touching it.
2. [Character Rig](agent-skills/game-development/character-rig/SKILL.md) — Rig Tripo3D characters in separate parts. Keep a sword in its grip, fit a troll’s armor and plant eight spider feet on a staircase.
3. [AAA Realism Persistence](agent-skills/game-development/aaa-realism-persistence/SKILL.md) — Play the same encounter, compare frames and fix what still looks wrong. Check the camera, lighting, rain, trees and water on the way back.


## Notes from references/video.md (paraphrased)

- A Muse Video 2 clip is treated as a motion study, not production pixels; the skill separates a clip used for design, an extracted texture used in production and a fully procedural implementation.
- Timing is measured with ffprobe (metadata and frame timestamps), then landmarks (last attached filament, travel path, first flash, broadest spread, decay, last residue) map to live parameters.
- Worked number: in a 30 fps study, a flash from frame 19 to just before frame 22 lasts 100 ms, six presentation intervals at 60 Hz.

---

## SKILL.md: game-vfx

---
name: game-vfx
description: Build realistic, interacting spells and combat effects in three.js, including translating Muse Video 2 motion studies into playable effects. Use when a strike must follow a weapon or a wet surface, elemental combinations must affect the right targets, or creature impacts, weather, light and sound must agree in live gameplay. Includes a runnable lightning and water example.
---

# Game VFX

Start with a fight someone can lose. Pick the skill, the target and the ground. Write the thing a player can do in a sentence. In Alderford you can put water under a pack, wait for the last wolf to step in and shock them with one cast. A moth over the same patch stays free. That difference should survive muted audio, reduced effects and the normal game camera.

## Find the real hit

1. Play the shipped encounter with ordinary controls. Find the input binding, animation, resource charge, targeting rule, collision query, status change, render path and sound bank. Follow one activation through all of them. Check alternate paths like arrows, reflected shots, damage over time and the second scene renderer.
2. Record a miss, a block and a hit from the gameplay camera. Save the frame before release, the first impact frame, the first readable reaction and the empty ground after cleanup. Keep the same initial save, input times, zoom, lighting and random seed for the comparison.
3. Decide what the player must recognize before contact, on contact and after the flash. Put numbers on safe response time, area, contact time, duration, overlap count and target frame budget. Use the game's values. An art pass cannot silently extend a stun, widen a cone or charge mana again.
4. Let the simulation resolve the result once. Give each resolved event a stable identity, simulation time, cause, surface, world point, normal and affected actors. Effects, animation, audio and the HUD consume that result. Make late and replayed events safe. Preserve the existing damage authority.

## Build in passes

| If the shot needs… | Implement and check |
| --- | --- |
| A path from Muse Video 2 to three.js | [Study and rebuild](references/video.md) explains frame measurement, world-space motion, shader choices and checks against the source. |
| A grounded cast, sword, projectile, parry or boss tell | [Contact and timing](references/contact.md) covers sockets, sweeps, cancellation, hit stop and a worked timeline. |
| Water that conducts, ice that breaks, steam or poison | [Reactive surfaces](references/surfaces.md) covers support, reachability, reaction order and the [runnable field](scripts/water.mjs). |
| Lightning, frost, flame, water, force or venom with a distinctive silhouette | [Spell recipes](references/spells.md) gives geometry, material and motion layers with numbers to tune. |
| Different blood, sap and voices by enemy | [Creature impacts](references/creatures.md) covers the 12 Alderford variants, ballistic drops, slope stains, voices and defensible exceptions. |
| Believable light in rain, dark interiors or low-end devices | [Rendering and budgets](references/render.md) covers depth, blending, exposure, resource ownership and cheaper variants. |
| Confidence the fight still works | [Replay and repair](references/verification.md) includes the trace format, adversarial cases and [contact checks](scripts/audit.mjs). |

Build one clear silhouette with unlit geometry first. Add the material that explains it, then local light and secondary motion. When a new layer hides the target, narrow it or remove it before adding another. Make the anticipation clear enough that a player can respond. At impact show where the hit landed. Afterward show which actors can still act.

## Run the small case

Run these checks from this folder with Node.js 18 or newer.

```sh
node scripts/water.mjs
node --test scripts/check.test.mjs
```

These scripts run offline. Trace the returned path in your renderer, then adapt the game's real events to the checker. The included fixtures demonstrate the rules. Capture the playable result separately.

## Keep working until the effect holds up

Inspect the same fight at normal speed, slow motion and the smallest supported viewport. Compare the contact frame against the damage log. Reproduce the most conspicuous remaining error, change its cause and rerun that case plus a different encounter. If adding particles twice has failed, check geometry, support, exposure, timing or the camera. Carry forward the best verified result.

Before handing off, test a repeated cast under load, a miss, a blocked hit, a cancellation, an interrupted transition, a fresh load and cleanup. Verify an audio-on pass and reduced motion. Deliver a short replay or matched captures, the inputs to repeat them, the observed timing and frame costs, and any remaining limit. If a device or asset is missing, finish the independent checks and identify exactly which result remains unverified.

---

## SKILL.md: character-rig

---
name: character-rig
description: Assemble, repair and validate multipart Tripo3D, glTF or GLB game characters in three.js. Use for skin weights, retargeting, feet that skate, drifting armor, two-hand weapons, cloth, animal gait, spider feet, boss attacks and animation events in playable combat.
---

# Character Rig

Start at the distance a player sees the character. Watch one full stride, a turn, an interruptible attack and a fall. Freeze at first contact. Mark which foot carries the load, which hand owns the weapon, where the strike actually lands and which piece of gear breaks the silhouette. Record the matching failed input before changing the rig.

## Find the actor that ships

1. Trace the spawn id through the roster, loader, skeleton clone, runtime fittings, mixer, procedural pose, shadows and draw. Verify the file that loaded by name, size and version. A monster called a goblin in feedback might be the large hammer carrier in a cave. Compare the screenshot, weapon, silhouette and encounter before choosing the model.
2. Open a working copy of the source. Inventory body regions, bones, skins, materials, clips, sockets, rigid pieces, simulated parts and any gear baked into the base. Record units, axes, rest facing, height from sole to crown, neutral elbow and knee bends, sole thickness, grip diameter and root owner. Preserve the original and record permissions. Avoid rebuilding approved faces, clothing or proportions without cause.
3. Use [Multipart assembly](references/assembly.md) for a Tripo3D brief, rest and bind checks, skin transfer, socket math, fitted armor, weapons and cloth. Use [Movement and contacts](references/motion.md) for retargeting, foot locks, two-bone IK, creature gaits, attack events and validation. Work through the relevant parts in the actual renderer.
4. Fix the foundation before compensating higher up. A wrong bind produces a bad rest pose. A wrong rest basis produces a twisting elbow. A wrong root speed produces a sliding sole. Fixing any of these with a longer cape only hides it in one view.

## Use one pose pipeline

Evaluate the same pipeline in the game and any inspector. Restore the uncorrected animated pose every tick, including unkeyed bones. Advance movement and the action clock once. Blend base and action tracks, update world matrices, place the pelvis, solve load-bearing feet and update descendants. Solve torso, weapon hand and supporting hand in that order. Then update attachments, cloth, shadows and final markers. Sample the deformed surface after the corrections. Use those markers for contacts, trails, dust and sound.

| Symptom in motion | First discriminating test | Repair to try |
| --- | --- | --- |
| Whole mesh explodes at spawn | Compare rest vertices with skinning enabled and disabled in the same coordinates | Check joint order, inverse binds, units and the armature parent |
| Chest plate floats on a turn | Lock the spine and rotate only the shoulder | Split the shoulder cap, refit it and add a flexible underlayer |
| Sword crosses the palm | Show palm, handle and tip axes together through guard and strike | Match grip frames including roll, then solve the second hand |
| Toes sink only on stairs | Draw heel, ball and tip support hits separately | Pick the load-bearing tread and limit ankle tilt |
| Spider drags all eight feet | Trace each pad in support coordinates for two strides | Stagger diagonal groups and retain plant anchors through body travel |
| Big enemy hits before the club arrives | Overlay tip sweep, hit volume and damage tick on adjacent frames | Map the animation contact to the gameplay phase and sweep between samples |
| A second enemy freezes with the first | Spawn two clones with different clip phases and status | Isolate skeletons, mixers and mutable uniforms while sharing immutable buffers |

## Keep solving until motion carries the weight

Build a small deterministic preview for the **same** production rig, gear and materials. Include orbit, side, back, a low foot camera, ordinary game framing, speed, phase and named actions. Compare a neutral pose, the widest silhouette, compression, extension, contact, recovery and transition to rest. Recheck in the real level under the harshest approved light.

If an improvement only works in front view, inspect the failure from the side and fix the pivot, weight or collision surface. If two adjustment passes miss the same goal, isolate one joint, one clip and one dependency. Repair the source or change the method. A delayed texture load, skipped clip, substituted model or hidden limb invalidates the affected comparison.

Deliver the working game integration, a list of parts and their owners, a reproducible motion check and matched clips at game distance. State which files actually changed, which parts remain source geometry, which are procedural and which actions have been observed. Keep a remaining flaw visible in the report until a replay shows it fixed.

---

## SKILL.md: aaa-realism-persistence

---
name: aaa-realism-persistence
description: Keep improving a playable 3D game or interactive scene until its camera, characters, lighting, weather, water, foliage and motion match a high-fidelity reference in normal play. Use for sustained AAA realism work, repeated visual QA, stubborn mismatches, regressions and resuming a long polish pass.
---

# AAA Realism Persistence

Start by playing the exact moment the user cares about. If the hero disappears behind a troll, reproduce that overlap before polishing the waterfall. Use the intended camera, input, level, hardware tier and time of day. Identify what the user wants preserved. Keep their accepted angle, design and gameplay constraints visible in every comparison.

## Establish the target

- Locate the shipped entry point, asset owner, render passes, quality presets and source of the failure. Find previous attempts and the latest verified capture. Preserve user work, source assets and the strongest working version.
- Describe the target in observable terms. Record screen position, scale, contrast, contact, movement and time. Identify fixed requirements and artistic choices. For a reference still, mark unknown behavior as a hypothesis. Do not claim a pixel match from an unrelated viewpoint.
- Choose one short difficult route. Include approach, interaction, interruption and exit. Repeat with a second camera direction, backdrop or device. Measure the full frame under ordinary controls. Keep a clean control shot to catch collateral damage.
- Define acceptance before making changes. Use [Evidence and recovery](references/review.md) for a brief, graded criteria, test matrix and resumable work record. Use [Alderford field guide](references/world.md) for specific camera, light, material, atmosphere and environment repairs.

## Keep working

1. **Capture.** Save the initial gameplay frame, its neighbors and a normal-speed clip. Match save, camera, illumination, seed, viewport, input sequence and build. Mark where the target diverges. If a capture fails, investigate the capture path and continue independent checks.
2. **Rank.** Choose the failure that most changes what a player sees or can do. Invisible attacks, false contact and missing content take priority. Then fix scale, silhouette, grounding, value structure and temporal stability. Detail follows when those hold.
3. **Predict.** Write one cause, one change and one observation that would disprove it. Temporarily isolate geometry, motion, shadows, shader inputs or postprocessing. Use an exaggerated diagnostic if it makes the cause obvious. Remove it from the shipping view.
4. **Implement.** Change the owning system. Follow it through every renderer, quality level and packaged build that uses it. Keep working controls and saves intact. Keep unrelated changes separate.
5. **Compare.** Replay the same failure and one control. View both at native scale and at the intended viewing size, in motion and paused. Check cost and side effects. Keep an improvement only if the evidence supports it. Repair a regression or roll back only your failed change.
6. **Escalate.** If the same flaw survives two similar adjustments, change the experiment. Inspect actual loaded bytes, world transforms, depth, render order, clocks, collision data and output color. Replace an inadequate representation when authorized. A third increase in particle count cannot reconnect a disconnected puddle.
7. **Continue.** Look for the strongest remaining objection a player would have. Follow a promising, authorized next step immediately. After the first convincing result try to break it from the reverse route, in the worst light, after reload and under load. Carry the fix into the real deliverable and repeat the checks there.

## Stop on evidence

A build finishing, a timer expiring on a tool, a beautiful still, a line count and a self-awarded score are all inadequate completion tests. Finish when each requested outcome is verified, known important regressions are resolved and a fresh attempt to break the result reveals no meaningful repair within scope. If the user changes scope or sets a limit, honor it. If access, safety, consent, an explicit budget or a missing source genuinely blocks a check, preserve the best valid state, finish everything independent and describe the precise missing condition. Never spend money, send a message, publish, overwrite originals or extend permissions solely to keep iterating.

Hand off the playable entry point or build, the strongest matched comparison, the repeatable route, the measured change and any remaining uncertainty. Say which checks used live input, which used a replay, and which could not run. Preserve sufficient evidence to resume without repeating the entire investigation.
