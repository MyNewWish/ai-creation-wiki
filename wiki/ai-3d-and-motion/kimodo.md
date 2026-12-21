# Kimodo (NVIDIA)

> Sources: NVIDIA Toronto AI Lab (nv-tlabs), kimodo GitHub README and repository metadata, collected 2026-12-10
> Raw: [kimodo-readme](../../raw/ai-3d-and-motion/kimodo-readme.md)
> Updated: 2026-12-21

## Overview

Kimodo (nv-tlabs/kimodo, Apache-2.0 code) is a **ki**nematic **mo**tion **d**iffusi**o**n model from NVIDIA that generates 3D human and robot motion. It is controlled through text prompts and kinematic controls. The training data is a large-scale (700 hours), commercially friendly optical mocap dataset. As of collection: 4583 stars; created 2026-03-16.

## What the repo provides

- **Inference code and a CLI** for human and robot skeletons.
- **An interactive demo** with a timeline of text prompts and kinematic controls.
- **The Kimodo Motion Generation Benchmark,** built on the BONES-SEED dataset.
- **Fine-grained temporal text annotations,** included in BONES-SEED.

## Models

- **Skeletons:** SOMA (77-joint `somaskel77` since 2026-03-19), Unitree G1 and SMPL-X.
- **Training sets:**
  - Bones Rigplay 1: 700 hours. This is the recommended set.
  - BONES-SEED: 288 hours of public mocap.
- **Versions.** v1.2, released October 15, 2026, fixes test-split leakage that affected v1.1.
- **Licences.** Models are under the NVIDIA Open Model licence, or NVIDIA R&D for SMPL-X.
- **Related.** NVIDIA's real-time sibling ARDY was released 2026-07-10.

## See Also

- [MotionBricks](motionbricks.md), NVIDIA's real-time motion model on the same SOMA body
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Humanoit](humanoit.md): browser character editor exporting rigged and animation GLBs
