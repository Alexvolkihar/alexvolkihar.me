---
title: "Kitsugi: a Japanese learning app, mended with gold"
date: 2026-12-07T00:00:00Z
lang: en
art: random
image: /images/kitsugi-accueil.png
duration: 9min
description: Kitsugi puts spaced repetition, kanji, grammar, reading and thirty-five games into one personal app for learning Japanese. What it does and how it is built.
---

> **English Version** | [Version Française](/posts/kitsugi-fr) | [日本語版](/posts/kitsugi-ja)

Kitsugi is an app I built for myself to learn Japanese. It started from a few lines: Tae Kim's grammar guide, kanji and kana exercises, texts to understand, vocabulary lists by level, and a way to collect the words from the texts I studied.

The name comes from 金継ぎ (*kintsugi*), repairing pottery with gold. You glue your knowledge back together, and the cracks are part of the object. The interface is in French.

![The Kitsugi home page: kanji to review, new kanji and the ways to study](/images/kitsugi-accueil.png)

It is a personal app. The repository is private and there is no public version to try.

## Reviewing

The core is spaced repetition for kanji and vocabulary, brought together in a daily review. It uses the SM-2 algorithm. A new card starts with an ease factor of 2.5. A correct answer moves it up one step: first review the next day, then six days later, then each gap is the previous one multiplied by the ease factor, and never shorter than the previous gap plus one day. The ease factor rises with easy answers and falls with hesitant ones, but never below 1.3. A wrong answer sends the card back to the start with a one-day gap and leaves the ease factor alone.

In flashcard mode you choose the grade yourself (forgot, hesitated, perfect). In the other modes the grade comes from the answer. Every review is written to a log, in the same transaction as the progress, so the "reviewed today" count and the history only count real reviews. A word that is not due earns nothing, even if you send it twice: the check that it is due is atomic on the server. New words are capped at 20 a day, so a long list cannot bury tomorrow's reviews.

Vocabulary comes in 145 lists, from N5 to N1: by theme, by estimated level, from video games, and eight lists of phrases of every kind (opinions, formal politeness at work, proverbs, idioms, casual speech, apologies and refusals, phone and messages, formal written style).

![The vocabulary lists: your progress by level from N5 to N1, filters and themes](/images/kitsugi-vocabulaire.png)

Words can be reviewed four ways: flashcard, choosing the meaning, typing the reading, and listening. In listening mode the word is spoken but not written. Typing accepts every valid reading: 日本 can be にほん or にっぽん.

One rule paid off everywhere: the server only sends the answer after the question. In choice and typing modes, neither the reading nor the meaning is in the HTTP response, and grading happens on the server.

![A vocabulary review card: a word to translate with four choices](/images/kitsugi-revision-mots.png)

## Kanji

Each page gives the meaning in French and English, the readings, an animated stroke order, words that use the character, example sentences and a mnemonic story built from its components.

![The page for 時: meaning, stroke order, the story with the sun and the temple, then the readings](/images/kitsugi-kanji.png)

The database holds 13,108 kanji. All 2,230 kanji with a JLPT level have a story, on top of the 214 radicals. You can also write them from memory, given the meaning and reading: each stroke is checked for order, direction and shape.

The "draw from memory" page also trains kana and the 214 radicals. You choose how much help you get: none, a few strokes, a faint outline, or a guided stroke by stroke. A light or full grid is available, and a stroke is checked for its order, its direction and its shape.

![Draw from memory: the meaning and readings are given, the canvas stays empty](/images/kitsugi-tracer.png)

## Grammar

The grammar section has 257 lessons in 49 chapters. The first block is Tae Kim's guide, 27 lessons, which I only reformatted. Around it, twelve courses written for the app, each split into chapters that go from the idea to the traps:

- **Kana**: hiragana, the sounds to complete (dakuten, small kana), katakana, then foreign words, look-alike characters and fast reading.
- **Radicals**: what a radical is, the 214 Kangxi radicals in eight lessons, and a review.
- **Particles**: what a particle does, then place, time, means and limits, linking, listing and asking, limiting and nuancing, and a last chapter on the usual mix-ups (は and が, に and で).
- **Verbs**: groups and base forms, the て and た forms, negation, potential and passive, causative and causative-passive, conditionals, volitional and imperative.
- **Numbers and dates**, **counters**, **kanji readings** (principles, phonetic series, sound changes, special readings), **keigo** (polite, honorific, humble, then real situations), **onomatopoeia** (sounds, states and feelings, manga) and **pronunciation** (moras, Tokyo pitch accent, from the sentence to the ear).
- **JLPT structures**: the patterns that come up in the exam, in six lessons from N3 to N1: decisions and changes, probability, cause and concession, time and conditions, necessity and risk, and the formal written style.
- **School kanji**: 102 lessons for grades 1 to 6, generated from the database, with ten kanji per lesson.

Each lesson has the same shape: a short explanation, key points, annotated examples with furigana on every kanji, and quick checks placed inside the text. You can bookmark a lesson and attach notes to it. The exercises (several thousand, of every kind: choice, fill in the blank, typed answer in Japanese) belong to a lesson, so a lesson can be practised on its own.

![One of the written lessons: explanation, key points and annotated examples](/images/kitsugi-lecon.png)

Grammar uses the same spaced repetition as the rest. When a practice session draws at least three exercises from a single lesson, its score schedules the lesson: 80% or more counts as a perfect answer, 60% as a hesitant one, less as a failure. A lesson you finished a day ago and never reviewed also comes up. The "to review" list then shows lessons, not just words. Courses and the parts of each lesson fold away, and the app remembers which ones you closed. One page gathers every note and every bookmarked lesson, with search, editing and deletion.

A daily goal tracks how many lessons you want to finish each day, with a streak and the time spent. An "insights" panel lists the lessons that are due for review. On the lesson page you can bookmark it and write notes.

![The notes and bookmarks page: every note, with its lesson, editable and searchable](/images/kitsugi-notes.png)

## Practice and typing

A mixed practice session draws kanji, kana and fill-in-the-blank exercises in a single sitting, and ends with a score. The same engine runs the exercises tied to one grammar lesson or one Genki lesson.

The typing game has two modes, words and sentences. You type the reading, in rōmaji or on a Japanese keyboard, and the app converts it to kana as you go. A hint shows the next key, and you can switch it off. You pick where the words come from: your own words in review first, or the lists of one level, from N5 to N1. Speed is measured in correct keystrokes per minute, from the intervals between keys only, and the server refuses anything above 900 a minute. A session earns points and a personal record, but no review: typing a word that is on screen is not remembering it.

![The typing game at N2: the word, its reading in kana and the next key to press](/images/kitsugi-frappe.png)

## Reading

The reading section has 67 short texts, from N5 to N1: stories, sketches, messages, articles and two collections of classic haiku by Bashō, Buson, Issa and Shiki. Each comes with optional furigana, sentence-by-sentence translation, audio and questions. You can also paste your own text: known words get their reading and meaning. When the app does not know, it shows nothing rather than inventing a reading.

The haiku collections have one poem per line, with the poet's name and a translation, and the classical readings (蛙 is read かわず).

![An N5 text with furigana, listen buttons and translation on demand](/images/kitsugi-lecture.png)

![A collection of haiku at N1, with furigana, audio and translation](/images/kitsugi-haiku.png)

![Pasting a text: known words are underlined and give their reading and meaning](/images/kitsugi-coller.png)

## Dictionary, sentences and sound

A dictionary page searches Jisho.org from inside the app, with a cache and a delay between requests so as not to hammer the service. A word page lists the lists and lessons where it appears and shows example sentences: first those written in the lessons, then those written for the word, then Tatoeba, each with its source.

Anywhere Japanese appears, a tap on a kanji opens its page in a small window. Furigana can be hidden, and a button reads a word or a sentence aloud with your browser's voice. The theme can be light or dark, and the top bar keeps eleven entries so that it does not scroll on a laptop.

## Progress

Progress is computed from your real history, never stored twice: XP, levels and 124 achievements, from a first review to 365 days of study, from a first perfect text to a finished course. Some are playful, like reviewing before 8 am or after 10 pm.

The home page shows the next kanji due and your progress, and the achievements page groups the 124 achievements by category. A few examples: first review, ten perfect texts, a month of study, a finished course.

![The achievements page: level, XP and achievements by category](/images/kitsugi-succes.png)

## Genki

The Genki textbooks are supported for people who own them: audio, pages and exercises stay on the machine and are never in the repository.

## Thirty-five games

This is the part that grew the most. No game counts as a review: typing a word that is on screen is not remembering it. The games page has a search box, filters by family, a "resume" row and favourites, and each game has a picture taken from the game itself.

![The games page: search, filters by family and a card with a picture for each game](/images/kitsugi-jeux.png)

**Around kanji.** One puzzle slides components that only fuse the right way round: 日 to the left of 月 makes 明. The kanji workshop applies the same rule to a tiny factory, where the welder assembles according to the side each part arrives from. Every level is checked by a solver or by a solution replayed in the tests.

![The kanji workshop: 日 arrives from the left, 月 from the right, and 明 comes out of the welder](/images/kitsugi-atelier.png)

**Long adventures.** Seven games with saves, each about a genre rather than a single mechanic. You befriend word spirits and make them battle. You run a mountain farm, with seasons, fishing and a mine. You light up a hot-spring town and learn who deserves which level of politeness. You keep a shop by day and dive into its cellars at night. You learn words by photographing a neighbourhood in 3D, you fly a paper crane through a sleeping wind, or you travel from Hakodate to Kagoshima while the interface turns Japanese, word by word, as you learn to use them.

![A terraced mountain farm in spring: fields, a stone wall, a water wheel and the tool bar](/images/kitsugi-ferme.png)

![The journey game in Hakodate under snow, with Japanese signs and a villager who has a request](/images/kitsugi-voyage.png)

**Worlds.** The river village is an isometric village life where you farm, fish and talk to people with the right counters and the right level of politeness. The block garden is a 3D world to explore and build, on a WebGL2 engine written for it. Whatever you aim at has its Japanese name.

![The river village in spring: thatched houses, the field, cherry trees and villagers](/images/kitsugi-village.png)

![The block garden: two stalls, torii gates and lanterns in a world of cubes](/images/kitsugi-blocs.png)

**The rest.** A 3D action RPG, a pixel-art platformer, a railway management game, a ten-day convenience store training, a mystery in Edo where your politeness changes the answers, paper-theatre folk tales, a karuta of the hundred poets, a model of Kyoto.

![The model of Kyoto: mountains, rivers and thirty-five places to touch](/images/kitsugi-kyoto.png)

![The railway game: a map with rivers and villages where you lay track](/images/kitsugi-train.png)

Art and sound are produced by code.

## Under the hood

- **Front end**: Vue 3, Vite, Pinia, plain CSS with variables, three.js for the 3D scenes.
- **Back end**: NestJS, Prisma and PostgreSQL.
- **Shared types** between the two, in an npm monorepo.
- **Tests**: about 770 unit tests on the server, 1,100 on the front end, functional tests against a real database and journeys in a real browser. All of it runs on every push.
- **Weight**: every page loads on demand, and so do the 3D engines and the chart on the home page. The code needed to open the app went from 602 KB to 191 KB.

Game rules are pure computation, kept apart from drawing. That is what makes it possible to prove a level can be solved without opening a browser. It also made a round of performance work simple: a game that is paused or off screen stops drawing, a 3D scene releases its graphics context when you leave, and sound stops when the tab is hidden.

My favourite example comes from karuta. The hundred poems were typed without a reference file. In karuta each poem has a *kimariji*, the shortest opening that tells it apart from the other 99, and the distribution of their lengths is known: 7, 42, 37, 6, 2 and 6. A test recomputes it from the texts. It failed at first, because of a forgotten pronunciation rule: 逢ふ is read おう. The check only covers the openings, but it checks them far better than a quick reread.

## Sources

- [Tae Kim's](https://guidetojapanese.org) grammar guide, CC BY-NC-SA.
- [KanjiVG](https://kanjivg.tagaini.net) strokes by Ulrich Apel, CC BY-SA 3.0.
- [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project) and [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) from the EDRDG, CC BY-SA.
- Kanji data: [kanji-data](https://github.com/davidluzgouveia/kanji-data).
- Example sentences from [Tatoeba](https://tatoeba.org), CC BY 2.0 FR.
- The Genki textbooks belong to The Japan Times and are not distributed.
