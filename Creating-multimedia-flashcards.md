In Anki, you create a Note record containing data and then Anki automatically generates one or more flashcards connected to that data. You can customize which fields each Note type has; in this example we'll use a dictionary-oriented note type, LIFT_Word, which is [included in FlashGrab](https://github.com/sillsdev/flashgrab/blob/master/syncxml/samples/lift-dictionary.apkg). To 'install' it, just download and double-click the APKG file, or select it via File, Import.

Click Add in the main Anki window, and the Add Notes dialog will appear. You can create either a LIFT_Word card or a LIFT_Sentence card. (Note: If you might want to customize the fields or flashcards, it's best to [clone these note types](Getting-started-by-cloning-an-existing-deck) and rename them, e.g. to MalayWord and MalaySentence.)

1) To create a word card, click the box next to "Type" [Screenshot with note type selection box circled] and select "LiftWords" [Is this the right new name, Jon]. Then fill in the following boxes:

Type in the word in the box next to where it says "Word".

Type in the gloss in the box next to where it says "Gloss".

Click inside the box next to where it says "Picture". Then click on the paper clip icon shown here [Screenshot with paper clip circled]. Find the picture you want to insert, select it, and then click "Open". 

Click inside the box next to where it says "Audio". You can either a) record it right then or b) select a file to use. 

To a) record it right then, click the record button icon shown here [Screenshot with the record button circled]. When you are finished recording, click "Stop".

To b) select a file to use, click on the paper clip icon shown here [Screenshot with paper clip circled]. Find the audio you want to insert, select it, and then click "Open". 


2) To create a sentence card, click the box next to "Type" [Screenshot with note type selection box circled] and select "LiftSentences" [Is this the right new name, Jon?]. Then fill in the following boxes:

Type in the sentence in the box next to where it says "Sentence".

Type in the gloss in the box next to where it says "Translation".

Click inside the box next to where it says "Audio". You can either a) record it right then or b) select a file to use. 

To a) record it right then, click the record button icon shown here [Screenshot with the record button circled]. When you are finished recording, click "Stop".

To b) select a file to use, click on the paper clip icon shown here [Screenshot with paper clip circled]. Find the audio you want to insert, select it, and then click "Open". 


Note from manual about making unique cards:

"Anki checks the first field for uniqueness, so it will warn you if you enter two cards with a Front field of “apple” (for example). The uniqueness check is limited to the current note type, so if you’re studying multiple languages, two cards with the same Front would not be listed as duplicates as long as you had a different note type for each language.

Anki doesn’t check for duplicates in other fields automatically for efficiency reasons, but the browser has a “Find Duplicates” function which you can run periodically."