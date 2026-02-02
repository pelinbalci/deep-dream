# deep-dream

DeepDream is a computer vision program created by Google engineer Alexander Mordvintsev that uses a convolutional neural network to find and enhance patterns in images via algorithmic pareidolia, thus creating a dream-like appearance reminiscent of a psychedelic experience in the deliberately overprocessed images. [https://en.wikipedia.org/wiki/DeepDream]

Deep Dream was introduced in 2015 and quickly became famous for its surreal, psychedelic images filled with swirling patterns, eyes, and dog faces. But beyond the trippy visuals, Deep Dream teaches us something fundamental: how neural networks perceive and represent visual information.

In this tutorial, we'll build Deep Dream from scratch using PyTorch. By the end, you'll understand:

How convolutional neural networks detect features at different layers
How to use gradients to modify an image (instead of modifying model weights)
Why Deep Dream images look the way they do
How this connects to modern AI interpretability research
