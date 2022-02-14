## PBL Plan
Goal was to implement these different types of code into our technicals to ensure they blend into our website, but are still able to be shown for the Create Task. There are 4 different written types of code: Data Abstraction, Managing Complexity, Procedural Abstraction, and Algorithm Implementation.  

StudyOwl is a studying website that encourages students to learn in a more efficient manner. One of the main features of the studyowl is the StudyRoom where students are inserted into the right environment to concentrate. While there are many features to help students focus, the studyowl team believes that hard word should be balanced with small breaks to give the brain time to reset. This learning strategy will be implemented in a BreakRoom which directly compliments our StudyRoom. Inside the break room will be mind stimulating games so that students can improve their logic and reasoning skills even while not studying. These games will be part of the create task project and include word games, memory games, etc.

## Ideas
Ideas: Hangman(string-man), Guess the word, Tic-Tac-Toe, Complex games, Memory game

Hangman - 5 letter word, user guesses different letters. if the letter is in the word then the spot gets filled in, if not, a man gains his limbs one by one. (Possible idea: implement words with an API)

Word Guess - user has 6 chances to guess a 5 letter word. user guesses different 5 letter words until they guess the right one. For every guess letters that are present in the actual word are indicated and letters that are in the correct spot are also indicated. (Possible idea: implement words with an API)

## Requirements
| Requirements       | Description | Implementation|
| :----:     |    :----:   |    :----:     |
| Program Purpose and Function| Program runs including input, program functionality, output| Input will come from user entering different words/letters to be able to guess the word. Program output will be returning if the word is correct or if the letter is correct     |
|  Data Abstraction  | Includes two program code segments showing data being stored in list and data from list being used in program | Letters/words that the user inputs is stored in a list. Then a random math function will be used to pick a word from the list for the user to guess.     |
| Managing Complexity   | Shows code that uses a list to manage the complexity of the program. The list should be used because it is needed not just for the sake of the grade.   |  Instead of the letters of the word being stored in individual variables, they are stored in a list. Without this list the code will be unorganized and the list allows the letters to be called easier.    |
|  Procedural Abstraction  |  A function to check if the word guessed is correct will be called in multiple places.   |  A function to check if the word guessed is correct will be called in multiple places.    |
| Algorithm Implementation|  Includes sequencing, selection and iteration. The algorithm should be student developed, and it should be descriptive and self-explanatory.  |Algorithm will select each letter in the list/word, iteration will check that each letter matches the real word for every element in list, sequencing will allow for algorithm to return if letter matches or not.     |
## Wireframe
![word guess wireframe](https://github.com/samayass/flask_portfolio/blob/9d196ce48d3a8683b0230110d5ab68d6dadccfde/githubimages/wordleWF.png)

[Code Commit 1](https://github.com/samayass/flask_portfolio/commit/17adccebde779badb2b6f5340382d161f4b29e64) <br>
[Code Commit 2](https://github.com/samayass/flask_portfolio/commit/5b4a49a7b980d15017302dae55bbafe49d7c9abc) <br>
[Code Commit 3](https://github.com/samayass/flask_portfolio/commit/1b3d2a5e7c42bb73bdaaf1deafab5e6854887e19)






