<p align="center"><img src="assets/poster.png" alt="Wise Review — turn any course into a study game" width="100%"></p>

<h3 align="center"><a href="https://github.com/Jackietomtam/wise-review/releases/latest">⬇ Download Wise Review for Mac and Windows</a></h3>

<p align="center">Mac (Apple silicon, M1 and later) · Windows 10/11 (64-bit) · Works offline · No account needed · Free for non-commercial use</p>

<p align="center">
  <a href="#1-install">Install</a> ·
  <a href="#2-study">Study</a> ·
  <a href="#3-make-your-own-course-with-ai">Make a course with AI</a> ·
  <a href="#4-ai-study-assistant">AI study assistant</a> ·
  <a href="#5-translation">Translation</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## What is Wise Review?

Wise Review is a desktop app for Mac and Windows that turns course material into a short, game-like study routine. Each chapter has flashcards, a test and a review round. You earn XP, combos and stars as you go, and the app keeps track of what you got wrong so you can practise it again.

It comes with a sample course (Investment and Portfolio Management). With the help of an AI assistant you can turn **any** subject into a Wise Review course in a few minutes, using your own slides and notes.

---

## 1. Install

<p align="center"><img src="assets/step-1-install.png" alt="Install Wise Review" width="100%"></p>

Open the [latest release](https://github.com/Jackietomtam/wise-review/releases/latest) and download the file for your computer.

**Mac (Apple silicon)**
1. Download `Wise-Review-…-mac-arm64.pkg`.
2. Open it and follow the steps. The installer puts **Wise Review** in **Applications**.
3. macOS will say it can't verify the installer, because it is not notarized by Apple. Click **Done** (not *Move to Trash*), then open **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway** next to the Wise Review installer. Enter your password and click **Open**. You only need to do this once per download.

<p align="center"><img src="assets/mac-open-anyway.png" alt="Click Done, then System Settings → Privacy &amp; Security → Open Anyway" width="100%"></p>

**Windows 10/11 (64-bit)**
1. Download `Wise-Review-…-win-x64-setup.exe`.
2. Run it. If **Windows protected your PC** (SmartScreen) appears, click **More info**, then **Run anyway**. This appears because the installer is not code-signed.
3. Follow the steps. You can choose the install folder. Wise Review is added to the Start menu and the desktop.

---

## 2. Study

<p align="center"><img src="assets/step-2-study.png" alt="Study each chapter in three steps" width="100%"></p>

Open a course to see its **learning path**. Every chapter has three steps:

| Step | What you do | Tip |
| --- | --- | --- |
| **01 Quick Start** | Flip flashcards and rate each one **Know it** or **Needs work**. | Click the card or press <kbd>Space</kbd> to flip, <kbd>←</kbd> <kbd>→</kbd> to move. |
| **02 Test** | Answer questions. The explanation appears right after you submit. | Press <kbd>1</kbd>–<kbd>9</kbd> to pick an option and <kbd>Enter</kbd> to submit. |
| **03 Review** | Practise the questions you missed, plus related follow-up questions. | Unlocks after the test. Finish it to earn the chapter's last star. |

The sidebar has more places to practise:

- **Review center**: items that are due or still weak.
- **Mistake book**: every question you got wrong, with your notes.
- **Difficult flashcards**: cards you marked **Needs work**.
- **Question bank**: browse and search every question in the course.
- **Statistics**: your accuracy and flashcard ratings.

A built-in **focus timer** suggests a short break every 25 minutes. You can change or turn it off in **Settings**.

---

## 3. Make your own course with AI

<p align="center"><img src="assets/step-3-ai-course.png" alt="Make a course with AI" width="100%"></p>

You don't need to write questions by hand. An AI assistant can build the whole course from your materials.

1. **Download the authoring kit.** On the course library, click **Manage** → **+ Add course** → **Download authoring kit (ZIP)**. The kit contains the instructions (prompt) for the AI and a sample course to copy from.
2. **Send it to an AI with your materials.** Open Claude, ChatGPT or another AI assistant. Attach the ZIP **and** your course materials, such as slides, lecture notes, a textbook chapter or past exams. Then ask something like:
   > *Follow the authoring prompt in this kit and turn my attached materials into a Wise Review course JSON file.*
3. **Import the result.** The AI returns a `.json` file. Back in **+ Add course**, click **Choose JSON file** and select it. The new course appears in your library.

**Tips for a better course**
- Give the AI the full material for one chapter at a time if your files are large.
- Ask it to fix anything you don't like ("make chapter 2 harder", "add more flashcards") and import the new file again.
- Check the questions before an exam. AI can make mistakes.

---

## 4. AI study assistant

<p align="center"><img src="assets/step-4-ai-assistant.png" alt="AI study assistant" width="100%"></p>

The study assistant explains wrong answers and answers questions about the material. It's optional and uses your own AI provider.

**Set it up once**
1. Go to **Settings → AI assistant**.
2. Fill in the **API endpoint**, **Model** and **API key** of any provider that offers an OpenAI-compatible Chat Completions API. Your provider's documentation lists these values.
3. Click **Save API key**.

**Use it**
- After a wrong answer, click **Ask AI about this mistake**. The question and your answer are attached automatically.
- Click **Use as mistake note** under a reply to save it to your mistake book.
- Open the assistant any time with the round button in the bottom-right corner. You can attach TXT, MD, CSV or JSON files up to 1 MB, and earlier chats are kept under **History**.

Your API key is stored securely on your computer. Any usage cost is billed by your provider, not by Wise Review.

---

## 5. Translation

<p align="center"><img src="assets/step-5-translation.png" alt="Translation" width="100%"></p>

Keep the original wording you'll see in the exam, with a translation line right underneath every question, option, explanation and flashcard.

**Set it up once**
1. In the [Microsoft Azure portal](https://portal.azure.com), create a **Translator** resource. The free tier is enough for most students.
2. Copy one of its **keys** and its **region** (for example `westeurope` or `eastasia`).
3. In Wise Review, go to **Settings → Translation**. Pick your language under **Translate into**, paste the key and region, and click **Save translator key**.

**Use it**
- Press **译** on any question or flashcard to show the translation. Press it again to hide it. The setting applies everywhere.
- 15 languages are available, including Chinese (Simplified and Traditional), Portuguese, Spanish, French, German, Italian, Japanese, Korean, Russian, Arabic, Hindi and Vietnamese.
- Translations are saved on your computer, so each text is only translated once.

---

## FAQ

**Is it free?**
Yes, for personal, study and non-profit use. Commercial use is not permitted (see [License](#license)).

**Where is my data stored?**
Only on your computer: `~/Library/Application Support/Wise Review` on Mac, `%APPDATA%\Wise Review` on Windows. There is no account and nothing is uploaded. The only exceptions are the optional AI assistant and translation, which send the text you use them on to the provider you configured.

**How do I update?**
Mac: quit Wise Review and run the new `.pkg`. Windows: run the new setup file over the old version. Your courses and progress are kept.

**Does it work on Intel Macs or Windows on ARM?**
Intel Macs are not supported at the moment. Windows on ARM can run the 64-bit Windows version through Windows' built-in emulation.

**My computer says the app can't be opened.**
Mac: click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway** ([see the picture](#1-install)). Windows: click **More info**, then **Run anyway**. You only need to do this once.

---

## License

Free for personal, study and non-profit use under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use is not permitted.
