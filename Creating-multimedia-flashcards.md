In Anki, you create a Note record containing data and then Anki uses flashcard templates to automatically generate one or more flashcards that display that data. You can customize which fields each Note Type has; in this example we'll use two dictionary-oriented Note Types, LIFT_Word and LIFT_Sentence, which are [included in FlashGrab](https://github.com/sillsdev/flashgrab/blob/master/syncxml/samples/lift-dictionary.apkg). To 'install' it, just download and double-click the APKG file, or select it via File, Import.

Note: If you might want to customize the fields or flashcards, it's best to [clone these note types](Getting-started-by-cloning-an-existing-deck) and rename them, e.g. to MalayWord and MalaySentence. Below, we'll just use the names "Word" and "Sentence".

Click Add in the main Anki window, and the Add Notes dialog will appear. For language learning, you'd typically create either a Word card or a Sentence card. 

## Word cards

To create a set of Word flashcards, click the box next to "Type" and select "Word". ![Note type Selection Box](https://cloud.githubusercontent.com/assets/8202724/6044507/4d772264-ac59-11e4-977c-c33614633a78.PNG) 

Then fill in the following boxes (fields):

* Click inside the box next to where it says "Lex Audio" or "Audio". You can either a) record it right then or b) select a file to use. 

To a) record it right then, click the record button icon shown here. ![Word Record Button Circled](https://cloud.githubusercontent.com/assets/8202724/6044506/4d76cf76-ac59-11e4-94ec-492fd90ebf31.PNG). 

When you are finished recording, click "Stop".

To b) select a file to use, click on the paper clip icon shown here. ![Word Paper Clip Circled](https://cloud.githubusercontent.com/assets/8202724/6044508/4d77d61e-ac59-11e4-9383-d2ee239ca441.PNG)

Find the audio you want to insert, select it, and then click "Open". 

* If you have a written form, you can type it in the box next to where it says "Lexeme Form" or "Word".

* Type a gloss (brief definition) in the box next to where it says "Glosses" or "Meaning".

* Click inside the box next to where it says "Picture". Then click on the paper clip icon shown here. ![Word Paper Clip Circled](https://cloud.githubusercontent.com/assets/8202724/6044508/4d77d61e-ac59-11e4-9383-d2ee239ca441.PNG) 

Find the picture you want to insert, select it, and then click "Open". 

* Enter any relevant tags in the Tags box, separated by spaces. For example, if you were learning about numbers on day 4, you might tag most of that day's records with `d4 number` or `number d4`

## Sentence Cards

To create a sentence card, click the box next to "Type" and select "Sentences". ![Sentence Note Type Box Circled](https://cloud.githubusercontent.com/assets/8202724/6044503/4d67f8ca-ac59-11e4-977e-edd778187aa4.PNG)

Then fill in the following boxes (fields):

* Click inside the box next to where it says "Example Audio" or "Audio". You can either a) record it right then or b) select a file to use. 

To a) record it right then, click the record button icon shown here. ![Sentence Record Button Circled](https://cloud.githubusercontent.com/assets/8202724/6044504/4d7589e0-ac59-11e4-9417-1da5b31cf369.PNG) 

When you are finished recording, click "Stop".

To b) select a file to use, click on the paper clip icon shown here. ![Sentence Paper Clip Circled](https://cloud.githubusercontent.com/assets/8202724/6044505/4d76aadc-ac59-11e4-8aa4-2abf5674017f.PNG)

Find the audio you want to insert, select it, and then click "Open". 

* If you have a written form of the sentence/phrase, type it in the box next to where it says "Example" or "Sentence".

* Type the translation in the box next to where it says "Example Translations" or "Translation".

* Enter any relevant tags in the Tags box, separated by spaces. (See above.)

## Note from the Anki manual about making unique cards

Be sure to fill in whichever field is listed as the first one. You may need to reorder the fields: go to Browse, select a note of the right type, click the "Fields..." button, and Reposition.

_Anki checks the first field for uniqueness, so it will warn you if you enter two cards with a Front field of “apple” (for example). The uniqueness check is limited to the current note type, so if you’re studying multiple languages, two cards with the same Front would not be listed as duplicates as long as you had a different note type for each language._

_Anki doesn’t check for duplicates in other fields automatically for efficiency reasons, but the browser has a “Find Duplicates” function which you can run periodically._