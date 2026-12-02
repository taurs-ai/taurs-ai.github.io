---
tags: [optimization]
description: Attention performance
author: Long Fei
---

# Attention - why it's difficult to optimize

In this post, we will explain what attention does in modern LLM inference, and
what makes it difficult to optimize in inference engines. We will explain in a
more intuitive way (and less mathematical) such that you
can get the main idea even if you are not a hardcore inference engineer.

## What does attention do?

We can intuitively think of each layer in the LLM a function
$y_n = F(x_1, x_2, ..., x_n)$, where
$x_n$ is the current output from the previous layer, and $y_n$ is the state
this layer will pass on to the next layer. $x_1, x_2, ... x_{n-1}$ are previous
outputs from the previous layer. Intuitively, attention describes
"how much attention we should pay to each $x_i$ while computing $y_n$ ?" in a
quantative form, which is then used in the function $F$.

## How is attention computed?

Intuitively, we need to pay more "attention" to an $x_i$ if:
* It is more relevant; and
* It can provide more useful information.

And the attention we calculate is a combination of these two factors.

During inference, the trained model provides 3 learned weights: $W_Q, W_K, W_V$,
which allows us to compute 3 projections:
* $q_n = x_n W_Q$;
* $k_n = x_n W_K$;
* $v_n = x_n W_V$.

We can omit the actual 
[attention math](https://en.wikipedia.org/wiki/Attention_(machine_learning))
which is well-documented. Intuitively it
combines $q_n$ with $[k_1, k_2, ..., k_n]$, and feeds through a $softmax()$
function which is effectively a filter that amplifies relevant scores
while suppressing less relevant scores. The output is the `attention score`, which
captures the relevance of each $x_i$.

The final step is to multiple `attention score` with $[v_1, v_2, ..., v_n]$. The
$v_i$ vector captures how much useful information each of the $x_i$ can provide.
The combination now describes how much `attention` we should give to each $x_i$
while computing $y_n$.

## What makes the process difficult to optimize?

Throughout the attention computation, most of the steps are easy to optimize:
* KV-cache allows incremental growth of $[k_1, k_2, ..., k_n]$ and
$[v_1, v_2, ..., v_n]$ without reconstructing the $K$ and $V$ vectors every time.
* Matrix multiplication and addition have been well-studied in earlier HPC and
compiler research; there are a variety of matured techniques to make matrix
operations very efficient.

So it's really the $softmax()$, which evolves exponential functions ($e^s$) of all
unfiltered attention scores. Exponential function presents nice mathematical
properties for filtering signals and easy differentiation which makes training
more effective. It is however a performance bottleneck because:
* It's positioned in the middle of a sequence of matrix operations, which limits
matrix optimizations;
* It creates a join point which makes it difficult to run operations concurrently.

## What does Tau.rs do to optimize attention computation?

We will describe some techniques used in `Tau.rs` to make attention computation
more performant in a separate post.
