# Runtime Analysis
For each method of the tasks give a runtime analysis in Big-O notation and a description of why it has this runtime.

**If you have implemented new methods not listed you must add these as well, e.g. any helper methods. You need to show how you analyzed any methods used by the methods listed below.**

The runtime should be expressed using these three parameters:
   * `n` - number of words in the list allWords
   * `m` - number of words in the list possibleWords
   * `k` - number of letters in the wordleWords


## Task 1 - matchWord
* `WordleAnswer::matchWord`: O(k)
    * *The method has four for loops which run k times each, each line inside every for loop has a runtime of O(k), this gives a total runtime of O(k). Every line in wordleAnswer::matchWord has a described runtime, for more information.* 

## Task 2 - EliminateStrategy
* `WordleWordList::eliminateWords`: O(m*k)
    * *The method eliminate words contains one for loop which is run m through all possible answers, so m times. Inside of the for loop each line equates to O(1), except the method isPossibleWord, which takes inn matchWord, which is O(k), this equals to a big O of 
    O(m*k). Every line in WordleWordList::eliminateWords has a described runtime, for more information.*

## Task 3 - FrequencyStrategy
* `FrequencyStrategy::makeGuess`: O(m*k)
    * *The method makeGuess, has two help functions letterFrequencies, and wordScore in WordleUtils. It also uses eliminatewords, and has one for loop. It uses eliminate words, outside of any loop giving a runtime of O(k*m). LetterFrequencies is outside of any loop, giving a runtime of O(m*k). Word score is inside the for loop, wordScore in itself has a runtime of O(k), the for loop run m times giving a O(k*m) for the for loop. This in total equates to 3*O(k*m), so O(k*m). Every line in FrequencyStrategy::makeGuess and its help methods, has a described runtime, for more information.*



# Task 4 - Make your own (better) AI
For this task you do not need to give a runtime analysis. 
Instead, you must explain your code. What was your idea for getting a better result? What is your strategy?

My code checks which word on average eliminates the most words from possibleAnswers, it does this by brute-forcing every possible combination of guess and answer. Example: guess1=hello, than it will how many words it will eliminate if answer1=abbat, answer2=abback, .... for all answers. After one loop it will do the same for guess2... However this approach takes a long time if the list size is large or the string are long. To make it faster i implemented parallel processing, when that was implemented it took just above one minute to play 200 games, still to slow. To make it faster i reduced the possibleAnswers by half until the list was less 2000 words. I chose the words by random by shuffling the list. Currently on my pc it will play 200 games around 40 secs on average, and 3.54 average guesses. In myStrategy you can choose to increase or decrease MAX_LIST_SIZE, currently 2000, to either improve speed or average guesses. Decreasing it to 1000, makes it run 200 games in 20 seconds, but average guesses go up to 3.625