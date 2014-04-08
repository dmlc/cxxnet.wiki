This is the documentation for cxxnet, a fast and short implementation for neural network in CPU/GPU

### Getting started
* Read [Tutorial](tutorial) to get started, play cxxnet on MNIST, run a feed forward neural network and convolution neural network in 3 minutes!

=
### Parameter Setting
To understand more about cxxnet setting, this section will introduce all parameters of cxxnet and the effect of parameters. In general, cxxnet configuration file contains 4 parts: global setting for general running setting, data iterator for IO setting, updater for learning setting and layers setting for network configuration setting.

#### [Global Setting](https://github.com/antinucleon/cxxnet/wiki/Global-Setting)
* [Global Setting](https://github.com/antinucleon/cxxnet/wiki/Global-Setting)
 How to set global parameters for neural network

#### [Data Input Setting](https://github.com/antinucleon/cxxnet/wiki/Data-Input)
* [Data Iterator](https://github.com/antinucleon/cxxnet/wiki/Data-Input)
 How to set data iterator for your own experiment on [MNIST](https://github.com/antinucleon/cxxnet/wiki/Data-Input#mnist-iterator), [CIFAR](https://github.com/antinucleon/cxxnet/wiki/Data-Input#cifar-iterator), [images](https://github.com/antinucleon/cxxnet/wiki/Data-Input#image-iterator) and [image binary](https://github.com/antinucleon/cxxnet/wiki/Data-Input#image-binary-iterator).

#### [Updater Setting](https://github.com/antinucleon/cxxnet/wiki/Updater)
* [Updater](https://github.com/antinucleon/cxxnet/wiki/Updater)
 How to set hyper-parameters for learning procedure

#### [Layer Setting](https://github.com/antinucleon/cxxnet/wiki/Layers)
* [Connection Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#connection-layer)
 How to set parameters for layer connect the neural network
* [Activation Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#activation-layer)
 How to set activation layer in the neural network
* [Convolution Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#convolution-layer)
 How to set parameters for conv layer in the neural network
* [Pooling Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#pooling-layer)
 How to set parameters for pooling layer in the neural network
* [Normalization Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#normalization-layer)
 How to set parameters for normalization layer in the neural network


=
### Code Layout
* [core](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/core): core implementation of layers and updaters of neural net
* [nnet](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/nnet): implementation of network that connects layers and updaters together
* [io](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/io): handles data input and preprecessing
* [utils](https://github.com/antinucleon/cxxnet/tree/master/cxxnet/utils): some utils to help simple tasks
