<H3>NAME : Rishikesh S</H3>
<H3>REGISTER NO. : 212225240118</H3>
<H3>EX. NO. : 8 </H3>
<H3>DATE : 09/12/2026 </H3>
<H1 ALIGN =CENTER>Implementation of Semantic ANalysis</H1>
<H3>Aim: to perform Parts of speech identification and Synonym using Natural Language Processing (NLP) techniques. </H3> 
 <BR>
<h3>Algorithm:</h3>
Step 1: Import the nltk library.<br>
Step 2: Download the 'punkt', 'wordnet', and 'averaged_perceptron_tagger' resources.<br>
Step 3:Accept user input for the text.<br>
Step 4:Tokenize the input text into words using the word_tokenize function.<br>
Step 5:Iterate through each word in the tokenized text.<br>
•	Perform part-of-speech tagging on the tokenized words using nltk.pos_tag.<br>
•	Print each word along with its corresponding part-of-speech tag.<br>
•	For each verb , iterate through its synsets (sets of synonyms) using wordnet.synsets(word).<br>
•	Extract synonyms and antonyms using lemma.name() and lemma.antonyms()[0].name() respectively.<br>
•	Print the unique sets of synonyms and antonyms.

<H3>Program:</H3>

```
import nltk
nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
nltk.download('wordnet')
from nltk.tokenize import word_tokenize
from nltk.corpus import wordnet

# Accept user input
sentence = input('Enter a sentence: ')

# Tokenize the sentence into words
tokens = word_tokenize(sentence)

# Identify the parts of speech for each word
pos_tags = nltk.pos_tag(tokens)

# Print the parts of speech
print('\nParts of Speech:')
for word, tag in pos_tags:
    print(f'  {word}: {tag}')

# Save verbs in a list
Veb_words = [word for word, tag in pos_tags if tag.startswith('VB')]

# Identify synonyms and antonyms for each word
synonyms = []
antonyms = []
for word in Veb_words:
    for syn in wordnet.synsets(word):
        for lemma in syn.lemmas():
            synonyms.append(lemma.name())
            if lemma.antonyms():
                antonyms.append(lemma.antonyms()[0].name())

# Print the synonyms and antonyms
print('Synonyms:', set(synonyms))
print('Antonyms:', set(antonyms))

```

<H3>Output</H3>

<img width="3096" height="630" alt="image" src="https://github.com/user-attachments/assets/0a0af646-dd07-401c-88ac-c5273ffb6ba4" />

<H3>Result:</H3>
Thus ,the program to perform the Parts of Speech identification and Synonymis executed sucessfully.
