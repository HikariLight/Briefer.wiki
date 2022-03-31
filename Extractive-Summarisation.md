## Basic idea

We don't alter or rephrase the text, we score each sentence in the input and extract the sentences that have the highest scores, i.e., the ones that are most meaningful.

## How it works:

![Diagram of the summarisation algorithm](https://i.imgur.com/Jig86wr.png)

### Step 1: Tokenise the text

Break up the original text into a list of words.

### Step 2: Filter the tokenised words:

Go over the list of words and take out the most common words that aren't contextually meaningful. Ex: "To, For, a,".

### Step 3: Map the Words

Organise all the words in a hash table, where the keys are the words and the values are the words' frequency.

### Step 4: Score the words

Find the most frequent word.
Divide the words' frequency by the most frequent word's count.

### Step 5: Tokenise Sentences:

Create a list of all sentences

### Step 6: Score Sentences:

Calculate the score of each sentence based on the word scores map created in step 4.

### Step 7: Calculate the threshold:

We define the threshold as the average sentence score.

### Step 8: Extract Sentences:

Include the sentences whose score is greater than the threshold in the summary.