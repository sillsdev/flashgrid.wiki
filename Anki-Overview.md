There is a lot of good documentation available, such as the [[Anki Manual|http://ankisrs.net/docs/manual.html]]) and [[Youtube channel|https://www.youtube.com/channel/UCFt1oYUNiwkMaJTSZiFEodQ]]. But here is a quick overview of some relevant concepts and features.

## Records are called Notes

A record is a collection of data fields; Anki calls these notes. For example if you've created a Note Type called Vocab and added several fields to it, then every note you create of that type will have those fields. One of those notes might look like this:

    Note of type MyVocab:`
      MyWord: comer`
      MyMeaning: to eat`
      MyExample: No como pescados vivos.`
      MyTranslation: I don't eat live fish.`

In Anki, the actual flashcards are just little automatically generated records that point back to their underlying Note. This means that you can have several cards all based on one Note, and Anki manages them for you--you don't have to paste and edit your data in multiple places. For example, you could tell Anki to automatically create four different cards for each MyVocab note. Here's one simple card template:

    Card1:
      Front: {{MyMeaning}}
      Back: {{MyWord}}

Which would give us cards like this one, which gives you an English meaning and asks you to remember the Spanish word:

    Front: to eat
    Back: comer

Let's make the next card template a bit more helpful:

    Card2:
      Front: {{MyWord}}
      Back: {{MyMeaning}}; {{MyExample}}; {{MyTranslation}}

Which would give us cards like this one:

    Front: comer
    Back: to eat; No como pescados vivos.; I don't eat live fish.

We could make two similar cards for MyExample/MyTranslation.

Anki displays notes and cards together in a single view, so it *looks* like there are multiple copies of the data, but really there's just one note and four cards:

[[screenshotzz]]

Anki also lets you include images and audio in your notes and make use of them in your cards.

## Multi-sided cards are called notes with multiple cards

## SRS


