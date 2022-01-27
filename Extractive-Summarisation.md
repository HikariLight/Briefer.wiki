## Basic idea

We don't alter or rephrase the text, we merely extract whole sentences that are more meaningful than the others and present them as output.

## How it works:

![Diagram of the summarisation algorithm](https://i.imgur.com/PrzgIHx.png)

### Step 1: Tokenise the text

Break up the original text into a list of words.

### Step 2: Filter the tokenised words:

Go over the list of words and take out the most common words that aren't contextually meaningful. Ex: "To, For, a,".

### Step 3: Weigh the words

Count the number of occurrences of each of the words.

### Step 4: Score the words

Find the most frequent word.
Divide the words' frequency by the most frequent word's count .

### Step 5: Tokenise Sentences:

Create a list of all sentences

### Step 6: Filter Sentences:

Take out all the spaces and punctuation that might make the sentence's words unrecognisable by the wordsMap.

### Step 7: Score Sentences:

Calculate weights of each sentence based on the words map created in step 4.

### Step 8: Calculate Average Score:

Calculate the average sentence score.

### Step 9: Extract Sentences:

Take all the sentences whose score is greater than the average score.