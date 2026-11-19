We've recently seen two things: (1) We can turn images into vectors and (2) Neural networks can find the hidden patterns in large piles of data. Today, we will take these ideas and adapt them to *Natural Language Processing* (NLP). We will see a very abbreviated introduction to Large Language Models (LLMS). In particular, we will see how ideas from linear algebra are inside the Artificial Intelligence (AI) that we now see all around us. 

There are various possible goals in NLP. In order from easiest to hardest:

* Sentiment Classification. *Is the review - "If you like overpriced hamburgers, go here." - negative or positive?*
* Translation. *Translate this review into Spanish.*
* Text generation. *Write a review.*

Each of the processes above involve converting words to vectors. This is a nontrivial problem, and we will spend most of our time in this lesson on it.

# Words to Vectors

## Vocabulary

The first thing we need is a list of words, a vocabulary. There are 600,000 words in the Oxford English Dictionary, the average English speaker knows 20,000-30,000 words, and 3,000 words is sufficient for 85% of everyday conversations. Modern LLMs essentially include all of the words, but they break them down in clever ways (like including -ing, re-, anti-, -s, etc. in the vocabularly list with root words, an idea called "tokenization") to reduce the total number of words required.

Suppose we wanted to do some form of NLP using the following vocabulary of 17 words:

$$\large \text{Vocabulary }=\lbrace{dog, poodle, pug, apple, banana, horse, book, play, house, near, on, and, a, or, the,-s,-ed \rbrace}$$ 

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
0\end{bmatrix},\dots, \vec{v}_{the}=\begin{bmatrix} 0 \\ 
0 \\
0 \\
\vdots \\
1\end{bmatrix}$$

>[!NOTE]
>We call the vectors for individual words *vector embeddings*.

If we do this for a vocabulary of 500,000 words, we'll have 500,000 unit basis vectors in $\large \mathbb{R}^{500,000}$. There are two problems with this idea:

1. $\large\mathbb{R}^{500,000}$ is HUGE! This is a computational nightmare, and it's also just too much space (too many directions).
2. In this system, every very word is orthogonal and equidistant to every other word, which makes it impossible to compare words. We probably want $`\large \vec{v}_{poodle}`$ to be closer in some sense to $`\large \vec{v}_{pug}`$ than to $`\large \vec{v}_{banana}`$.

So we won't be assigning our words to be the standard unit basis vectors. 

## Linear Dependence

If $\large\mathbb{R}^{500,000}$ is too big, then what is the right size? Modern LLMs are using a dimension around 500, so they have vector embeddings in $\large\mathbb{R}^{500}$.

Now, if we have $500,000$ vectors (words) in $\large\mathbb{R}^{500}$, what can we say about the set of vectors? This is a linearly dependent set! Most of our words are able to be written as linear combinations of other words! This is desireable! We want linear combinations such as $`\large \vec{v}_{racoon}=\vec{v}_{trash}+\vec{v}_{panda}`$.

## Closeness

We said we'd like $`\large \vec{v}_{poodle}`$ to be close to $`\vec{v}_{pug}`$. These two words will often be used similarly or close to each other in sentences. How will we measure closeness? We have two options:

1. Vector norm $`\large \lVert \vec{v}_{poodle}-\vec{v}_{pug} \rVert`$.
2. Cosine similarity $`\large\displaystyle \frac{\vec{v}_{poodle}\cdot \vec{v}_{pug}}{\lVert\vec{v}_{poodle}\rVert \lVert \vec{v}_{pug}\rVert}`$. The denominator here is just 1 if we make all our words unit vectors...let's do that and just look at $`\large \vec{v}_{poodle}\cdot \vec{v}_{pug}`$.

Between these two, we use the dot product (cosine similarity). The word meanings, connotations, etc. are encoded in direction and not length of the vectors, so the dot product is perfect.

# The Vector Embeddings

Quick recap: we want to turn 500,000 words into vectors of length 500. We can't just assign each word to its own basis vector. We want vectors from similar words to point in similar directions.

>[!IMPORTANT]
>This is too hard to do by hand! There are too many words, too many connections to consider, too many subtle word connections we'd never consider, and too many dimensions. Instead, **we must learn the vector embeddings from data.** We need to train the vectors, and the training data is actual writing...a lot of actual writing.

How do we train the vectors? We use a large Neural Network, over and over again. This process takes a lot of time and computation. But, once it's done, it's done, and we don't need to revisit it unless we want more training.

The key of the optimization in the NN is the probably that one word will appear near another word in a sentence, given mathematically as:

$$\large P(\vec{v}_{poodle}|\vec{v}_{pug})=\frac{e^{\vec{v}_{poodle}\cdot\vec{v}_{pug}}}{\sum_{word_i} e^{\vec{v}_{poodle}\cdot\vec{v}_{word_i}}}$$

For the training network, the input layer is a word (or, possibly a phrase), which is a vector of length 500. The output layer is 500,000 probabilities, likelihoods of the input word appearing within a few words of each of our 500,000 words in a sentence. 

>[!IMPORTANT]
>Everything described here is an oversimplification. There are all kinds of tricks and techniques (both mathematical and in programming) that are used to speed up the training.

Here's a simple diagram:



 Here are the steps, roughly:

1. Start with random vectors of length 500 for each word.
2. 




- how do we make these vectors?




that problem. But first, let's take a broad look at what happens when we prompt a LLM.

# LLMS

If I enter the prompt "write the first verse of a Bob Dylan song about eigenvectors" into Gemini, I get the following:

Let's look at the flow that led to this amazing result. Here are the steps in order (omitting complicated CS details):

1. The 11 words of my prompt are converted to vectors (more on this to come).
2. The 


