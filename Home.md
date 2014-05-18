This is the documentation for cxxnet, a short and fast implementation for neural network in CPU/GPU

### Getting started
* Read [Tutorial](tutorial) to get started, play cxxnet on MNIST, run a feed forward neural network and convolution neural network in 3 minutes!

=
### Parameter Setting
To understand more about cxxnet setting, this section will introduce all parameters of cxxnet and the effect of parameters. In general, cxxnet configuration file contains 4 kinds of configurations in a single file: 

* [Global Setting](https://github.com/antinucleon/cxxnet/wiki/Global-Setting)
 - Set global parameters for neural network, related to device selection, running control.
* [Data Input Setting](https://github.com/antinucleon/cxxnet/wiki/Data-Input)
  - Set input data configurations.
* [Updater Setting](https://github.com/antinucleon/cxxnet/wiki/Updater)
 -  Set parameters(learning rate, momentum) for learning procedure
* [Layer Setting](https://github.com/antinucleon/cxxnet/wiki/Layers)
  - Configure network, and setup each layers.

=
### Guide to train ImageNet
* Read the [Guide](https://github.com/antinucleon/cxxnet/wiki/ImageNet-Tutorial) to start train your own ImageNet Model. 
* We have released pretrianed model on (ImageNet 2010 Dataset)[https://github.com/antinucleon/cxxnet/wiki/ImageNet-Tutorial#use-pretrained-model]

=
### Code Layout
* [core](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/core): core implementation of layers and updaters of neural net
* [nnet](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/nnet): implementation of network that connects layers and updaters together
* [io](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/io): handles data input and preprecessing
* [utils](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/utils): some utils to help simple tasks
