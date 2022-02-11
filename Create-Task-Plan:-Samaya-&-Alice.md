     Goal was to implement these different types of code into our technicals to ensure they blend into our website, but are still able to be shown for the Create Task. There are 4 different written types of code: Data Abstraction, Managing Complexity, Procedural Abstraction, and Algorithm Implementation.  

Ideas: **hangman(string-man), guess the word,** tic-tac-toe, complex games, memory game

hangman - 5 letter word, user guesses different letters. if the letter is in the word then the spot gets filled in, if not, a man gains his limbs one by one. 

wordle - user has 6 chances to guess a 5 letter word. user guesses different 5 letter words until they guess the right one. For every guess letters that are present in the actual word are indicated and letters that are in the correct spot are also indicated. 

Program Purpose and Function: program runs including input, program functionality, output
* input will come from user entering different words/letters. Program output will be returning if the word is correct or if the letter is correct

Data Abstraction: Includes two program code segments showing data being stored in list and data from list being used in program
* letters/words that the user inputs is stored in a list.

Managing Complexity: 
* instead of the letters of the word being stored in individual variables, they are stored in a list.

Procedural Abstraction: a function to check if the word guessed is correct will be called in multiple places. 
* a function to check if the word guessed is correct will be called in multiple places.

Algorithm Implementation: 
* algorithm well select each letter in the list/word, iteration will check that each letter matches the real word for every element in list, sequencing will allow for algorithm to return if letter matches or not