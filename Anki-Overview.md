There is a lot of good documentation available, such as the [[Anki Manual|http://ankisrs.net/docs/manual.html]]) and [[Youtube channel|https://www.youtube.com/channel/UCFt1oYUNiwkMaJTSZiFEodQ]]. But here is a quick overview of some relevant features and concepts.

**To drill (review cards):** From the main Anki screen ("Decks"), click directly on the name of the deck, then click Study Now.

For more direct control over drilling, see the SRS section below, and also <http://ankisrs.net/docs/manual.html#filtered-decks-&-cramming>

**To edit records:** From the main Anki screen ("Decks"), click Browse, then select a filter. Usually you'll want to select your deck's name or a specific Note Type's name. Find the record you want to edit and click its row, then edit its data fields. To insert an existing media file into a field, either click the paper clip button, or enter the file name in this format: `[sound:SomeSoundBite.mp3]` . You can also use the record button to add audio. 

(Note: to manually enter images filenames, you can specify `<img src="SomeImage.jpg">` ; however, you actually have to specify something like `(img src="SomeImage.jpg")` and then use find/replace to replace ) and then ( with angle brackets. The paper clip button, or the importer, are much easier unless you're bulk processing lots of image filenames already in Anki.)

**To create records:** Open the Browse view, choose your deck, then click Add.

OR, from the main screen, click Add, then choose the target deck from the dropdown list.

**To create a new deck:** From the main Anki screen ("Decks"), click the "Create Deck" button at the bottom, then give it a name. You can add new cards of any Note Type to any deck.

**To add a new Note Type or a new field:** Tools, Manage Note Types.

OR, while browsing, click the the "Fields..." button.

**To create or tweak a flashcard template:** The "Cards..." button is right next to the "Fields..." button (see above). <See: http://ankisrs.net/docs/manual.html#cards-and-templates>

## Records are called Notes

A computer database record is a collection of data fields; Anki calls these records 'notes'. For example, if you've created a Note Type called MyVocab and added several fields to it, then every note you create of that type will have those fields on it. One of those notes might look like this:

    Note of type MyVocab:`
      MyWord: comer`
      MyMeaning: to eat`
      MyExample: No como pescados vivos.`
      MyTranslation: I don't eat live fish.`

## Multi-sided cards are called Notes-with-multiple-cards

In Anki, the actual flashcards are just little automatically-generated records that point back to their underlying Note. (These little records keep track of how soon that card is due, etc.) This means that you can have several cards all based on one Note, and Anki manages them for you--you don't have to paste and edit your data in multiple places. For example, you could tell Anki to automatically create four different cards for each MyVocab note. Here's the first one:

    Card1:
      Front: {{MyMeaning}}
      Back: {{MyWord}}

Which would give us cards like this one, which gives you an English meaning and asks you to remember the Spanish word:

Front:

    to eat

Back:

     comer

Let's make the second card template a bit more helpful:

    Card2:
      Front: {{MyWord}}
      Back: {{MyMeaning}}; {{MyExample}}; {{MyTranslation}}

Which would give us cards like this one:

Front:

    comer

Back:

            to eat
    No como pescados vivos
    I don't eat live fish.

We could make similar card templates (Card3, Card4) for MyExample and MyTranslation.

Anki displays notes and cards together in a single view, so it *looks* like there are multiple copies of the Note record, but really there's just one Note and four cards. When you edit any of the cards (using the pane below), you are really editing the Note, so the data in all four is instantly up-to-date.

Screenshot:
[[images/notesAndRecordsMarked.png]]

Anki also lets you include images and audio in your Notes and make use of them in your cards.

## Spaced Repetition System (SRS)

Anki uses a special process call SRS to present your cards to you in a prioritized way. Cards that you can answer easily will be shown less often than cards you have difficulty with.

This is why Anki asks you whether you got the answer right, and how hard it was.

If you want to control exactly which cards you're going to review right now, and the "Custom Study" button's aren't what you want, try going to Browse view and tagging the cards you want, then use "Custom Study" on that tag. Or, you can use Tool, Create Filtered Deck... Then, after you've reviewed a card in that deck, it will drop out (it still knows its own home deck.)

<http://ankisrs.net/docs/manual.html#filtered-decks-&-cramming>

