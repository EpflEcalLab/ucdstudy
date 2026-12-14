# ANT Sham Feedback Study

How do feedback design, perceived success, and individual motivation affect how people feel during sham neurofeedback training and how long they choose to continue?

This study is part of **Advancing Neurofeedback for Tinnitus (ANT)**. The examiner uses Unity to select the study condition and record session data. The participant watches feedback in TouchDesigner and decides when to start and stop the voluntary phase.

## What the participant sees

The circle provides **continuous feedback**. Its outline grows thicker as simulated performance improves and thinner as it declines.

A **firework-like burst** of fine lines occasionally appears over the circle. The [feedback condition](#feedback-conditions) determines what triggers the burst. In the clip below (0:45–1:00), watch the upper right of the circle a few seconds into the animation.

![The circle changes thickness as fine lines briefly fan out beyond its upper-right edge.](Documentation/Feedback.gif)

[Watch the full TouchDesigner recording (MP4, 115 MB)](Documentation/Screen%20Recording%202026-12-14%20144747.mp4)

[![Study diagram showing Unity sending OSC commands to TouchDesigner, participant controls, SQLite logging, and passive EEG recording](Documentation/StudyDiagram.png)](Documentation/StudyDiagram.png)

[Open the full-size diagram](Documentation/StudyDiagram.png) · [Examiner screen](Documentation/ScreenShotUnityUI.png) · [Participant screen](Documentation/ScreenShotTouchDesignerUI.png)

## Set up the two displays

The default setup uses one computer with two displays. Unity sends Open Sound Control (OSC) messages to TouchDesigner. If you use separate computers, configure the OSC destination and listening port in both projects.

1. Install **Unity 2022.3.5f1** and **TouchDesigner**. Use Git LFS when cloning the repository to retrieve project assets.
2. Open [ANT_Sham_Export.toe](TouchDesigner/ANT_Sham_Export.toe) in TouchDesigner and place the participant view on display 2.
3. In Unity Hub, open [ANTshamfeedbackController](UnityController/ANTshamfeedbackController). Open the [UI scene](UnityController/ANTshamfeedbackController/Assets/Scenes/UI.unity) and enter Play mode on display 1.
4. Run a test session with a dummy ID. Check that TouchDesigner responds to **START** and that Unity receives the participant's spacebar presses. Keep the Unity Game view focused during the test.

> **Check the timer before collecting data.** The current [Unity controller](UnityController/ANTshamfeedbackController/Assets/Script/UIManager.cs) uses a fixed **5-second** mandatory phase. The code that reads the duration field is commented out. Changing the displayed value has no effect.

## Run a session

1. **Examiner** — Enter the participant ID, select the assigned feedback condition, and choose **Success** or **Failed** for the simulated outcome.
2. **Examiner** — Press **START**. The participant watches the feedback on display 2 until the mandatory phase ends automatically.
3. **Participant** — Press **Space** to begin the voluntary phase. Press **Space** again at any time to end it.

### Feedback conditions

Each condition uses the same burst effect. The examiner selects its trigger separately from the overall simulated session outcome (**Success** or **Failed**).

| Feedback code | Condition | What triggers the burst? |
| --- | --- | --- |
| `Tbor` | Boring button | The participant presses the **Boring** button to indicate that they feel bored. |
| `Tgoo` | Good performance | Simulated performance reaches an exceptionally high level. |
| `Tbad` | Bad performance | Simulated performance drops to an exceptionally low level. |
| `Tpas` | Passive trigger | The burst appears at random, independently of performance or button presses. |

## Session data

In the Unity Editor, the controller writes session records to `Assets/StreamingAssets/database.sqlite` inside the Unity project. The database is tracked by Git. Keep participant records out of commits.

## Project and contact

**[Advancing Neurofeedback for Tinnitus (ANT)](https://data.snf.ch/grants/grant/208164)** is funded by the Swiss National Science Foundation (SNSF, or SNF in German for *Schweizerischer Nationalfonds*).

### Project partners

The five partners in the [ANT consortium](https://epfl-ecal-lab.ch/research-projects/advancing-neurofeedback-in-tinnitus/) study how the design of visual feedback shapes the neurofeedback training experience.

| Abbreviation used in this study | Full name | English name |
| --- | --- | --- |
| **EPFL+ECAL Lab** | École polytechnique fédérale de Lausanne (EPFL) and École cantonale d’art de Lausanne (ECAL) | Swiss Federal Institute of Technology Lausanne and Lausanne University of Art and Design |
| **UZH** | Universität Zürich | University of Zurich |
| **USZ** | Universitätsspital Zürich | University Hospital Zurich |
| **BFH** | Berner Fachhochschule | Bern University of Applied Sciences |
| **UFR** | Université de Fribourg / Universität Freiburg | University of Fribourg |

The **EPFL+ECAL Lab** designs and evaluates visual representations of brain activity. **UZH** and **USZ** contribute expertise in clinical neuroscience. **BFH** and **UFR** contribute expertise in cognitive psychology and user experience evaluation.

### Contact

For questions, contact [Delphine Ribes](mailto:delphine.ribes@epfl.ch).
