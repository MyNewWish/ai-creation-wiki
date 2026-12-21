# 电学实验沙盒: a junior-high electricity lab in one web page

> Sources: 小彬老师用物理 (WeChat), 一个网页，解决电学教学的所有麻烦(免费开源), 2026-12-08
> Raw: [2026-12-08-junior-high-electricity-lab-sandbox](../../raw/interactive-learning/2026-12-08-junior-high-electricity-lab-sandbox.md)
> Updated: 2026-12-21

## Overview

A Chinese junior-high physics teacher with more than ten years in the classroom built 电学实验沙盒 (electricity lab sandbox). It is a free web page with no install, download or registration, and it runs on phones, computers, tablets and classroom screens.

It is part of the author's junior-high physics virtual-lab platform, which has 200 多个 virtual experiments across mechanics, optics, heat and electricity. Each experiment is paired with a video of the real experiment, so teachers can show the interactive version first and then the real one.

## The four classroom problems it targets

| Problem | Sandbox answer |
|---|---|
| Not enough kits for classes of 五六十人 | one screen per student, the whole class at once |
| Back rows can't see the teacher's wiring | project it on the big screen |
| Teachers dare not short a circuit live | shorts and open circuits are safe to try; shorting one of two bulbs visibly brightens the other |
| Circuits on the blackboard can't be checked | build a student's circuit and read the meters at once |

## Features

- **Textbook-matched kit:**
  - power supply, switch, fixed resistors;
  - sliding rheostat, potentiometer, resistance box, resistance wires;
  - a pencil lead with adjustable length;
  - ammeter, voltmeter and a Joule-heating apparatus.
- **Non-ideal details:**
  - two identical voltmeters in series on 3 V read 1.5 V each;
  - bulb filament resistance rises with temperature, with 1.5 V, 2.5 V and 3.8 V bulb specs;
  - the small current through a voltmeter is modelled.
- **Current and electrons shown together,** including the current's path along the rheostat wire.
- **Saved circuits and set parameters,** for reuse and for working through problems in class.
- **One-click real-object view → circuit diagram,** drawn with Chinese textbook symbols. The author says this is the most-used feature, because turning a wiring picture into a schematic is the step students struggle with most.

## How it was made

- **Teacher input:** ideas came from 近百位老师 (nearly a hundred teachers).
- **Rewrites:** there were several:
  - v1 was too simple;
  - v2's symbols didn't look like the textbook's;
  - v3's text was too small on a big screen.
- **Time:** inconsistent within the article:
  - 将近一年 and 三百多个小时 in one section;
  - 花了三个月 in the closing.

## Caveats

- **The "open source" claim is unverified.** The title says 免费开源 (free and open source), but the article gives no repository, licence or public link. Access is by replying 虚拟实验 to the author's WeChat account. Treat it as free to use, not verified open source.
- **Simulation is not a lab.** The article does not discuss model limits. The broader caution in [Interactive 3D textbooks](interactive-3d-textbooks.md) applies: real measurement error and safety still need a real lab.

## See Also

- [Interactive 3D textbooks and learning sites](interactive-3d-textbooks.md): includes Electronics 101, a beginner electronics workbench with stated model limits
- [Papermorph (DozenTwelve)](papermorph.md)
- [teardown (elvarofficial)](../ai-3d-and-motion/teardown.md)
- [Browser games and creative toys roundup](../game-design-cases/browser-games-and-toys-roundup.md): includes PhET
