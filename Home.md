# Welcome to the ICP14
## Building Autoencoders in Keras


"Autoencoding" is a data compression algorithm where the compression and decompression functions are 1) data-specific, 2) lossy, and 3) learned automatically from examples rather than engineered by a human. Additionally, in almost all contexts where the term "autoencoder" is used, the compression and decompression functions are implemented with neural networks.

We'll started simply, with a single fully-connected neural layer as encoder and as decoder.

Trained our autoencoder to reconstruct MNIST digits.

we configured our model to use a per-pixel binary crossentropy loss, and the Adadelta optimizer

We done normalization on all values between 0 and 1 and we will flattend the 28x28 images into vectors of size 784.

we set epochs as  50 , the autoencoder seems to reach a stable train/test loss value of about 0.11. We can try to visualize the reconstructed inputs and the encoded representations. We will used Matplotlib library for visualization.

![fig3](https://github.com/Dileep1111/PythonDeepICP14/blob/master/Source/ScreenShots/4icp11.png?raw=true)

Added a sparsity contraint on the activity of the hidden representations, so fewer units would "fire" at a given time. In Keras, this can be done by adding an activity_regularizer to our Dense layer:

![fig2](https://github.com/Dileep1111/PythonDeepICP14/blob/master/Source/ScreenShots/2icp11.png?raw=true)

Visualized data in TensorBoard.
![fig1](https://github.com/Dileep1111/PythonDeepICP14/blob/master/Source/ScreenShots/1icp11.png?raw=true)