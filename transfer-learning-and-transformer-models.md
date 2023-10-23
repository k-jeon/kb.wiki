# Transfer learning and Transformer models (ML Tech Talks)

## Outline

* Encoding Text
* Language Modeling and Transformers
* Transfer Learning and BERT

## Encoding Text

* Encode text into a numerical representation
  * Naive: words are **discrete** and independent tokens
    * Build a dictionary of tokens
    * Assign an index to each token
    * Use the "one-hot" embedding of the tokens (One-hot vector)
  * More realistic view: words are continuous vectors in an N-dimensional space
    * Continuous vector: real values
    * Embeddings can encode multiple aspects of a token:
      * queen = [0.1, -0.3, 1.2, -0.4, 0.02, 1.1, -0.25, ...]
      * e.g., the first three encode gender, the next three encode the part of speech, etc.
      * the mechanism to express relationships is relative vector distance

## Language Modeling

Traditionally, language modeling is defined as the task of estimating
- P(word_n | word_n-1, ...)
More generally, 
- P(text | context)

So generally, language modeling refers to predicting a piece of text given some textual context.

* 2013 Word2Vec
* 2014 Recurring Neural Networks popularized for LMs
* 2017 Transformers

### Word2vec

Disadvantages:
* **Problem**: word embedding are context-independent
* Ideally, representations should be **contextual**

### RNN

The RNN Encoder: Unfolding in Time

* Internal cell (Hidden states, Hi)
* Contextual embeddings Yi

Disadvantages
1. Slow: O(N) in the number of tokens N
2. Vanishing Gradient: cannot process very long sequences
3. Unidirectional: process text left to right, unlike humans
   * on the river bank
   * on the bank of the river

### Transformer

So let's see how the transformer works. As before, we're going to start with a sentence,
like, "on the river bank they", hoping that the model will fill in the blank.
Note that this time, for the missing token, I'm passing a special token called the MASK.
And this is part of the vocabulary, so it's just like a regular token.
The first step is to look up these words in an embedding table and get some non-contextual
embedding, Xi. And then we're going to feed every token into a box that is called self-attention.
Self-attention is one of the main building blocks for transformers.
Self-attention works by taking into account or paying attention to all of the other tokens.

So when embedding position 0, we do take into account all of the other positions 1 through 5.

### The Transformer Encoder

For simplicity, the presentation of the transformer encoder in these slides omits certain
details:
* Residual/skip connections
* Layer normalization
* Dropout
* ...

Disadvantages:

1. Computationally intense: O(N^2L)
  * L: Number of layers
  * N: Number of input tokens
2. Input must have a fixed number of tokens
  * Because the number of position embeddings needs to be finite
  * All inputs are truncated or padded to e.g. 512 tokens


## Transfer Learning

## BERT

* BERT is a Transformer Encoder trained on Wikipedia
* Readily available for download on English, Chinese, and Multilingual (104 languages)

