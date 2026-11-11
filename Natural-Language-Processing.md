We've recently seen two things: (1) We can turn images into vectors and (2) Neural networks can find the hidden patterns in large piles of data. Today, we will take these ideas and adapt them to *Natural Language Processing* (NLP). We will see a very abbreviated introduction to Large Language Models (LLMS). In particular, we will see how ideas from linear algebra are inside the Artificial Intelligence (AI) that we now see all around us. 

There are various possible goals in NLP. In order from easiest to hardest:

* Sentiment Classification. *Is the following review negative or positive? If you like overpriced hamburgers, go here.*
* Translation. *Translate this review into Spanish.*
* Text generation. *Write a review.*

Each of the processes above involve converting words to vectors. This is a nontrivial problem, and we will spend most of our time in this lesson on it.

# Words to Vectors

## Vocabulary

The first thing we need is a list of words, a vocabulary. There are 600,000 words in the Oxford English Dictionary, the average English speaker knows 20,000-30,000 words, and the 3,000 words is sufficient for 85% of everyday conversations. Modern LLMs use basically all of the words, but they break them down in clever ways (like including -ing, re-, anti-, -s, etc. in the vocabularly list with root words) to reduce the total number of words required.

Suppose we wanted to do some form of NLP using the following vocabulary of 10 words:

$$\large \text{Vocabulary }=\lbrace{dog, poodle, pug, apple, banana, horse, book, play, or, the\rbrace}$$ 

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
2. Every word is orthogonal and equidistant to every other word, which makes it impossible to compare words. We probably want $\large \vec{v}_{poodle}$ to be closer in some sense to $\large \vec{v}_{pug}$ than to $\large \vec{v}_{banana}$.

So we won't be assigning our words to be the standard unit basis vectors. 

- how to measure closeness?

- what size we aiming at?

- we won't assign them at all...

- how do we make these vectors?




that problem. But first, let's take a broad look at what happens when we prompt a LLM.

# LLMS

If I enter the prompt "write the first verse of a Bob Dylan song about eigenvectors" into Gemini, I get the following:

Let's look at the flow that led to this amazing result. Here are the steps in order (omitting complicated CS details):

1. The 11 words of my prompt are converted to vectors (more on this to come).
2. The 


