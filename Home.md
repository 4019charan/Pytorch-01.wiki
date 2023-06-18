Welcome to the Pytorch-01 wiki!
A) In 30 seconds
Batch-Normalization (BN) is an algorithmic method which makes the training of Deep Neural Networks (DNN) faster and more stable.

It consists of normalizing activation vectors from hidden layers using the first and the second statistical moments (mean and variance) of the current batch. This normalization step is applied right before (or right after) the nonlinear function.


Multilayer Perceptron (MLP) without batch normalization (BN) | Credit : author - Design : [Lou HD](https://www.instagram.com/louhacquetdelepine/)

Multilayer Perceptron (MLP) with batch normalization (BN) | Credit : author - Design : [Lou HD](https://www.instagram.com/louhacquetdelepine/)
All the current deep learning frameworks have already implemented methods which apply batch normalization. It is usually used as a module which could be inserted as a standard layer in a DNN.

Remark : For those who prefer read code than text, I wrote a simple implementation of Batch Normalization in [this repo](https://github.com/Johann-Huber/batchnorm_pytorch/blob/main/batch_normalization_in_pytorch.ipynb).