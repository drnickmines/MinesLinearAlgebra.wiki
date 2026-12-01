We've recently seen two things: (1) We can turn images into vectors and (2) Neural networks can find the hidden patterns in large piles of data. Today, we will take these ideas and adapt them to *Natural Language Processing* (NLP). We will see a very abbreviated introduction to Large Language Models (LLMs). In particular, we will see how ideas from linear algebra are inside the Artificial Intelligence (AI) that we now see all around us. 

There are various possible goals in NLP. In order from easiest to hardest:

* Sentiment Classification. *Is the review - "If you like overpriced hamburgers, go here." - negative or positive?*
* Translation. *Translate this review into Spanish.*
* Text generation. *Write a review.*

Each of the processes above involves converting words to vectors. This is a nontrivial problem, and we will spend most of our time in this lesson on it.

# Words to Vectors

We will outline the major ideas of Word2Vec, which is what early LLMs used (our techiniques in this area are evolving rapidly!).

## Vocabulary

The first thing we need is a list of words, a vocabulary. There are 600,000 words in the Oxford English Dictionary, the average English speaker knows 20,000-30,000 words, and 3,000 words is sufficient for 85% of everyday conversations. Modern LLMs essentially include all of the words, but they break them down in clever ways (like including -ing, re-, anti-, -s, etc. in the vocabulary list with root words, an idea called "tokenization") to reduce the total number of words required.

We'll use a small sample vocabulary to illustrate some of the ideas in this lesson. Suppose we wanted to do some form of NLP using the following vocabulary of 10 words:

$$\large \text{Vocabulary }=\lbrace{dog, poodle, pug, apple, banana, cherry, eats, likes, red, small \rbrace}$$ 

## Vectors

We can't do linear algebra on words! We need to convert our set of words to a set of vectors, just like we did with our images of handwritten digits. Words are trickier than 28x28 black and white images, though.

Our first thought is to just assign a standard basis vector to each word:

$$\large \vec{v}_{poodle}=\begin{bmatrix} 1 \\ 
0 \\
0 \\
\vdots \\
0\end{bmatrix},\vec{v}_{pug}=\begin{bmatrix} 0 \\ 
1 \\
0 \\
\vdots \\
0\end{bmatrix},\dots, \vec{v}_{small}=\begin{bmatrix} 0 \\ 
0 \\
0 \\
\vdots \\
1\end{bmatrix}$$

>[!NOTE]
>We call the vectors for individual words *vector embeddings*.

If we do this for a vocabulary of 500,000 words, we'll have 500,000 unit basis vectors in $\large \mathbb{R}^{500,000}$. There are two problems with this idea:

1. $\large\mathbb{R}^{500,000}$ is HUGE! This is a computational nightmare, and it's also just too much space (too many directions).
2. In this system, every word is orthogonal and equidistant from every other word, which makes it impossible to compare words. We probably want $`\large \vec{v}_{poodle}`$ to be closer in some sense to $`\large \vec{v}_{pug}`$ than to $`\large \vec{v}_{banana}`$.

So we won't be assigning our words to be the standard unit basis vectors. 

## Linear Dependence

If $\large\mathbb{R}^{500,000}$ is too big, then what is the right size? Modern LLMs are using a dimension around 500, so they have vector embeddings in $\large\mathbb{R}^{500}$.

Now, if we have $500,000$ vectors (words) in $\large\mathbb{R}^{500}$, what can we say about the set of vectors? This is a linearly dependent set! Most of our words are able to be written as linear combinations of other words! This is desirable! We want linear combinations such as $`\large \vec{v}_{raccoon}=\vec{v}_{trash}+\vec{v}_{panda}`$.

In our small example, we'll use $\large R^2$ for our 10 words, maybe having words as follows:

$$\large \vec{v}_{poodle}=\begin{bmatrix}
0.9\\
0.1\end{bmatrix}\quad\vec{v}_{pug}=\begin{bmatrix}
0.85\\
0.15
\end{bmatrix}\quad\vec{v}_{dog}=\begin{bmatrix}
0.7\\
0.3\end{bmatrix}\quad\dots\quad\vec{v}_{small}=\begin{bmatrix}
0.2\\
0.8\end{bmatrix}$$ 

## Closeness

We said we'd like $`\large \vec{v}_{poodle}`$ to be close to $`\vec{v}_{pug}`$. These two words will often be used similarly or close to each other in sentences. How will we measure closeness? We have two options:

1. Vector norm $`\large \lVert \vec{v}_{poodle}-\vec{v}_{pug} \rVert`$.
2. Cosine similarity $`\large\displaystyle \frac{\vec{v}_{poodle}\cdot \vec{v}_{pug}}{\lVert\vec{v}_{poodle}\rVert \lVert \vec{v}_{pug}\rVert}`$.

Between these two, we use the dot product (cosine similarity). The word meanings, connotations, etc. are encoded in direction and not length of the vectors, so the dot product is perfect.

# The Vector Embeddings

Quick recap: we want to turn 500,000 words into vectors of length 500. We can't just assign each word to its own basis vector. We want vectors from similar words to point in similar directions.

>[!IMPORTANT]
>This is too hard to do by hand! There are too many words, too many connections to consider, too many subtle word connections we'd never consider, and too many dimensions. Instead, **we must learn the vector embeddings from data.** We need to train the vectors, and the training data is actual writing...a lot of actual writing.

## The Neural Network

>[!NOTE]
>Just like other sections of these notes, this section presents a simplified idea of reality. The reality includes many little details and exceptions that can't be discussed in this introduction.

How do we train the vectors? We use a large neural network. How large? For some models, there are over *400 billion* parameters! There can be as many as 100 intermediate layers! That creates the type of immensely complex network which is required to handle NLP.

>[!IMPORTANT]
>The neural network we studied in this class for handwriting recognition was a simple, forward directed NN. The neural networks in LLMs are more complicated; they are neural networks for sequential data because order and context matter with words (as opposed to pixels). The NN's used in LLMs are called *transformers*

What goes into the NN? The input layer is a word (a vector of length 500), or possibly a phrase (a $500\times 4$ matrix).

What comes out on the other end of all the matrix multiplications involving billions of parameters? A vector of length 500,000, containing probabilities for all 500,000 words!

The output of the NN is a probability that one word will appear near another word in a sentence, given mathematically as:

$$\large P(\vec{v}_{poodle}|\vec{v}_{pug})=\frac{e^{\vec{v}_{poodle}\cdot\vec{v}_{pug}}}{\sum_{word_i} e^{\vec{v}_{pug}\cdot\vec{v}_{word_i}}}$$

* This is the probability that the word *poodle* appears near the word *pug* in a sentence. 
* The denominator is a sum over all 500,000 words, so the probabilities are all relative to that total.
* For *poodle*, there are 500,000 of these probabilties, one for each word in our vocabulary. We believe $`P(\vec{v}_{poodle}|\vec{v}_{pug})`$ will be greater than $`\large P(\vec{v}_{poodle}|\vec{v}_{diagonalization})`$.
* The exponential function in this definition serves the purpose of making all the probabilities positive (since dot products can be negative or positive).

## Training

To train the network, we need actual values for $`\large P(\vec{v}_{word.i}|\vec{v}_{word.j})`$. These are found by reading! We take mountains of actual text, and we read it. As we read, if the words *mountain* and *glacier* appear within a few words of each other, nudge those vectors closer to each other (which naturally nudges other words away). If the word *hypothermia* rarely appears within 3 words of the word *orangutan*, those vectors will naturally not end up pointing in the same direction.

We initially pick all word vector embeddings to be random. Each word is a length 500 vector consisting of randomly generated numbers. There is no correlation between *poodle* and *pug* until after the training. 

>[!IMPORTANT]
>There is a very important difference between the optimization of these NLP neural networks and the handwriting recognition neural network of our lab. In the NLP optimization process, the inputs (the embedded word vectors) themselves are allowed to be adjusted. During the optimization process, the words go from random to structured! Similar words are slightly nudged to point in similar directions. Dissimilar words are slightly nudged to point in orthogonal directions.

### The Toy Example

In our toy example, perhaps the initial embeddings look like this:

$$\large \vec{v}_{poodle}=\begin{bmatrix}
0.34\\
0.94\end{bmatrix}\quad\vec{v}_{pug}=\begin{bmatrix}
-0.82\\
0.57
\end{bmatrix}\quad\dots\quad\vec{v}_{red}=\begin{bmatrix}
0.45\\
0.89\end{bmatrix}\quad\vec{v}_{small}=\begin{bmatrix}
0.93\\
-0.37\end{bmatrix}$$ 

Our training text consists of two-word phrases:

### Pet Phrases
* `dog eats`, `poodle eats`, `pug eats`
* `dog likes`, `poodle likes`, `pug likes`
* `dog small`, `poodle small`, `pug small`
* `dog small`, `poodle small`, `pug small`

### Fruit Phrases
* `eats apple`, `eats banana`, `eats cherry`
* `likes apple`, `likes banana`, `likes cherry`
* `small apple`, `small banana`, `small cherry`
* `red apple`, `red apple`, `red cherry`

We count the probabilities for $`\large P(\vec{v}_{word.i}|\vec{v}_{poodle})`$. We get word counts for words associated with *poodle*, a word which appears 4 times in our training text:

* poodle eats (1 time)
* poodle likes (1 time)
* poodle small (2 times)
* poodle red (0 times)
* poodle banana (0 times)

That means that, for the word *poodle*, the probabilities for an associated word are:

* $`\large P(\vec{v}_{small}|\vec{v}_{poodle})=0.5`$
* $`\large P(\vec{v}_{eats}|\vec{v}_{poodle})=0.25`$
* $`\large P(\vec{v}_{likes}|\vec{v}_{poodle})=0.25`$
* $`\large P(\vec{v}_{red}|\vec{v}_{poodle})=0`$

Looking at our untrained model:

* $`\large \vec{v}_{poodle}\cdot\vec{v}_{red}=0.99`$. Because this is positive, the model predicts a high probability for "red poodle" even though the actual probability from the training data is small.
* $`\large \vec{v}_{poodle}\cdot\vec{v}_{small}=-0.03`$. This is close to 0, so the model predicts a low probability for "small poodle" even though the actual probability from the training data is large.

As a result, the optimization algorithm will nudge $`\large \vec{v}_{poodle}`$ and $`\large \vec{v}_{small}`$ closer together to increase $`\large P(\vec{v}_{small}|\vec{v}_{poodle})`$. It will push $`\large \vec{v}_{poodle}`$ and $`\large \vec{v}_{red}`$ further apart.

Now, after full optimization, our vectors may look more like this:

$$\large \vec{v}_{poodle}=\begin{bmatrix}
0.9\\
0.4\end{bmatrix}
\quad\vec{v}_{pug}=\begin{bmatrix}
0.85\\
0.5
\end{bmatrix}
\quad\vec{v}_{small}=\begin{bmatrix}
0.8\\
0.6
\end{bmatrix}
\quad\quad\vec{v}_{red}=\begin{bmatrix}
-0.8\\
0.6\end{bmatrix}
\quad\vec{v}_{apple}=\begin{bmatrix}
-0.9\\
0.4\end{bmatrix}$$

We can compute the cosine similarity $\large \displaystyle \frac{\vec{x}\cdot\vec{y}}{\lVert \vec{x}\rVert\lVert \vec{y}\rVert}$ for words:

* The cosine similarity for *poodle* and *pug* is 0.993.
* The cosine similarity for *poodle* and *apple* is -0.67.

>[!IMPORTANT]
>We see that *poodle* and *pug* end up close together, even though they never appear in the same phrase in the training data. They both get nudged toward similar words and away from similar words! This is how embeddings capture word meanings.

## Implementation

For a big LLM, the training/optimization takes a very large amount of computation and time. Once the NN is trained, though, we can use it relatively efficiently. Enter a prompt "Tell me a story", and the model will put those four words in order into the input layer of the NN as a $\large 500\times 4$ matrix. That input will churn through the NN machine, and the output will be a vector of 500,000 probabilities for the next word.

>[!IMPORTANT]
>At this point in the process, the model will select the next word *at random* based on the likelihoods in the output vector. Maybe there's a 5% chance the next word is "Once" and a 3% chance the next word is "In" and a $0.00001\%$ chance the next word is "Quadratic". It will select the next word based on these probabilities. This is why LLMs produce different texts even with the same inputs. They are *stochastic* rather than *deterministic*. 

## Summary and Example

If I enter the prompt "write the first verse of a Bob Dylan song about eigenvectors" into Gemini, I get the following:

>Well, the matrix man comes knocking with a heavy iron wheel,
Twisting up the highway, changing how the spaces feel,
He’s rotating all the fences, he’s stretching out the plain,
Making every crooked shadow dance inside the pouring rain.
But there’s one lonesome arrow standing stubborn on the floor—
You can scale it up or down, man, it just points where it pointed before.

Let's look at the (greatly simplified!) flow that led to this amazing result. Here are the steps in order (omitting complicated CS details):

1. The 11 words of my prompt each correspond to a vector of length 500. This prompt can be converted to a $\large 500\times 11$ matrix.
2. The matrix goes into the NN, and the output of many matrix multiplications (and the nonlinear transformations as well) is a vector of length 500,000 with probabilities for the next word.
3. The model generates a random number and selects a first word based on all the probabilities of all the 500,000 options.
4. Repeat with phrases until the entire verse is complete.

# Consequences, or, What Do We Get?

We've outlined a high level view of an LLM. What happens to words as we optimize the embeddings? Here are some of the neat results:

* Embedding vectors are hierarchically clustered: a cluster of dog breeds within a cluster of mammals within a cluster of animals...
* Analogies become linear algebra: "Berlin is to Germany as Paris is to France" looks like this in terms of embedding vectors:

$$\large \vec{v}_{France}\approx \vec{v}_{Germany}-\vec{v}_{Berlin}+\vec{v}_{Paris}$$

A latent vector $`\large \vec{v}_{A.is.the.capital.city.of.B}`$, a hidden direction within the vector space, emerges. We didn't set out to learn this, but forcing the embedding vectors to be good at predicting word co-occurrance forces this to occur. There is structure among the word embeddings such that:

$$\large \vec{v}_{Peru}-\vec{v}_{Lima}\approx\vec{v}_{A.is.the.capital.city.of.B}$$

## Bias

One consequence of the training process is that the embedding vectors inherit whatever biases are present in the training data. A study on trained words from 2016 showed relationships between trained vectors like the following:

$$\large \vec{v}_{queen}\approx \vec{v}_{king}-\vec{v}_{man}+\vec{v}_{woman}$$

$$\large \vec{v}_{homemaker}\approx \vec{v}_{computer.programmer}-\vec{v}_{man}+\vec{v}_{woman}$$

The word embeddings have learned an outdated and undesirable stereotype!

## Debiasing

How do we correct biases in trained words? One group suggests the following approach:

1. Identify pairs of words that ought to have a gender difference (man, woman), (father, mother), (brother, sister).
2. Create a "gender direction" by averaging over many pairs of words:

$$\vec{v}_{gender} = \frac{1}{m}\sum_{i=1}^m\left(\vec{v}_{male.word.i}-\vec{v}_{female.word.i}\right)$$

3. Words that ought to be gender neutral (computer programmer, nurse) *should be* orthogonal to $`\large\text{Span}\lbrace \vec{v}_{gender}\rbrace`$. We know how to make this happen using projections!

$$\large \text{Replace }\quad \vec{v}_{computer.programmer} \quad\text{ with }\quad \vec{v}_{computer.programmer}-\text{proj}_{\vec{v}_{gender}}\vec{v}_{computer.programmer}$$

We remove from $`\vec{v}_{computer.programmer}`$ the part of that vector that lies in the subspace $`\large\text{Span}\lbrace \vec{v}_{gender}\rbrace`$! Very clever! 

Things like this can help NLP models, but they are not cure-alls. This is very much an open question in NLP. 

# Conclusion

We've given a broad (and simplified) introduction to NLP and LLMs. These rely on ideas from MATH332: vectors, matrices, matrix multiplication, vector spaces, directions, projections, linear combinations, and neural networks.

Disclaimer: LLMs were not used in the creation of these notes, but Gemini was used to proofread them! 


