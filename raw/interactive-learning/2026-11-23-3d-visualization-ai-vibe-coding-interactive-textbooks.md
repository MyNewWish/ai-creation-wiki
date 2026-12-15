# 3D可视化 + AI Vibe Coding：当硬核技术应用于教育，做一套互动教材有多酷？

> Source: https://mp.weixin.qq.com/s/l6UzEH8lJg3SVMjRfZ574A (WeChat article by 柳杉前端)
> Collected: 2026-12-14
> Published: 2026-11-23

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 2 short quotes. Read the original at the source link above.

## Thesis

Two open-source projects and two interactive sites as examples: 3D in education matters because it makes abstract relationships observable and operable (predict, change conditions, observe, understand), not because it looks flashy. AI vibe coding lowers prototype cost.

## Livebook (github.com/derekfuture/livebook)

- Positioning: bring the textbook to life; textbook illustrations become clickable/draggable experiments on the page.
- README: 人教版 middle-school physics and chemistry, middle/high-school geography; 12 volumes, 134 interactive pages.
- Loop: predict, operate and read data yourself, induce the rule, compare with the textbook.
- Teacher demo mode and offline version; users import the textbook PDF, stored in the local browser.
- Tech: mainly JavaScript, Three.js, Vite; modules for lessons, lab equipment, interaction, UI; PDF page tools, offline build, tests for interaction flows and scenes.

## Every Joule · Lesson 1 (github.com/iamtechartist/every-joule-lesson1)

- 3D physics course as a page-turning book; Lesson 1: Energy stores, starting from everyday objects.
- Teacher page with goals, course requirements, classroom questions.
- Text version for assistive tech; text readable if WebGL fails.
- Tech: JavaScript modules, Three.js/WebGL, recorded sound effects.

## Designed to Scale (designed-to-scale.vercel.app)

Interactive system-design course: load balancing, caching, sharding, message queues, consensus, via step-by-step animated diagrams of request flow and scaling problems. Shows the subject need not be physical.

## Electronics 101 (electronics-101-six.vercel.app/monostable)

Beginner electronics: basic circuits, resistors, LEDs/diodes, capacitors, switches, transistors, sensors; 48 lessons; multiple languages. Lessons combine diagram, explanation, maths and a visual scene (monostable page as example). Not a substitute for real circuits and measurement.

## Cautions

- Simulation suits concepts, practice, comparing variables, asking questions; lab error, materials and safety still need a real lab.
- AI-made pages are not automatically good material; accuracy and model assumptions need expert checking.
- Checklist: clear goal; simplifications stated; action actually changes what is observed; result checkable against textbook, experiment or reliable source.

## Short quotes

- "让课本活起来" (Livebook)
- "AI 可以帮忙写代码，不能替代学科知识、教学经验和科学验证。"
