# Gradia: case study (work in progress)

> **Status:** design phase complete for v0.1, build in progress.

![Gradia hi-fi screens: Home, Catalogue, Reader with word sheet, Library](images/hifi-screens.png)

## The problem

Most language apps teach in drills: flashcards, streaks and isolated sentences. People who love reading already have a better teacher, which is stories. But a book in a new language is a wall: on page one, everything is unknown.

**Gradia** is a reading app that lets you learn a language through classic books you'd enjoy anyway. Chapter 1 is almost all in your language, with a few words swapped into the new one. As the book goes on, more and more of the text switches over, so by the last chapter you are reading mostly in the new language without ever hitting the wall.

Luxembourgish is the first language, French follows, and the product is designed to be language-agnostic.

## Who it's for

Adults who love books and are new, or nearly new, to a language. Typical readers are people who moved country, partners of native speakers and returning heritage learners. They read on the sofa or the commute, in short sessions, and they've never heard of "progressive translation".

That last point shaped many of the decisions below. **Every screen has to work for someone meeting the concept for the first time.**

## Two learning ideas behind it

- **Comprehensible input** (Stephen Krashen): we acquire language by understanding messages slightly above our level, not by memorising rules.
- **Progressive translation:** the share of the new language grows gradually through the book, so the input stays comprehensible as the reader grows.

## Wireframes

![Wireframes: getting started and browsing](images/wireframes-getting-started.png)
![Wireframes: reading, library and resources](images/wireframes-reading.png)

## Key decisions

### 1. Don't ask people to choose a level they can't judge yet

The first design asked new readers to pick how much of the new language to start with. Iterations on the wording didn't fix it, because the problem wasn't the copy: **people can't judge a level for a reading method they haven't tried.**

I looked at how other products handle this: games that adapt quietly, Kindle's Word Wise slider, Babbel's Toucan extension, and the placement tests in Duolingo and Busuu. From those I set four principles:

- **Don't ask before they can answer:** ask once they've read a chapter, not on day one.
- **Show, don't describe:** any control changes the real page, so readers see the effect.
- **Start gently, change any time:** everyone begins at an easy level, and adjusting is always one tap away, with nothing lost.
- **Talk about feelings, not percentages:** "too easy" or "a bit much", never "15%".

**Outcome:**
- Everyone starts gently.
- A **live slider** in the reading settings changes the real page as you drag it, so readers can adjust whenever they like.
- After chapter 1 only, one check-in asks "How did that feel?"
- A "tap the words you know" check is planned for later, to suggest a setting and pre-fill the word bank.


### 2. Marked words must look neutral, never "right" or "wrong"

Red, orange and pink read as errors, and green reads as correct, but a marked word is neither. It just means "new language here". Marked words use **cobalt with an underline and a faint tint**, so they never rely on colour alone. That covers colour-blind readers and the option to turn marking off.

![Word marking: red reads as a mistake, green as correct, cobalt as simply new language](images/word-marking.png)

### 3. Tapping a word never leaves the story

Tapping a word opens a bottom sheet with:
- the word with its article ("d’Buch")
- a plain-language note on gender
- audio
- the original English sentence
- any grammar rule it unlocks

The reader never leaves the page, so the reading flow is protected.

## Visual design

**Brief:** playful and bright, but calm and slightly editorial, with a warm, bookish feel.

- **Colour:** paper background, night-ink text, a lilac brand colour, cobalt for marked words, dusk and moss for support, plus ochre, terracotta, burgundy, plum and glow as accents. The accents appear only in illustration and book spines, never in UI states.
- **Type:**
  - Fraunces for headings, a soft serif with character
  - Literata for reading, designed for long-form e-reading
  - Inter for the interface
- **Surfaces:** flat paper with soft two-layer shadows, no texture and no hard shadows.
- **Illustration:** covers and spines are hand-illustrated (my own work in progress), with titles set as real text so they stay accessible and translatable.

![Final style system](images/style-system.png)

---

© 2026 [saphieabayomi](https://github.com/saphieabayomi). All rights reserved.
