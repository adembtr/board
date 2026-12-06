# Tahta: an AI teacher that draws while it talks

By **Adem Batur**.

*Tahta* is Turkish for "board". Tahta is an AI teacher at a whiteboard. It explains out loud and draws at the same time, line by line, so the picture grows with the explanation. You can pause it at any point, and asking a question in the middle of a lesson is built in (not yet tested end to end in a live lesson). It teaches in Turkish and English.

[Türkçe README](README_TR.md)

<p align="center">
  <img src="images/gallery/newton_lesson_en.gif" width="900" alt="The board draws an English lesson on Newton's second law: a box on a floor with force and acceleration arrows, then m = 2 kg, a = 3 m/s² and F = 2 × 3 = 6 N">
  <br>
  <sub>A whole English lesson on Newton's second law, recorded from the board on 6 December 2026 (Claude Sonnet 5.5). It is a replay of the saved lesson, so there is no wait for the model. Sped up 1.5×, no sound. On this board the letter F of "F = m × a" was not drawn.</sub>
  <br>
  <b><a href="https://adembtr.github.io/board/">▶ Watch the full lesson with voice</a></b>
</p>

**Status, December 2026:** a working prototype. It is not open to the public yet. This repository is a showcase: pictures, a comparison with related work, and the plan. The code and an open specification of the drawing format will be added later (see [Roadmap](#roadmap)).

**The aim beyond the app:** an open, public drawing format that any AI teacher can use (see [Why an open drawing format](#why-an-open-drawing-format)).

## What it does

- You ask a question in Turkish or English.
- The teacher answers out loud and draws on the board at the same time. Each line appears in time with the voice.
- You can pause a lesson at any point. Asking a question in the middle of a lesson is built in: the board usually finishes the sentence it is saying, then answers on the same board. Automated tests of the app cover pausing and a question sent while it is speaking, but we have not yet tested the whole flow end to end in a live lesson.
- A finished lesson can be replayed from the start. The replay uses the saved lesson and does not call the model again.
- The drawings are coloured line drawings: diagrams, graphs, maths steps, and labelled pictures of animals and buildings.

How it works, in one sentence: a language model writes each drawing in a compact drawing format of our own, and our renderer turns it into strokes and plays them in time with the speech.

## Why an open drawing format

None of the commercial AI tutors in our comparison below publishes its drawing format; we found none on their pages (December 2026). We think the way an AI draws a lesson should be public: a documented format that anyone may implement for free, and that any tutor, teacher tool or research project can read and write. Then a drawn lesson is not locked inside one app, and others can replay it, check it and improve it. Tahta is where we build and test this format. The specification and a reference renderer will be published here under an open licence (see [Roadmap](#roadmap)).

## What we tested

In a live rehearsal on 6 December 2026 we asked five questions, four in Turkish and one in English. We used a desktop browser, our live service and the board's default model, Claude Sonnet 5.5.

- All five lessons were drawn to the end, with voice.
- A finished lesson replayed from the start without a new model call.

**Known limits (December 2026)**

- The phone layout is not fully verified yet.
- In one rehearsal answer the board drew its title and labels twice. This bug is still open.
- The layout can slip. In the rehearsal one title landed at the bottom edge of the view, and one table went below a drawing instead of beside it.

## Same 15 concepts as SketchAgent (MIT CSAIL and Stanford)

SketchAgent is the closest published work we know of. A multimodal language model draws a sketch stroke by stroke through a sketching language, with no extra training.

> Yael Vinker, Tamar Rott Shaham, Kristine Zheng, Alex Zhao, Judith E Fan, Antonio Torralba (MIT and Stanford).
> **SketchAgent: Language-Driven Sequential Sketch Generation.** CVPR 2025, pages 23355–23368.
> [arXiv:2411.17673](https://arxiv.org/abs/2411.17673) · [project page](https://sketch-agent.csail.mit.edu/) · [code](https://github.com/yael-vinker/SketchAgent)

Their project page shows a gallery of 15 concepts. We asked our board to draw the same 15.

**How we ran it**

- Model: Claude Opus 5.5, through our board's drawing service. We sent one short request per concept, in Turkish. For example, "Bir kelebek çiz." means "Draw a butterfly." That is why the labels on our drawings are in Turkish.
- One model call per drawing. There were no drafts, no picking the best of several, and no fixing after looking at the result. The model saw no reference picture.
- First run, 30 November 2026, effort setting "xhigh": 12 of the 15 calls returned a drawing. For the other 3 (Taj Mahal, Statue of Liberty, a robot drawing on a canvas), the model spent its whole output limit of 32,000 tokens on thinking and returned no drawing.
- We ran those 3 once more on 1 December 2026, at the lower effort setting "high". All 3 drew. Each drawing below is the first drawing we got for that concept. Later tests with other settings redrew the butterfly and retried the robot; those results are not shown and not counted here.
- Nobody scored the drawings. There was no user study and no automatic classifier. Look and judge for yourself.

**This is not a like-for-like benchmark.** SketchAgent used Claude 3.5 Sonnet (a 2024 model) and aims at simple, human-like black-and-white sketches. Their paper measures exactly that. It tests recognition with a CLIP classifier on 500 sketches from 50 QuickDraw categories, runs a two-choice human study with 150 participants and a collaborative sketching study with 30 participants, and tests chat-based editing on 54 sketches. We used a newer, larger model, and we aim at coloured, labelled pictures for teaching. Our drawings carry more detail; theirs are simpler by design and come with a careful evaluation. Their sketching language and code are open (MIT licence); ours are not open yet.

Their 15 sketches are on their [project page](https://sketch-agent.csail.mit.edu/) under the CC BY-NC-SA 4.0 licence, so we show each one with only a white background added (for dark mode), under the same licence. The teaser image in their code repository is under the MIT licence and shows a butterfly, a Taj Mahal and a robot with a canvas. We show crops of that image with credit (see [CREDITS.md](CREDITS.md)).

| # | Concept (their wording) | SketchAgent | Our board, Claude Opus 5.5 |
|---|---|---|---|
| 01 | butterfly | <img src="images/sketchagent/theirs/sketchagent_01_butterfly.png" width="300" alt="SketchAgent butterfly sketch"><br><sub>from their teaser image<br>[their gallery sketch](https://yael-vinker.github.io/sketch-agent/static/gallery/00_butterfly.svg)</sub> | <img src="images/sketchagent/ours/01_butterfly.png" width="300" alt="Our butterfly"> |
| 02 | camel | <img src="images/sketchagent/theirs/sketchagent_02_camel.png" width="270" alt="SketchAgent sketch: camel"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/01_output_camel.svg)</sub> | <img src="images/sketchagent/ours/02_camel.png" width="270" alt="Our camel"> |
| 03 | elephant | <img src="images/sketchagent/theirs/sketchagent_03_elephant.png" width="300" alt="SketchAgent sketch: elephant"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/02_output_elephant.svg)</sub> | <img src="images/sketchagent/ours/03_elephant.png" width="300" alt="Our elephant"> |
| 04 | frog | <img src="images/sketchagent/theirs/sketchagent_04_frog.png" width="300" alt="SketchAgent sketch: frog"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/03_output_frog.svg)</sub> | <img src="images/sketchagent/ours/04_frog.png" width="300" alt="Our frog"> |
| 05 | raccoon | <img src="images/sketchagent/theirs/sketchagent_05_raccoon.png" width="300" alt="SketchAgent sketch: raccoon"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/04_output_raccoon.svg)</sub> | <img src="images/sketchagent/ours/05_raccoon.png" width="300" alt="Our raccoon"> |
| 06 | Taj Mahal | <img src="images/sketchagent/theirs/sketchagent_06_taj_mahal.png" width="270" alt="SketchAgent Taj Mahal sketch"><br><sub>from their teaser image<br>[their gallery sketch](https://yael-vinker.github.io/sketch-agent/static/gallery/05_Taj_Mahal.svg)</sub> | <img src="images/sketchagent/ours/06_taj_mahal.png" width="270" alt="Our Taj Mahal"><br><sub>second run</sub> |
| 07 | Big Ben | <img src="images/sketchagent/theirs/sketchagent_07_big_ben.png" width="280" alt="SketchAgent sketch: Big Ben"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/06_output_Big%20Ben.svg)</sub> | <img src="images/sketchagent/ours/07_big_ben.png" width="280" alt="Our Big Ben"> |
| 08 | Mount Fuji | <img src="images/sketchagent/theirs/sketchagent_08_mount_fuji.png" width="300" alt="SketchAgent sketch: Mount Fuji"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/07_output_Mount%20Fuji.svg)</sub> | <img src="images/sketchagent/ours/08_mount_fuji.png" width="300" alt="Our Mount Fuji"> |
| 09 | Statue of Liberty | <img src="images/sketchagent/theirs/sketchagent_09_statue_of_liberty.png" width="280" alt="SketchAgent sketch: Statue of Liberty"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/08_output_Statue%20of%20Liberty.svg)</sub> | <img src="images/sketchagent/ours/09_statue_of_liberty.png" width="280" alt="Our Statue of Liberty"><br><sub>second run</sub> |
| 10 | Sydney Opera House | <img src="images/sketchagent/theirs/sketchagent_10_sydney_opera_house.png" width="300" alt="SketchAgent sketch: Sydney Opera House"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/09_output_Sydney%20Opera%20House.svg)</sub> | <img src="images/sketchagent/ours/10_sydney_opera_house.png" width="300" alt="Our Sydney Opera House"> |
| 11 | DNA Double Helix | <img src="images/sketchagent/theirs/sketchagent_11_dna.png" width="300" alt="SketchAgent sketch: DNA Double Helix"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/10_output_DNA%20Double%20Helix.svg)</sub> | <img src="images/sketchagent/ours/11_dna.png" width="300" alt="Our DNA double helix"> |
| 12 | Double-slit experiment | <img src="images/sketchagent/theirs/sketchagent_12_double_slit.png" width="300" alt="SketchAgent sketch: Double-slit experiment"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/11_output_Double-slit%20experiment.svg)</sub> | <img src="images/sketchagent/ours/12_double_slit.png" width="300" alt="Our double-slit experiment"> |
| 13 | Flowchart | <img src="images/sketchagent/theirs/sketchagent_13_flowchart.png" width="300" alt="SketchAgent sketch: Flowchart"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/12_output_Flowchart5.svg)</sub> | <img src="images/sketchagent/ours/13_flowchart.png" width="300" alt="Our flowchart"> |
| 14 | Pendulum motion | <img src="images/sketchagent/theirs/sketchagent_14_pendulum.png" width="320" alt="SketchAgent sketch: Pendulum motion"><br><sub>SketchAgent, Vinker et al.<br>MIT CSAIL + Stanford<br>CC BY-NC-SA 4.0, white background added<br>[source](https://yael-vinker.github.io/sketch-agent/static/gallery/13_output_Pendulum%20motion.svg)</sub> | <img src="images/sketchagent/ours/14_pendulum.png" width="320" alt="Our pendulum motion"> |
| 15 | A robot drawing on a canvas | <img src="images/sketchagent/theirs/sketchagent_15_robot_canvas.png" width="270" alt="SketchAgent robot and canvas sketch"><br><sub>from their teaser image<br>(chat-editing example: "Draw a robot",<br> then "Add a paintbrush and a canvas")<br>[their gallery sketch](https://yael-vinker.github.io/sketch-agent/static/gallery/14_partial_board.svg)</sub> | <img src="images/sketchagent/ours/15_robot_canvas.png" width="270" alt="Our robot painting on a canvas"><br><sub>second run</sub> |


<sub>SketchAgent sketches: © Vinker et al., MIT CSAIL + Stanford, from the official [project page](https://sketch-agent.csail.mit.edu/), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Change: a white background was added so they are visible in dark mode (same size, nothing else changed); these PNG copies are shared under the same CC BY-NC-SA 4.0 licence and are not covered by this repository's CC BY 4.0 licence. The three teaser crops (rows 01, 06, 15) are under the MIT licence (see [CREDITS.md](CREDITS.md)).</sub>

## Commercial products, as of December 2026

We checked each product's own public pages on 6 December 2026 (links in the last column). Products change quickly, so treat this as a snapshot as of December 2026. "Not stated" means we did not find it on those pages; it does not mean the feature is missing. We show no screenshots or logos of these products.

| Product | Draws while it talks | Voice | You can interrupt | Turkish | Open drawing format | Price (USD) | Source |
|---|---|---|---|---|---|---|---|
| **Tahta** (this project) | Yes, stroke by stroke, in time with the voice | Yes | Pause: yes. Asking mid-lesson: built in, not yet tested end to end | Yes, and English | Not yet; planned (see [Roadmap](#roadmap)) | Not available to the public yet | this repository |
| **Aristotle** | Yes: "draws steps, diagrams, and images" (stroke level not stated) | Yes | Yes: "can be interrupted anytime" | Not stated | None found on its pages | Intro: 3 free one-hour sessions. Scholar: $49 a month, 8 sessions. Infinite: $199 a month, unlimited | [home](https://www.heyaristotle.com/), [pricing](https://heyaristotle.com/pricing) |
| **AskSia** (Sia Agent, macOS and Windows app) | Yes: "Diagrams, curves, equations and steps appear as it explains them" | Yes | Yes: "Hit Interrupt or just start talking" | Not in its list of 7 tutor languages | None found on its pages | Free to download, with 1,000 one-time credits ("up to 2 hours of live tutoring"). Paid prices not stated on this page | [agent page](https://www.asksia.ai/agent) |
| **Dudely** | Yes: "draws the explanation step by step on a live whiteboard" | Yes (live voice tutoring in Pro) | Yes: "interrupt and ask why at any point" | Not stated | None found on its pages | Free: 3 questions a day. Pro: $12.99 a month, 450 minutes | [home](https://dudely.co/), [pricing](https://dudely.co/pricing) |
| **Helio** | Yes: "draws it with you, out loud" | Yes | Yes: "Say wait, ask why, or write on the board" | Website in Turkish; says 16 languages, list not given | None found on its pages | Free: 30 minutes a month. Paid: $15, $50, $100 or $200 a month | [home](https://helio.education/), [pricing](https://helio.education/pricing) |
| **xplain** | Yes: "Each drawing appears on the word that names it" | Yes | Yes: "Stop it any time and ask why" | Yes: one of 28 languages | None found on its pages | Invite-only. "xplain takes no payments during early access"; each account starts with $10 of credit | [home](https://xplain.to/) |
| **Knowunity** | No board drawing mentioned (AI chat tutor) | Not stated | Not stated | Turkish website | None found on its pages | The app is free; a paid Knowunity Pro exists (price not stated on these pages) | [Turkish site](https://knowunity.com.tr/), [help: subscriptions](https://knowunity.com/help/subscriptions-and-billing) |

## Gallery

Boards drawn by the board app with Claude Sonnet 5.5, the board's default model. These are app screenshots cropped to the board.

<table>
  <tr>
    <td align="center"><img src="images/gallery/triangle_angles_tr.png" width="360" alt="Why the angles of a triangle add up to 180 degrees, in Turkish"><br><sub>Why do the angles of a triangle add up to 180°? (Turkish, 5 Dec 2026)</sub></td>
    <td align="center"><img src="images/gallery/sine_cosine_tangent_tr.png" width="360" alt="Sine, cosine and tangent on a right triangle, in Turkish"><br><sub>Sine, cosine and tangent on a right triangle (Turkish, 5 Dec 2026)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/gallery/pirate_ship.png" width="360" alt="A pirate ship"><br><sub>A pirate ship (5 Dec 2026)</sub></td>
    <td align="center"><img src="images/gallery/dragon.png" width="360" alt="A dragon"><br><sub>A dragon (5 Dec 2026)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/gallery/hagia_sophia.png" width="360" alt="Hagia Sophia"><br><sub>Hagia Sophia (5 Dec 2026)</sub></td>
    <td align="center"><img src="images/gallery/person_live.png" width="300" alt="A person"><br><sub>A person, live rehearsal (6 Dec 2026)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/gallery/parabola_live_tr.png" width="360" alt="Graph of y = x squared with vertex and symmetry notes in Turkish"><br><sub>Graph of y = x², live rehearsal (Turkish, 6 Dec 2026)</sub></td>
    <td align="center"><img src="images/gallery/functions_live_en.png" width="340" alt="An English lesson on functions"><br><sub>"What is a function?", live rehearsal (English, 6 Dec 2026)</sub></td>
  </tr>
</table>

## Roadmap

- An open specification of the drawing format (the compact language the model writes), with a reference renderer, under an open licence.
- The code, later.
- Both will be published in this repository. Neither is here yet.

## Licence

- Text and our own images in this repository: [CC BY 4.0](LICENSE). Please credit "Adem Batur".
- Third-party images keep their own licences. See [CREDITS.md](CREDITS.md).
- There is no code here yet, so there is no code licence yet.
