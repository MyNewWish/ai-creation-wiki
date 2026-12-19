# Interactive 3D textbooks and learning sites (Livebook, Every Joule, Designed to Scale, Electronics 101)

> Sources: 柳杉前端 (WeChat), "3D可视化 + AI Vibe Coding：当硬核技术应用于教育，做一套互动教材有多酷？", 2026-11-23; 人工不智能AI (WeChat), 68节实验、10大章节：把《电子学》搬进浏览器，孩子玩到停不下来, 2026-11-27
> Raw: [2026-11-23-3d-visualization-ai-vibe-coding-interactive-textbooks](../../raw/interactive-learning/2026-11-23-3d-visualization-ai-vibe-coding-interactive-textbooks.md); [2026-11-27-electronics-101-68-lessons-in-browser](../../raw/interactive-learning/2026-11-27-electronics-101-68-lessons-in-browser.md)
> Updated: 2026-12-19

## Overview

A WeChat article by 柳杉前端 presents four browser-based learning resources as examples of one trend: 3D and animated visualisation, built faster with AI "vibe coding", turns textbook content into something learners can operate. Two are open-source projects (Livebook, Every Joule · Lesson 1) and two are interactive websites (Designed to Scale, Electronics 101). The article argues the point is not looking flashier. It is making abstract relationships observable, letting learners predict, change conditions, observe, then understand the rule. Facts come from that article, plus a second article on Electronics 101 alone (人工不智能AI, late November); licences and star counts were not collected.

## The four resources

| Resource | Kind | Subject | Notable |
|---|---|---|---|
| [Livebook](https://github.com/derekfuture/livebook) (derekfuture) | open-source project | 人教版 (PEP) middle-school physics and chemistry, plus middle- and high-school geography | 12 册 (volumes), 134 张 interactive pages; Three.js + Vite |
| [Every Joule · Lesson 1](https://github.com/iamtechartist/every-joule-lesson1) (iamtechartist) | open-source project | physics: Energy stores | a page-turning 3D book; teacher notes; text fallback without WebGL |
| [Designed to Scale](https://designed-to-scale.vercel.app/) | website | software system design | step-by-step animated diagrams |
| [Electronics 101](https://electronics-101-six.vercel.app/monostable) | website | beginner electronics | 48 节 lessons, multiple languages (68 节 in 10 chapters per a later article) |

### Livebook

- **Goal:** "让课本活起来" (bring the textbook to life). The textbook's illustrations become interactive experiments on the page.
- **Learning loop:** predict, then operate and read the data yourself, induce the rule from your own observations, then check against the textbook's conclusion. The article stresses that students read the data and derive the rule themselves.
- **Use:** works for teacher demos and has an offline build. Users import the textbook PDF themselves, and it is stored in the local browser.
- **Tech:** mainly JavaScript, Three.js scenes, built with Vite. Code is split by lesson, lab equipment, interaction and UI. The repo also has tools for processing textbook PDF pages, an offline build flow, and tests that check interaction flows and scenes.

### Every Joule · Lesson 1

- **Format:** an interactive 3D physics course presented as a book you page through. Lesson 1 covers energy stores, starting from everyday objects and phenomena.
- **Teacher page:** lists learning goals, course requirements and classroom questions.
- **Accessibility:** a text version for assistive technology. The lesson text stays readable if WebGL fails to start.
- **Tech:** JavaScript modules, Three.js/WebGL, recorded sound effects for page turns and scenes.

### Designed to Scale

An interactive system-design course. It covers load balancing, caching, sharding, message queues and consensus with diagrams and animations that unfold step by step, showing how requests flow and where scaling problems appear. The article uses it to show that the thing being visualised need not be physical.

### Electronics 101

A beginner electronics site:
- **Coverage:** basic circuits, resistors, LEDs and diodes, capacitors, switches, transistors and sensors.
- **Lesson format:** each lesson combines a circuit diagram, an explanation, the maths and a visual scene. The monostable circuit page is the article's example.

A second WeChat article (人工不智能AI) covers the same workbench, titled 《电子学 101》. It is listed on a teaching-app hosting platform, which the article does not name, as 交互式实验工作台. The match rests on the name and the chapter list, including a 555 timer chapter.

- **Size:**
  - 68 节 hands-on experiments in 10 大章节: basics, resistors, LEDs and diodes, capacitors, switches and buttons, transistors, sensors, op-amps and comparators, the 555 timer, and logic and digital circuits;
  - 4 到 9 节 per chapter.

  The first article's 48 节 is probably an earlier count.
- **Lesson shape:**
  - one core concept, one hands-on task and one common-pitfall warning;
  - the flow runs concept → hands-on → calculation → one-line conclusion;
  - four tabs: overview, components, circuit and calculation, the last showing I = V / R, voltage dividers and equivalent resistance.
- **3D bench:**
  - current drawn as charges moving along the wires, with cyan marking a live circuit;
  - WASD and Q / E camera keys;
  - a reset button;
  - lessons, controls and schematics still work without WebGL.
- **Privacy and access:**
  - progress is saved only in the browser, with no account, analytics or tracking;
  - free (0 元), and the listing says it can be downloaded to use offline.
- **States its own limits.** The interface says 理想化教学模型，并非 SPICE 仿真 (an idealised teaching model, not SPICE simulation). It tells users to check real component ratings and to build only low-voltage, current-limited circuits. Its accuracy notes include an RC circuit reaching about 63% of its final voltage after one time constant.

## The article's cautions

- **Simulation is not a lab.** Web simulations suit concepts, practice, comparing variables and asking questions. Real measurement error, material differences and safety still need a classroom and lab. The article repeats this for Electronics 101 against real circuits and component measurement.
- **AI-made pages are not automatically good teaching material.** Vibe coding lowers the cost of a prototype, but accuracy, sound model assumptions and meaningful interaction still need expert human judgement. The article offers a checklist:
  - Is the learning goal clear?
  - Are the simulation's simplifications and limits stated?
  - Does the learner's action actually change what they observe, or is it just clicking an animation?
  - Can the result be checked against the textbook, an experiment or a reliable source?
- "AI 可以帮忙写代码，不能替代学科知识、教学经验和科学验证" (AI can help write code but cannot replace subject knowledge, teaching experience and scientific validation).

## See Also

- [Papermorph (DozenTwelve)](papermorph.md): agent skill that turns a textbook PDF into narrated, animated, self-quizzing web lessons
- [teardown (elvarofficial)](../ai-3d-and-motion/teardown.md): agent-built interactive 3D machine simulators for teaching
- [Game-Anything (HKUDS)](../ai-game-creation/game-anything.md): learning topics turned into browser games
- [AI 3D and motion tools compared](../ai-3d-and-motion/ai-3d-and-motion-tools-compared.md)
- [电学实验沙盒](electricity-lab-sandbox.md): a junior-high electricity sandbox with textbook symbols and one-click circuit diagrams
