<p align="center"><img src="assets/poster.png" alt="Wise Review — turn any course into a study game" width="100%"></p>

<h3 align="center"><a href="https://github.com/Jackietomtam/wise-review/releases/latest">⬇ Download Wise Review for Mac</a></h3>

<p align="center">Apple silicon (M1 and later) · Works offline · Free for non-commercial use</p>

## How to use

### 1. Install
1. Download the `.dmg` from the [latest release](https://github.com/Jackietomtam/wise-review/releases/latest).
2. Open it and drag **Wise Review** into **Applications**.
3. The first time, right-click the app in Applications and choose **Open** (the app is not notarized by Apple).

### 2. Study
Pick a course, then work through each chapter in three steps:

| Step | What you do |
| --- | --- |
| **01 Quick Start** | Flip flashcards and rate each one *Know it* or *Needs work*. |
| **02 Test** | Answer questions and see the explanation right after each answer. |
| **03 Review** | Practise the questions you got wrong, with related follow-ups. |

You earn XP, combos and stars as you go. The **Review center**, **Mistake book** and **Difficult flashcards** pages bring back what you need to practise again.

### 3. Make your own course with AI
1. On the course library page, click **Manage**, then **Download authoring kit (ZIP)** under **Add a course**.
2. Send the ZIP **together with your course materials** (slides, lecture notes, past exams) to an AI assistant such as Claude or ChatGPT.
3. Ask it to follow the authoring prompt inside the kit. It returns a course `.json` file.
4. Back in **Add a course**, click **Choose JSON file** to install it.

### 4. Optional: AI study assistant
Ask questions about the material, or click **Ask AI about this mistake** under a wrong answer to get it explained.

1. Go to **Settings → AI assistant**.
2. Fill in an **API endpoint**, **Model** and **API key** from any OpenAI-compatible provider.
3. Open the assistant with the round button in the bottom-right corner.

Your API key is stored only on your Mac. Usage is billed by your provider.

### 5. Optional: Translation
Show a translation line under every question, option, explanation and flashcard.

1. Create a **Translator** resource in Microsoft Azure (the free tier is enough for most students) and copy its key and region.
2. Go to **Settings → Translation**, choose a language under **Translate into**, then paste the key and region.
3. Press **译** on any question or flashcard to turn translation on or off.

Translations are cached on your Mac, so each text is only translated once.

## License

Free for personal, study and non-profit use under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use is not permitted.
