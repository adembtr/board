# Quandot

**An AI teacher that draws while it explains.**

Adem Batur · Department of Computer Engineering, Sakarya University, Türkiye · [adembtr.github.io](https://adembtr.github.io)

**[Watch the film (5 minutes)](https://adembtr.github.io/board/#film)** · **[Read the paper (PDF, 26 pages)](docs/Adem_Batur_Quandot_Paper.pdf)** · **[See the slides (PDF)](docs/Quandot_Slides.pdf)** · **[See this as a page](https://adembtr.github.io/board/)**

<p align="center"><a href="https://adembtr.github.io/board/#film"><img src="docs/img/film_poster.jpg" width="640" alt="Quandot, the AI teacher that draws while it explains: watch the film"></a></p>

<p align="center"><sub>Quandot in five minutes, on one board, with sound. A professor, a student before an exam, a child and an adult who left school early ask; Quandot explains. The lessons are shortened and redrawn for the film; the three tablets in it show real screen recordings, played faster. The learners are simulated and the voices are synthetic. The film and the <a href="docs/Quandot_Slides.pdf">slides</a> were made for the Hong Kong AI Agent Challenge 2026.</sub></p>

When a good teacher explains, hand and voice move together: the picture grows line by line, and each line arrives with the words that need it. Language models have learned the words. What they show is still prose, or a picture that is finished before one can ask about it.

**Quandot** is a teacher on an endless whiteboard. You ask by voice, keyboard or pen. A large language model, used off the shelf and without further training, answers by speaking and drawing together, while a camera leads the eye. You can interrupt at any point, ask why, point at a part, or solve something yourself on the same board.

It is a working prototype in development. This page shows what it can do, how it is built and tested, and also what does not work yet. The name comes from *quantum dot*, a crystal of a few nanometers that glows when light falls on it. Until December 2026 the project was called Tahta, the Turkish word for *board*.

<p align="center"><img src="docs/img/inside_phone.gif" width="640" alt="A journey into a phone screen: telephone, pixels, light layer, glowing molecule, iridium atom, nucleus"></p>

<p align="center"><sub>“How does a phone screen make light? Can we go inside it?”, and then five times only “deeper”. Six pictures from the telephone down to the nucleus of one iridium atom, drawn on demand; no level, topic or path was prepared. The flight between them is simplified in this film.</sub></p>

## What it does

### Speaking and drawing together

An answer comes in short segments of speech and drawing. Within a segment, the word “membrane” and the membrane are meant to arrive together, and pen and voice are kept together from one segment to the next. A board is a sequence of strokes, so it can be stopped at any point, pointed at, added to and played again.

<p align="center"><img src="docs/img/grow_statue.gif" width="640" alt="The Statue of Liberty is drawn stroke by stroke and labelled"></p>

<p align="center"><sub>One board, stroke by stroke, in the order in which it was drawn. The request was a single sentence. Played faster than in a lesson.</sub></p>

### One board, many subjects

The board has no edge and no pages, and every figure keeps its place. When a question belongs to an older picture, the teacher goes back to that picture and works on it. When two subjects are truly related, it draws an arrow between them and says why. The camera goes to what is spoken of, at a size meant to be read on a computer, a tablet or a phone.

<p align="center"><a href="docs/img/wall.jpg"><img src="docs/img/wall.jpg" width="640" alt="One large board with vaccine trials, the fall of Egypt and herd immunity, joined by arrows"></a></p>

<p align="center"><sub>One conversation with twelve questions, from vaccine trials to the fall of Byzantine Egypt and back. The blue arrows are connections that the teacher drew by itself. The confidence interval of the trial leads to the dating of the fall of Alexandria: “a range, not repeated”. Before the picture was taken, the program that lays the arrows was repaired and drew the same answers again; no answer was changed.</sub></p>

### From a child to a professor

One request, “explain entropy on one board”, for three readers. The child counts coloured balls: of the twenty ways to lay three red and three blue balls in a row, two are sorted and eighteen are mixed. The student counts microstates and adds up *Q/T* for heat that flows from hot to cold. The professor is asked what can grow at all if the flow conserves the entropy. These are not longer and shorter versions of one text. They are three explanations.

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/entropy_child.jpg"><img src="docs/img/entropy_child.jpg" width="280" alt="for a child of eight"></a><br><sub>for a child of eight</sub></td>
    <td align="center" valign="top"><a href="docs/img/entropy_student.jpg"><img src="docs/img/entropy_student.jpg" width="280" alt="for a second-year student of physics"></a><br><sub>for a second-year student of physics</sub></td>
    <td align="center" valign="top"><a href="docs/img/entropy_professor.jpg"><img src="docs/img/entropy_professor.jpg" width="280" alt="for a professor of statistical physics"></a><br><sub>for a professor of statistical physics</sub></td>
  </tr>
</table>

### Going inside

Every place in a picture can be entered. The board then shows a new picture that stands, at its intended width, in the marked spot of the one before. In the journeys shown here, the only further input after the first question was “deeper”, “let’s go inside” and the like; no level, topic or path was prepared.

<p align="center"><a href="docs/img/journeys.jpg"><img src="docs/img/journeys.jpg" width="860" alt="Five journeys from a daily thing down to its atoms, six levels each"></a></p>

<p align="center"><sub>Five journeys, each run once, all levels shown, faults included. The sixth is the telephone above. Below each picture stands its intended width.</sub></p>

A teacher that draws the invisible must also say where its drawing is not true. Quandot often does this unasked. In front of the iridium atom of the phone screen it says: “The nucleus behind it all is about 20,000 times narrower than the atom, so any dot you see is far too big.”

### Experiments that are computed

“Which falls first, a stone or a feather?” is not answered with a sentence. The board first asks what you expect, then lets both go. From two metres the stone lands after 0.64 s and the feather after 2.10 s. “And on the Moon?” runs the same experiment again without air, and both land after 1.57 s. The model chooses the experiment and the words. The numbers come from a program that solves the laws, never from the model. There are 125 experiments so far, from the pendulum and the rainbow to the Ising model and the orbitals of hydrogen.

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/exp_stone_earth.jpg"><img src="docs/img/exp_stone_earth.jpg" width="410" alt="Stone and feather, on Earth"></a><br><sub>Stone and feather, on Earth</sub></td>
    <td align="center" valign="top"><a href="docs/img/exp_stone_moon.jpg"><img src="docs/img/exp_stone_moon.jpg" width="410" alt="“And on the Moon?”"></a><br><sub>“And on the Moon?”</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><a href="docs/img/exp_hydrogen.jpg"><img src="docs/img/exp_hydrogen.jpg" width="410" alt="The electron of hydrogen, 3p"></a><br><sub>The electron of hydrogen, 3p</sub></td>
    <td align="center" valign="top"><a href="docs/img/exp_ising.jpg"><img src="docs/img/exp_ising.jpg" width="410" alt="Ising model just below the critical temperature"></a><br><sub>Ising model just below the critical temperature</sub></td>
  </tr>
</table>

### Reading the learner’s hand

The pen belongs to both. What you write or draw is taken apart on your own device, without a network, into lines, words and letters, and into drawings and their parts. The teacher can then point to one word, ring one wrong sign, or ask about one part of a sketch, and every other stroke stays exactly as you made it. When the teacher needs to look at your writing, an image of it is sent to the provider of the language model.

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/handwriting_german.jpg"><img src="docs/img/handwriting_german.jpg" width="280" alt="German words, set together from letters that a child wrote"></a><br><sub>German words, set together from letters that a child wrote</sub></td>
    <td align="center" valign="top"><a href="docs/img/handwriting_arabic.jpg"><img src="docs/img/handwriting_arabic.jpg" width="280" alt="Arabic, written by an adult"></a><br><sub>Arabic, written by an adult</sub></td>
    <td align="center" valign="top"><a href="docs/img/heart.jpg"><img src="docs/img/heart.jpg" width="280" alt="A 3D model on the board that can be turned, cut and drawn upon"></a><br><sub>A 3D model on the board that can be turned, cut and drawn upon</sub></td>
  </tr>
</table>

### Memory, 3D models, videos and documents

After a lesson Quandot keeps a short card: what this person knows, likes, got wrong and plans to do. The learner, and for children the parents, can read, correct and delete everything. “Question 18 that we could not solve last night” opens that question at its place. On the same board stand 117 three-dimensional models that can be turned, cut and drawn upon, from the heart to a spacecraft; videos that stop with a question and can be asked where something was said; and documents that are changed by speaking.

### The learner chooses the writing

<p align="center"><a href="docs/img/writing_styles.jpg"><img src="docs/img/writing_styles.jpg" width="760" alt="The sentence “The pen waits for the voice” in twenty-one styles"></a></p>

<p align="center"><sub>Twenty-one styles in three groups: hands, neat scripts and print.</sub></p>

## How it is built

<p align="center"><a href="docs/img/parts.jpg"><img src="docs/img/parts.jpg" width="760" alt="A person speaks, writes and points; a language model decides; voice and drawing layer wait for each other and fill the board"></a></p>

<p align="center"><sub>The parts of Quandot, drawn by Quandot itself from a description in words. The yellow box is our own drawing layer. It is not described here.</sub></p>

- **The language model** (Claude Opus 5.6, used as it is) decides what to say and what to show. A small, quick model is always present and hands over what is hard to the large one.
- **A program, not a model,** decides which lesson step comes next after a learner’s answer.
- **The drawing layer** brings the decision onto the board. For some common things it has prepared shapes; none of the ten landmarks below is among them, and in the six journeys they appear on 8 of the 36 levels. The layer is our own, proprietary, and not described.
- **A voice** speaks, **a listener** hears, and **a camera program** moves the view.
- **Programs compute** the experiments.
- **The ink reader** runs on the learner’s device.

### How it is tested

A demonstration can always be chosen. We therefore work under five rules:

1. **The goal comes first.** Each property gets a number to reach before it is tested. Where a number, or the way of measuring it, was changed after a first result, the paper says so.
2. **Sealed questions.** Wherever possible, the final count uses questions that nobody who worked on the part has seen, and they are opened once. Results on questions that were already known are marked.
3. **Blind judges.** Two language models of different size, each in a fresh session, see the result without knowing where it comes from.
4. **No session tests its own work.** The work is divided among sessions of AI assistants: one plans, another builds, and a third, which has not built it, tests. The places we know of where this rule was broken are marked in the paper.
5. **Misses stay.** A goal that was not reached remains in the table with its number.

## Results

### Thirty requests from another paper

The supplement of [SketchAgent](https://arxiv.org/abs/2411.17673) lists ten scientific concepts, ten types of diagram and ten landmarks. We used this list because others had compiled it. Each became one request, for example *Explain “DNA replication” on one board to a first-year university student*. Every board was drawn once; none was drawn again or left out. On three of them (Newton’s laws, Eiffel Tower, ER diagram) eight stray words and numbers that did not belong to the explanation were blanked out after the judges had seen them. This is not a comparison with SketchAgent, which makes sketches and not lessons.

| Boards (of 30) | Judge A | Judge B | both |
|---|---:|---:|---:|
| can be shown exactly as drawn | 6 | 6 | 5 |
| can be shown after a small repair | 22 | 22 | 21 |
| cannot be shown | 2 | 2 | 2 |
| no false statement found | 24 | 26 | 23 |
| drawing right | 8 | 7 | 6 |
| drawing with a small fault | 20 | 20 | 18 |
| drawing wrong | 2 | 3 | 2 |
| every word readable | 13 | 14 | 13 |
| does what was asked | 28 | 29 | 28 |

<sub>Judge A: Claude Opus 5.6. Judge B: Claude Sonnet 5.6. “Both” counts the boards on which the two agree.</sub>

Both judges would show 28 of the 30 boards to the reader named in the request, but they agree on only five that need no repair at all. Most faults concern the arrangement and not the content: a label on top of another, an arrow that ends beside its part, writing that is too small. At least one judge found a false statement on 7 of the boards.

<details>
<summary><b>See all thirty boards</b> (one try each, without selection)</summary>

<table>
  <tr>
    <td align="center"><a href="docs/img/boards/S01.jpg"><img src="docs/img/boards/S01.jpg" width="280" alt="Double-slit experiment"></a><br><sub>Double-slit experiment</sub></td>
    <td align="center"><a href="docs/img/boards/S02.jpg"><img src="docs/img/boards/S02.jpg" width="280" alt="Pendulum motion"></a><br><sub>Pendulum motion</sub></td>
    <td align="center"><a href="docs/img/boards/S03.jpg"><img src="docs/img/boards/S03.jpg" width="280" alt="Photosynthesis"></a><br><sub>Photosynthesis</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/S04.jpg"><img src="docs/img/boards/S04.jpg" width="280" alt="DNA replication"></a><br><sub>DNA replication</sub></td>
    <td align="center"><a href="docs/img/boards/S05.jpg"><img src="docs/img/boards/S05.jpg" width="280" alt="Newton&#x27;s laws of motion"></a><br><sub>Newton's laws of motion</sub></td>
    <td align="center"><a href="docs/img/boards/S06.jpg"><img src="docs/img/boards/S06.jpg" width="280" alt="Electromagnetic spectrum"></a><br><sub>Electromagnetic spectrum</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/S07.jpg"><img src="docs/img/boards/S07.jpg" width="280" alt="Plate tectonics"></a><br><sub>Plate tectonics</sub></td>
    <td align="center"><a href="docs/img/boards/S08.jpg"><img src="docs/img/boards/S08.jpg" width="280" alt="Quantum entanglement"></a><br><sub>Quantum entanglement</sub></td>
    <td align="center"><a href="docs/img/boards/S09.jpg"><img src="docs/img/boards/S09.jpg" width="280" alt="Cell division (mitosis)"></a><br><sub>Cell division (mitosis)</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/S10.jpg"><img src="docs/img/boards/S10.jpg" width="280" alt="Black hole formation"></a><br><sub>Black hole formation</sub></td>
    <td align="center"><a href="docs/img/boards/D01.jpg"><img src="docs/img/boards/D01.jpg" width="280" alt="Circuit diagram"></a><br><sub>Circuit diagram</sub></td>
    <td align="center"><a href="docs/img/boards/D02.jpg"><img src="docs/img/boards/D02.jpg" width="280" alt="Flowchart"></a><br><sub>Flowchart</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/D03.jpg"><img src="docs/img/boards/D03.jpg" width="280" alt="Organizational chart"></a><br><sub>Organizational chart</sub></td>
    <td align="center"><a href="docs/img/boards/D04.jpg"><img src="docs/img/boards/D04.jpg" width="280" alt="ER diagram"></a><br><sub>ER diagram</sub></td>
    <td align="center"><a href="docs/img/boards/D05.jpg"><img src="docs/img/boards/D05.jpg" width="280" alt="Venn diagram"></a><br><sub>Venn diagram</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/D06.jpg"><img src="docs/img/boards/D06.jpg" width="280" alt="Mind map"></a><br><sub>Mind map</sub></td>
    <td align="center"><a href="docs/img/boards/D07.jpg"><img src="docs/img/boards/D07.jpg" width="280" alt="Gantt chart"></a><br><sub>Gantt chart</sub></td>
    <td align="center"><a href="docs/img/boards/D08.jpg"><img src="docs/img/boards/D08.jpg" width="280" alt="Network topology diagram"></a><br><sub>Network topology diagram</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/D09.jpg"><img src="docs/img/boards/D09.jpg" width="280" alt="Pie chart"></a><br><sub>Pie chart</sub></td>
    <td align="center"><a href="docs/img/boards/D10.jpg"><img src="docs/img/boards/D10.jpg" width="280" alt="Decision tree"></a><br><sub>Decision tree</sub></td>
    <td align="center"><a href="docs/img/boards/L01.jpg"><img src="docs/img/boards/L01.jpg" width="280" alt="Taj Mahal"></a><br><sub>Taj Mahal</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/L02.jpg"><img src="docs/img/boards/L02.jpg" width="280" alt="Eiffel Tower"></a><br><sub>Eiffel Tower</sub></td>
    <td align="center"><a href="docs/img/boards/L03.jpg"><img src="docs/img/boards/L03.jpg" width="280" alt="Great Wall of China"></a><br><sub>Great Wall of China</sub></td>
    <td align="center"><a href="docs/img/boards/L04.jpg"><img src="docs/img/boards/L04.jpg" width="280" alt="Pyramids of Giza"></a><br><sub>Pyramids of Giza</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/L05.jpg"><img src="docs/img/boards/L05.jpg" width="280" alt="Statue of Liberty"></a><br><sub>Statue of Liberty</sub></td>
    <td align="center"><a href="docs/img/boards/L06.jpg"><img src="docs/img/boards/L06.jpg" width="280" alt="Colosseum"></a><br><sub>Colosseum</sub></td>
    <td align="center"><a href="docs/img/boards/L07.jpg"><img src="docs/img/boards/L07.jpg" width="280" alt="Sydney Opera House"></a><br><sub>Sydney Opera House</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/img/boards/L08.jpg"><img src="docs/img/boards/L08.jpg" width="280" alt="Big Ben"></a><br><sub>Big Ben</sub></td>
    <td align="center"><a href="docs/img/boards/L09.jpg"><img src="docs/img/boards/L09.jpg" width="280" alt="Mount Fuji"></a><br><sub>Mount Fuji</sub></td>
    <td align="center"><a href="docs/img/boards/L10.jpg"><img src="docs/img/boards/L10.jpg" width="280" alt="Machu Picchu"></a><br><sub>Machu Picchu</sub></td>
  </tr>
</table>

</details>

### Demanding subjects

Can such a teacher also teach what is hard to teach? The questions of this part were known to the builders, so its results are not sealed.

**Examination questions.** Fourteen questions at university level, from signals and circuits to thermodynamics and probability, six of them photographs of past examination papers, were solved on the board in 20 solutions. All 94 results that they asked for stood there with the right value.

**A lesson of 29 minutes.** “Explain to me the way from the Schrödinger equation to the hydrogen atom, with its real steps, in depth; let it be a long lesson.” After this single request, made in Turkish, Quandot drew a road with eight stops and taught for 29 minutes on one board. A learner played from a script broke in six times and was answered each time. Four sessions of a language model read the transcript and what was written on the board, but did not see the drawings; they found no false sentence among 229 and no error in 141 calculations. The one that was asked to judge like an examiner gave 8 of 10 points and named gaps.

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/hydrogen_road.jpg"><img src="docs/img/hydrogen_road.jpg" width="280" alt="The road of the lesson, eight stops"></a><br><sub>The road of the lesson, eight stops</sub></td>
    <td align="center" valign="top"><a href="docs/img/hydrogen_wave.jpg"><img src="docs/img/hydrogen_wave.jpg" width="280" alt="Stop 2: the wave equation"></a><br><sub>Stop 2: the wave equation</sub></td>
    <td align="center" valign="top"><a href="docs/img/hydrogen_separation.jpg"><img src="docs/img/hydrogen_separation.jpg" width="280" alt="Stop 3: separation of variables"></a><br><sub>Stop 3: separation of variables</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><a href="docs/img/hydrogen_angles.jpg"><img src="docs/img/hydrogen_angles.jpg" width="280" alt="Stop 4: angles and whole numbers"></a><br><sub>Stop 4: angles and whole numbers</sub></td>
    <td align="center" valign="top"><a href="docs/img/hydrogen_energy.jpg"><img src="docs/img/hydrogen_energy.jpg" width="280" alt="Stop 6: the condition that selects the energy"></a><br><sub>Stop 6: the condition that selects the energy</sub></td>
    <td align="center" valign="top"><a href="docs/img/hydrogen_lines.jpg"><img src="docs/img/hydrogen_lines.jpg" width="280" alt="Stop 8: back to the four lines"></a><br><sub>Stop 8: back to the four lines</sub></td>
  </tr>
</table>

<sub>Each picture shows the stop as it stood when the teacher moved on. Before the lesson was recorded, three lines of drawings on other pages were corrected; no spoken word was changed.</sub>

**Against a written answer.** For eighteen questions from twelve fields, such as “How does a transistor control a large current with a small voltage?”, two judges compared a lesson at the board with the best written answer of the same model: with which would an adult without training in the field understand more, and remember more a week later? For 16 of the 18 both chose the board. The comparison was made with an earlier version.

**Where it falls short.** In the newest round over the same eighteen questions, at least one judge found something false in 10 lessons. When every objection was checked again, something was really wrong for the listener in 4 of them, each time in a drawing and never in a sentence. And when a learner asked five times in a row for more detail, only 3 of 15 steps were good.

### Goals and results

The paper lists 86 goals: **35 were met, 43 were missed and 8 are open.** This is a selection in which the met goals are overrepresented; the [paper](docs/Adem_Batur_Quandot_Paper.pdf) has the longer list.

| What was asked for | Goal | Result | |
|---|---|---|---|
| **One persistent board** | | | |
| a true connection between two subjects is spoken and drawn | 9 of 10 | 26 of 27 | met |
| connections that do not exist | 0 | 0 | met |
| what is spoken of is in view and legible (computer, tablet, phone) | 95 of 100 | 100, 100, 97 † | met |
| a judge who does not know the conversation looks at the right thing | 9 of 10 | 65 of 80 | **missed** |
| returning to an earlier picture when asked | 29 of 30 | 25 of 28 ‡; phone 24 | **missed** |
| a judge who does not know the conversation finds every subject from afar | 9 of 10 | 33 of 37 | **missed** |
| false sentences in 60 openings, known requests (the goal had asked for new ones) | at most 2 | 0 ‡ | open |
| **Teaching** | | | |
| topics won against the same model without the method | 7 of 10 | 8 won, 2 ties, 0 lost | met |
| the right next step after a learner’s answer | 36 of 40 | 38 of 40 | met |
| hard requests go to the large model; hard ones missed | 95 of 100; 0 | 95 of 100; 0 of 35 | met |
| the judges name the intended listener (child, school student, university student, professor) | 22 of 24 each | 22 and 20 | **missed** |
| false sentences in 39 openings, new requests | no joint goal | 6; after a repair 3 of 18 | – |
| **Demanding subjects (questions that we already knew)** | | | |
| the results of examination questions at university level are right | all | 94 of 94 | met |
| both judges prefer the board to the best written answer of the same model | 24 of 30 new ones | 16 of 18 known ones | open |
| lessons in which at least one judge finds something false | 2 of 60 at most | 10 of 18 | **missed** |
| **Reading the learner’s pen, on the device alone where nothing else is said** | | | |
| words found and separated, natural pages | 95 % | 92.1 % of 44,898 | **missed** |
| words read, English adults, natural pages | 95 % | 82.7 % of 44,898 | **missed** |
| words read, German-speaking children (words assembled from single letters) | 92 % | 96.7 % of 661 | met |
| words read, Arabic; the language model sees images of uncertain places | 85 % | 89.4 % of 435; by a strict count 80.9 % | met |
| **Memory, 3D models, documents, experiments** | | | |
| the right place in the notes opens | 95 of 100 | 100 of 100 | met |
| facts about the learner kept; changes recorded; facts invented | 95 %; 19 of 20; 0 | 167 of 168; 40 of 40; 0 | met |
| the lesson is assigned to the right person | 38 of 40 | 36 of 40; 12 of 40 when the memory card is withheld | **missed** |
| a 3D model is turned by hand and nothing is drawn by mistake | 200 of 200 | 240 of 240 | met |
| a 3D model is sharp again when the fingers rest | within 0.3 s | up to 0.56 s on the phone | **missed** |
| a document is changed as ordered | 47 of 50 | 48 of 50 | met |
| everyday questions nobody had prepared: the right experiment, or an honest “cannot be calculated” | 57 of 60 | 55 to 56 of 59 | **missed** |

<sub>† After a repair of the camera, on conversations that were no longer sealed. ‡ Only or partly on conversations or requests that we already knew. Open: the count could not be made as the goal had asked. Tablet and phone are windows of that size on a computer.</sub>

**Going inside.** Two blind judges looked at all 36 levels of the six journeys. Both would show 31 of them. Of 273 spoken sentences they call 3 and 4 false, but they list 27 and 39 false things in the drawings, on more than half of the levels. In the eyes of the judges, the system says how a thing is built more reliably than it draws it.

## Not in the paper

These parts exist as well. The paper leaves them out, and most of them have not been tested under the five rules.

- **More than one pen.** Up to six pens work at once where a picture allows it, on paper or on a green, blue or black school board. Writing still comes only out of a pen.
- **Journeys.** Prepared scenes can be entered and stopped, from the seasons and the Moon to the motor of a cell and the inside of a proton.
- **More alphabets.** There are now 25 styles of writing, and Arabic, Hindi and Chinese each have several hands of their own.
- **On a tablet.** The board runs as an app on Android tablets. Its ear and its voice work on the device; only the teacher itself is reached over the internet.
- **Questions out of a document.** A PDF is laid on the board, and “let’s solve question 3” finds the question without asking a model: the right place for 97 % of 189 questions in 14 unseen papers.
- **Looking things up.** Asked about current facts, the teacher reads web pages and names its source: 32 of 40 unseen questions were answered rightly, and no address was invented. Our goal was 38, so this one is missed.
- **In work now:** the drawing itself moves while its sentence is spoken, so that an idea is seen as it happens.

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/six_pens_heart.jpg"><img src="docs/img/six_pens_heart.jpg" width="280" alt="Six pens draw one heart"></a><br><sub>Six pens draw one heart</sub></td>
    <td align="center" valign="top"><a href="docs/img/four_pens_chalk.jpg"><img src="docs/img/four_pens_chalk.jpg" width="280" alt="Four pens fill a table, in chalk"></a><br><sub>Four pens fill a table, in chalk</sub></td>
    <td align="center" valign="top"><a href="docs/img/water_four_languages.jpg"><img src="docs/img/water_four_languages.jpg" width="280" alt="“Water in four languages”, in the tablet app"></a><br><sub>“Water in four languages”, in the tablet app</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/journey_seasons.jpg"><img src="docs/img/journey_seasons.jpg" width="280" alt="Journey: the seasons"></a><br><sub>Journey: the seasons</sub></td>
    <td align="center" valign="top"><a href="docs/img/journey_cell.jpg"><img src="docs/img/journey_cell.jpg" width="280" alt="Journey: the motor of a cell"></a><br><sub>Journey: the motor of a cell</sub></td>
    <td align="center" valign="top"><a href="docs/img/journey_proton.jpg"><img src="docs/img/journey_proton.jpg" width="280" alt="Journey: inside a proton"></a><br><sub>Journey: inside a proton</sub></td>
  </tr>
</table>

## What does not work yet

- **No human learner has been studied.** Every judgment of quality above comes from language models, nearly always of the family that also teaches. A board that judges like is not yet a board that teaches.
- **The drawings are judged less reliable than the words.** Only five of the thirty boards needed no repair in the eyes of both judges.
- **The parts were tested one by one.** They are being joined now.
- **First answers are not free of errors.** In a sealed test, 6 of 39 first answers contained a false sentence.
- **It is not as quick as a person.** After you stop speaking, the first line comes after 1.1 to 1.2 s and the voice after 1.2 to 1.4 s. Our goal was 0.7 s.
- **Speech is limited** to Turkish and English so far.

## Questions we would like to study

- **Does a growing board teach more than a finished one?** The same words and the same final picture can be shown stroke by stroke or at once, and nothing else differs.
- **Does an explaining model draw like an explaining person?** People who explain emphasize the parts that act. Does a model that has never held a pen do the same?
- **Does the order matter?** Does a learner understand better when the teacher’s order of strokes is the human one?
- **What is missing in the learner’s drawing?** Seeing which part a learner left out, and asking about it instead of drawing it, is what a good teacher does.

## Boards from a Turkish lesson

<table>
  <tr>
    <td align="center" valign="top"><a href="docs/img/water_cycle.jpg"><img src="docs/img/water_cycle.jpg" width="410" alt="The water cycle"></a><br><sub>The water cycle</sub></td>
    <td align="center" valign="top"><a href="docs/img/quantum_tunnelling.jpg"><img src="docs/img/quantum_tunnelling.jpg" width="410" alt="Quantum tunnelling"></a><br><sub>Quantum tunnelling</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><a href="docs/img/maxwell_equations.jpg"><img src="docs/img/maxwell_equations.jpg" width="410" alt="Maxwell’s equations"></a><br><sub>Maxwell’s equations</sub></td>
    <td align="center" valign="top"><a href="docs/img/stokes_gauss.jpg"><img src="docs/img/stokes_gauss.jpg" width="410" alt="The theorems of Stokes and Gauss"></a><br><sub>The theorems of Stokes and Gauss</sub></td>
  </tr>
</table>

## Pictures and rights

All boards were drawn by Quandot. The idea, the requirements and the decisions are the author’s; much of the program code and the tests were made with the help of AI assistants. An earlier version of the application was written together with a friend, whom the author thanks. Handwriting: *Errorless learning* ([doi.org/10.5061/dryad.h9w0vt4mr](https://doi.org/10.5061/dryad.h9w0vt4mr), CC0) and *SAQR* ([zenodo.org/records/21800019](https://zenodo.org/records/21800019), CC BY 4.0, strokes traced by us from the scanned lines). The heart was built from models of the *Human Reference Atlas* (HuBMAP, CC BY 4.0). No data of learners were collected.

The project is not open source. © 2026 Adem Batur. All rights reserved.
