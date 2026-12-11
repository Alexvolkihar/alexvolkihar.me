---
title: "Kitsugi: a Japanese learning app, mended with gold"
date: 2026-12-07T00:00:00Z
lang: en
art: random
image: /images/kitsugi-accueil.png
duration: 7min
description: Kitsugi puts spaced repetition, kanji, grammar, reading and thirty-five games into one personal app for learning Japanese. What it does and how it is built.
---

> **English Version** | [Version Française](/posts/kitsugi-fr) | [日本語版](/posts/kitsugi-ja)

I wanted an app to learn Japanese, and I described it in a few lines: Tae Kim's grammar guide, kanji and kana exercises, texts to understand, vocabulary lists by level, and a way to collect the words from the texts I studied. It has grown a lot since.

It is called Kitsugi, after 金継ぎ (*kintsugi*), repairing pottery with gold. The interface takes the name seriously: cream paper, midnight blue ink, and a crack across each card that mends in gold when the answer is right.

![The home page: how many kanji are waiting to be mended, and where to start](/images/kitsugi-accueil.png)

It is a personal app, with a French interface. The repository is private and there is no public version to try.

A three-minute tour, no sound:

<video controls muted playsinline preload="metadata" poster="/images/kitsugi-accueil.png" src="/videos/kitsugi-demo.mp4" style="width:100%"></video>

## Reviewing

Everything revolves around the daily review: due kanji, then due words, scheduled by the SM-2 algorithm. A right answer pushes a card further and further away. A wrong one brings it back the next day. New words are capped at 20 a day, so that a long list does not bury next week's reviews.

Words are reviewed in four ways: flip card, pick the meaning, type the reading, and listening, where the word is spoken and never written. Typing accepts every valid reading: 日本 can be にほん or にっぽん.

![Reviewing a word: type its reading in hiragana](/images/kitsugi-revision-mots.png)

One rule served me everywhere: the server only sends the answer after the question. In choice or typing mode, neither the reading nor the meaning is in the HTTP response, and marking happens on the server.

## Kanji

The database holds 13,108 kanji. Each one has its meaning, readings, animated stroke order, words that use it and example sentences. The 2,230 kanji with a JLPT level also have a story to remember them by, built from their components, and so do the 214 radicals.

![The 時 page: meaning, stroke order and the story with the sun and the temple](/images/kitsugi-kanji.png)

You can also draw them from memory, given the meaning and readings. Every stroke is checked for order, direction and shape. Help is adjustable: none, a few strokes, a faint outline or guided tracing.

![Drawing from memory: meaning and readings are given, the canvas is empty](/images/kitsugi-tracer.png)

## Vocabulary and grammar

About 4,300 words in 221 lists: by theme, by level, taken from video games, by frequency, plus phrase lists (workplace politeness, proverbs, casual speech, phone calls…).

![The vocabulary lists, with progress by level](/images/kitsugi-vocabulaire.png)

Grammar has 257 lessons in 49 chapters. There is Tae Kim's guide, which I only reformatted, and courses written for the app: kana, radicals, particles, verbs, numbers, counters, kanji readings, keigo, JLPT patterns, onomatopoeia and pronunciation.

![A lesson on は, が and を: explanation, table and key points](/images/kitsugi-lecon.png)

A lesson's exercises schedule it into spaced repetition. A lesson you did badly on comes back by itself, just like a word.

## Reading and typing

67 short texts, from N5 to N1, with furigana you can hide, translations, audio and comprehension questions. Among them, haiku by Bashō, Buson, Issa and Shiki.

![An N5 text, with its words and questions alongside](/images/kitsugi-lecture.png)

![Haiku by Bashō and Issa, one per line](/images/kitsugi-haiku.png)

You can paste your own text: known words get their reading and meaning. When the app does not know, it shows nothing rather than a made-up reading.

![A pasted text: recognised words are underlined](/images/kitsugi-coller.png)

The typing game asks you to type the reading of a word or sentence, in rōmaji or with a Japanese keyboard. Speed is measured from the gaps between keystrokes. It earns points but no review: typing a word that is on screen is not remembering it.

![The typing game at N2, with the next key as a hint](/images/kitsugi-frappe.png)

## Thirty-five games

This is the part that overflowed the most. The games page has search, categories and favourites.

![The games page](/images/kitsugi-jeux.png)

Some work on kanji. In *Mend the pieces*, components slide and only weld the right way round: 日 to the left of 月 makes 明. The *kanji workshop* applies the same rule to a small factory.

![The kanji workshop: 日 comes in from the left, 月 from the right, 明 leaves the welder](/images/kitsugi-atelier.png)

Others are full games with saves: a mountain farm with its seasons, a journey from Hakodate to Kagoshima where the interface turns into Japanese word by word, a village where the politeness level you choose matters, a 3D world of blocks.

![The terraced farm in spring](/images/kitsugi-ferme.png)

![The journey, in snowy Hakodate](/images/kitsugi-voyage.png)

![The river village](/images/kitsugi-village.png)

![The block garden](/images/kitsugi-blocs.png)

![Kyoto as a model](/images/kitsugi-kyoto.png)

![The valley line, a railway game](/images/kitsugi-train.png)

Drawings and sounds are generated by code.

## Progress

XP, levels and 124 achievements are recomputed from the real history and never stored twice. A counter cannot tell a different story from the reviews you actually did.

![The achievements page](/images/kitsugi-succes.png)

If you own the Genki textbooks, the app also follows their lessons. The files stay on your machine and are never in the repository.

## Under the hood

- **Front end**: Vue 3, Vite, Pinia, native CSS with variables, three.js for 3D.
- **Back end**: NestJS, Prisma, PostgreSQL, with shared types in an npm monorepo.
- **Tests**: 784 unit tests on the server, 1,258 on the front end, functional tests against a real database and browser journeys.

After the visual redesign I measured every screen on a slow simulated phone. Two surprises. A 1.4 MB Japanese font was downloaded on every page, even without a single kanji: the login page took 8 seconds to show, against 1.2 after the fix. And the kanji list drew all 13,108 tiles at once: 24 seconds. It now shows 500, with a button for more, and appears in 2.

Game rules are pure computation, separate from drawing. That makes it possible to prove a level can be solved without opening a browser.

My favourite example comes from karuta. I had typed the hundred poems with no reference file. In karuta, each poem has a 決まり字, the shortest opening that tells it apart from the other 99, and the spread of their lengths is known: 7, 42, 37, 6, 2 and 6. A test recomputes it from the texts. It failed at first, because of a forgotten pronunciation rule: 逢ふ reads おう. This check only covers the openings, but it verifies them far better than a quick reread.

## Sources

- [Tae Kim's](https://guidetojapanese.org) grammar guide, CC BY-NC-SA.
- [KanjiVG](https://kanjivg.tagaini.net) strokes by Ulrich Apel, CC BY-SA 3.0.
- [KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project) and [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) from EDRDG, CC BY-SA.
- Kanji data: [kanji-data](https://github.com/davidluzgouveia/kanji-data).
- Example sentences from [Tatoeba](https://tatoeba.org), CC BY 2.0 FR.
- The Genki textbooks belong to The Japan Times and are not distributed.
