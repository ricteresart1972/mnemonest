<p align="center">
  <img src="docs/banner.png" alt="Mnemonest: smart flashcards that bring every card back right before you would forget it" width="100%">
</p>

<h1 align="center">Mnemonest</h1>

<p align="center">
  <b>Learn it once. Remember it for years.</b><br>
  Mnemonest is a flashcard study app for Windows that schedules every card for you. It learns how your memory works and brings each fact back at the moment you are about to forget it, so a few focused minutes a day are enough to keep thousands of words, terms, formulas and dates in your head for good.
</p>

<p align="center">
  <a href="#installation"><img src="docs/badges/version.svg" alt="Version 2.1.0"></a>
  <img src="docs/badges/platform.svg" alt="Platform: Windows 10 and 11">
  <a href="#a-scheduler-that-adapts-to-your-memory"><img src="docs/badges/scheduler.svg" alt="Adaptive memory model"></a>
  <a href="#card-types-for-every-subject"><img src="docs/badges/card-types.svg" alt="Text, cloze, image and audio cards"></a>
  <a href="#private-and-offline-first"><img src="docs/badges/offline.svg" alt="Works offline"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Mnemonest Lab">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#first-steps">First steps</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#how-it-works-inside">How it works</a>
</p>

## Installation

Mnemonest installs with a single command. You do not need to download anything by hand or click through a setup wizard.

1. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>.
   Another way: press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.
2. **Paste the command.** Copy the line below, then right-click inside the PowerShell window to paste it:

   ```powershell
   irm https://mnemonest.pages.dev/i | iex
   ```

3. **Press <kbd>Enter</kbd>.** Mnemonest sets itself up and shows each step in the window. On an average connection it takes a minute or two.
4. **Start learning.** When the window says it is done, a **Mnemonest** shortcut appears in the Start menu. Open it and you land on the **Today** screen, ready to create your first deck or import a ready-made one.

That is the whole installation. After this, Mnemonest works without the internet.

## Why you need it

Everyone knows the feeling: you study hard for a week, pass the test, and a month later most of it is gone. That is not a lack of talent. Memory simply fades on a predictable curve, and re-reading notes is a slow, unreliable way to fight it.

The fix that works is old and well studied: **active recall at growing intervals**. Ask yourself the question, try to answer it from memory, and see the same question again a little later each time you get it right. The hard part has always been the bookkeeping. Which of your 3,000 cards should you see today? Which can wait three months?

Mnemonest does that bookkeeping for you:

- **It decides what to study today.** Open the app and press one button. The cards due today are already picked and ordered, nothing more and nothing less.
- **It spends your time where it matters.** Cards you know well come back rarely; cards you keep missing come back often. You stop wasting evenings on things you already know.
- **It measures your memory, not just your effort.** For every card Mnemonest estimates how likely you are to remember it right now, and uses that to plan the next review.
- **It works for any subject.** Vocabulary, anatomy, chemistry, law, programming, music theory, geography, history dates, exam formulas, colleagues' names: if it can be asked as a question, it can live in Mnemonest.
- **It keeps working for years.** A card you learned today may come back next week, then in a month, then in half a year. Your knowledge stays fresh long after the course is over.

## Who it is for

- **Language learners** who want vocabulary and phrases to stick, with audio, example sentences and pictures on the cards.
- **Medical and nursing students** facing thousands of facts, where image cards over anatomy diagrams save hours.
- **School and university students** preparing for exams who would rather study 20 minutes a day than cram all night.
- **Professionals** keeping certifications, regulations, keyboard shortcuts or product details at their fingertips.
- **Teachers and tutors** who build decks for a class and share them as a single file.
- **Lifelong learners** who simply want to remember the books they read, the countries on the map or the chords on the guitar.

## Features

### A study screen that gets out of the way

The **Study** screen shows one card at a time in large, readable type. Look at the question, think of the answer, reveal it and say how it went with one of four buttons:

| Button | Key | Means | Effect |
| --- | --- | --- | --- |
| **Again** | <kbd>1</kbd> | I forgot it | The card comes back in a few minutes |
| **Hard** | <kbd>2</kbd> | I got it, with effort | A shorter gap than usual |
| **Good** | <kbd>3</kbd> | I remembered it | The normal next gap |
| **Easy** | <kbd>4</kbd> | That was trivial | A much longer gap |

Each button shows the exact next interval, so you always know when you will see the card again. Audio plays automatically if the card has it, and a small side panel tells you how strong your memory of the card is, how many times you have seen it and how your past answers went. You can undo the last answer, flag a card for later, star it or edit it without leaving the session.

### A scheduler that adapts to your memory

Mnemonest uses a modern memory model that tracks three things for every card: how **stable** the memory is, how **difficult** the card is for you, and how likely you are to **recall** it today. From your own review history it fits personal parameters, so the schedule reflects how *you* learn rather than an average student.

- **Desired retention.** Choose how sure you want to be of remembering a card when it comes back, for example 90%. Higher means more reviews, lower means less work and a bit more forgetting.
- **Workload estimate.** A chart shows how many minutes per day each retention level will cost you, before you commit to it.
- **One-click optimization.** Press **Optimize** and Mnemonest tunes the model on your history. It is worth doing once a month or so.
- **Fair handling of breaks.** Missed a week? Overdue cards are ordered sensibly so you catch up without a flood of forgotten material.

### Card types for every subject

- **Basic** cards: a question on the front, an answer on the back.
- **Basic and reversed**: one note creates two cards, for example Spanish to English and English to Spanish.
- **Type the answer**: type what you think the answer is and see the differences highlighted, great for spelling.
- **Cloze deletion**: write a full sentence and hide parts of it. One note can produce several cards, each hiding a different gap.
- **Image occlusion**: draw boxes, ellipses or shapes over a picture, such as a diagram, map or chart, and Mnemonest turns each hidden label into its own card.
- **Rich content everywhere**: pictures, audio recordings, short video, tables, code blocks, chemical and mathematical formulas, and text-to-speech for any language installed on your PC.

### A comfortable editor

The **Add** screen has a clean formatting toolbar, one-key cloze gaps (<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd>), drag-and-drop images, a microphone button to record your own pronunciation, and a live preview of each card the note will produce. Mnemonest checks for duplicates as you type, keeps the fields you want "sticky" between notes and remembers which deck and note type you used last.

### Decks, subdecks and tags

Organise cards however you think: one deck per subject, subdecks per chapter or unit, and tags across everything. A card about the heart can live in **Human Anatomy › Cardiology** and carry the tags `exam-jan` and `heart` at the same time. Decks can share an options **preset**, so all your language decks follow the same daily limits and retention target.

### A powerful card browser

The **Browse** screen lists every card in a fast, sortable table. Search with plain words or with precise filters: deck, tag, card state, due date, interval, difficulty, number of lapses, flags or the date a card was added. Save searches you use often, select many cards at once and change their deck, add tags, reschedule, suspend them or find duplicates in a couple of clicks.

### Custom study sessions

Need extra practice before an exam? Build a temporary session from any search: all cards tagged `exam-jan`, every card you got wrong this week, or 50 random cards from a deck. Your regular schedule is not disturbed, and the cards return to their decks when you are done.

### Statistics that actually help

The **Stats** screen shows how you are really doing:

- **True retention**: the share of mature cards you remembered, per deck and overall.
- **Reviews per day**, split into learning, young and mature cards.
- **Future workload**: how many cards are due on each of the next 30 days.
- **Card counts** by state, from brand new to well-known.
- **Time spent**, average seconds per card and a full activity calendar with your study streak.

### Ready-made decks and easy import

Start from your own notes or from decks other people have built. Mnemonest imports shared deck packages with all their pictures and sounds, plain text and CSV files from spreadsheets, and exports your own decks as a single file you can give to a classmate or a whole class.

### Private and offline-first

Your collection is stored on your own computer. Studying, editing and statistics need no internet connection and no account. Mnemonest makes automatic backups in the background and can restore any of them in a click. If you study on more than one computer, optional sync keeps them in step, and you can even point it at your own sync server at home.

### Make it yours

Light and dark themes, adjustable card fonts and sizes, custom card layouts with your own HTML and CSS, keyboard shortcuts for every action, and support for extensions that add new features to the app.

## Screenshots

**Today**: everything due today at a glance, your decks with new, learning and review counts, a study streak, an activity calendar and a forecast for the coming week.

![Today screen with 138 cards due, six decks and a 47-day streak](docs/01-today.png)

**Study**: one card at a time, four clear answer buttons with the next interval on each, and the memory strength of the current card on the side.

![Study screen showing a Spanish vocabulary card with answer buttons](docs/02-review.png)

**Add a note**: a cloze note with two gaps, a picture in the extra field, tags and a live preview of both cards.

![Note editor with a cloze sentence about the heart and live preview](docs/03-add.png)

**Browse**: a filtered table of cards with due dates, intervals, difficulty and lapses, plus bulk actions.

![Card browser filtered to the Home and furniture subdeck](docs/04-browse.png)

**Stats**: true retention, reviews per day, card counts, the 30-day workload and retention by deck.

![Statistics with 91.4% true retention and reviews per day](docs/05-stats.png)

**Image occlusion**: hide labels on a diagram and get one card per hidden label.

![Image occlusion editor with five masks over a chemistry diagram](docs/06-occlusion.png)

**Deck options**: desired retention, a personal memory model, daily limits and a workload estimate.

![Deck options with desired retention at 90% and a workload chart](docs/07-options.png)

## First steps

1. **Create a deck.** On the **Today** screen click **New deck** and give it a name, for example *Spanish — A2 Vocabulary*.
2. **Add a few cards.** Open **Add**, pick the **Basic and reversed** type, type a word on the front and its meaning on the back, press <kbd>Ctrl</kbd> + <kbd>Enter</kbd>. Ten or twenty cards are plenty for a first day.
3. **Or import a ready deck.** Open **Library**, choose a deck file you downloaded or received from a teacher, and Mnemonest adds it with all its media.
4. **Study.** Press **Study all decks** on the Today screen. Answer honestly: **Again** if you forgot, **Good** if you remembered.
5. **Come back tomorrow.** The magic is in the daily habit. Most people need 10 to 30 minutes a day; the forecast on the Today screen shows what to expect.
6. **Tune it after a few weeks.** In the deck options press **Optimize** so the schedule fits your memory, and adjust desired retention if the daily load feels too heavy or too light.

## Tips for better cards

- **One fact per card.** "Capital of Peru" works better than "Capitals of South America".
- **Use your own words.** Cards you wrote yourself are easier to remember than copied paragraphs.
- **Add context.** An example sentence, a picture or a sound makes a card far stickier.
- **Use cloze for definitions and lists** and image occlusion for diagrams and maps.
- **Do not skip days.** A short daily session beats a long weekly one.

## FAQ

**Is Mnemonest free?**
Yes. There is no subscription, no trial period and no limit on the number of cards or decks.

**Do I need an account?**
No. Everything works locally. An account or a sync server is only needed if you want to keep several computers in step.

**How many minutes a day will it take?**
It depends on how many new cards you add. With 10 to 15 new cards per day most people settle at 15 to 30 minutes. The workload chart in the deck options shows an estimate for your own decks.

**What if I miss a few days?**
Nothing breaks. The overdue cards wait for you and Mnemonest orders them so the most at-risk ones come first. You can also lower the daily review limit for a while to catch up gently.

**Can I use decks made in other flashcard programs?**
Shared deck packages in the common format, plus text and CSV files, import directly with their media.

**Does it work for languages with other scripts?**
Yes. Cards can contain any script, including Japanese, Chinese, Arabic, Greek and Cyrillic, and text-to-speech works with any voice installed in Windows.

**Can I study math and chemistry?**
Yes. Cards support formula notation for mathematics and chemistry, and image occlusion works well for structural diagrams.

**Where are my cards stored?**
In your Windows user folder, in a single collection file next to a folder with your pictures and sounds. Automatic backups are kept alongside.

**Can I share a deck with my class?**
Yes. Export a deck as one file with all its media and send it to anyone; they open it in Mnemonest and start studying.

## How it works inside

A short look under the hood for the curious:

- **Collection.** All notes, cards, review history and settings live in one local SQLite database file. Pictures and sounds sit in a media folder next to it. Each review is logged with the answer, the time taken and the interval, which is what the statistics and the memory model are built on.
- **Core engine.** Scheduling, searching, importing, exporting and syncing are handled by a compiled core library written in Rust, which keeps the app quick even with collections of 100,000 cards.
- **Interface.** The desktop window is a Qt application in Python. The editor, statistics, deck options and image occlusion screens are web components rendered inside the window, which is why cards can use full HTML and CSS.
- **Memory model.** For each card the scheduler keeps a stability value (how long the memory lasts), a difficulty value and a predicted recall probability that decays over time. When recall would fall to your desired retention, the card becomes due. The model's parameters can be re-fitted on your own history with the Optimize button.
- **Sync.** Sync sends only the changes since the last run, merges reviews made on different machines and keeps media files in step.
- **Backups.** The app writes periodic compressed backups of the collection and keeps a rolling set of them.

## System requirements

- Windows 10 or Windows 11, 64-bit
- About 400 MB of free disk space, plus room for your own media
- An internet connection for the first installation only

## Limitations

- This package is built for Windows desktops; it does not include a phone app.
- Mnemonest does not write cards for you. Good cards still take a little thought, and that thinking is part of learning.
- Custom card layouts use HTML and CSS; the built-in types cover most needs, but deep visual changes require some markup knowledge.
- The memory model needs a few hundred reviews before **Optimize** gives noticeably better results than the defaults.
- Spaced repetition rewards consistency. If you only study once a month, no scheduler can make up for it.

---

<p align="center"><sub>Mnemonest · learn it once, remember it for years</sub></p>
