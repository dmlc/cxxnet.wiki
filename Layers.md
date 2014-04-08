#### Introduction
All layer configuration comes into 
```bash
netconfig = start
layer[from->to] = layer_type:nick
netconfig = end
```
* **from** is an integer, 0 means input data 
* **to** is an integer, max integer in layer configuration part is the output.
* **layer_type** is described below 
* _nick_ is an optional

Layers contains weight ( _Connection Layers_, _Convolution Layers_ ) require random weight initialization. By default it is using this configuration globally:
```bash
random_type = gaussian
init_sigma = 0.01
```
We extra provide Xavier initialization method, by using the cofiguration
```bash
random_type = xavier
````



Global setting can be override in the layer configuration, eg
```bash
# global setting
random_type = gaussian
netconfig = start
lr:eta = 0.1
layer[0->1] = fullc:fc1
  # local setting start
  nhidden = 50
  random_type = xavier
  # local setting end 
layer[1->2] = relu
layer[2-3] = fullc
  # local setting start
  nhidden = 6
  init_sigma = 0.005
  wmat:lr = 0.2
  # local setting end
netconfig = end
```
By using this configuration, the `fc1` layer will use Xavier method to do initialization, fully connection layer without nick will use Gaussian random number with `mu=0`, `sigma=0.005` to do initialization. Meanwhile fully connection layer without nick will use a learning rate different with global.


Globally the network will use Gaussian method to initialize weight, but in `fc1`, the weight will be initialized by using Xavier method. 


This page will introduce layers supported by cxxnet, including

=
**Connection Layer**
* [Flatten Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#flatten-layer) 
* [Fully Connection Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#fully-connection-layer) 
* [Drop Connection Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#drop-connection-layer)

=
**Activation Layer**
* [Rectified Linear Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#rectified-linear)
* [Tanh Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#tanh)
* [Sigmoid Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#sigmoid)
* [Soft Plus Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#soft-plus)
* [Dropout Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#dropout)
* [Softmax Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#softmax)

=
**Convolution and Pooling Layer**
* [Convolution Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#convolution-layer)
* [Max Pooling Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#max-pooling)
* [Sum Pooling Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#sum-pooling)
* [Average Pooling Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#average-pooling)

=
**Normalization Layer**
* [Local Response Normalization Layer](https://github.com/antinucleon/cxxnet/wiki/Layers#local-response-normalization)


=
#### Connection Layer
Connection Layer is used to connect two nodes. We provide three connection layers; _Flatten Layer_ , _Fully Connection_ and _Drop Connection_ .

###### Flatten Layer
* **Flatten Layer** is used for flatten convolution layer. After flattening, we can use convolution output in the feed forward neural network. Here is an example:
```bash
layer[15->16] = flatten
```

###### Fully Connection Layer
* **Fully Connection Layer** fully connection layer is the basic element in feed forward neural network.
```bash
layer[18->19] = fullc
  nhidden = 1024
```

###### Drop Connection Layer
* **Drop Connection Layer** is still in experiment, It drops connection between two layer
```bash
layer[18->19] = dropconn
  threshold = 0.5
  nhidden = 1024
```
* **threshold** is the threshold to abandon an edge.

#### Activation Layer
We provide common active layers including _Softmax_ , _Rectified Linear_ , _Sigmoid_ , _Tanh_, _Soft Plus_ ,and so on. Here we treat _Dropout_ as a special activation layer. Declare layer should follow the general configuration format
```bash
layer[ from_num -> to_num ] = layer_type:nick
``` 

=
###### Rectified Linear
* **Rectified Linear** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = relu:rl3
```

###### Tanh
* **Tanh** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[2->3] = tanh:th2
```

###### Sigmoid 
* **Sigmoid** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[2->3] = sigmoid:sg2
```

###### Soft Plus
* **Soft Plus** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[2->3] = softplus:sp2
```

###### Dropout
* **Dropout** Layer need to set _to_num_ equal the _from_num_, eg
```bash
layer[3->3] = dropout:dp
  threshold = 0.5
```
* **threshold** is the threshold to abandon an edge.

###### Softmax

* **Softmax** Layer need to set _to_num_ equal the _from_num_, eg
```bash
layer[5->5] = softmax:sm
```

=
#### Convolution Layer
Our convolution implementation is fastest so far. And it is extremely easy to use. The configuration looks like
```bash
layer[0->1] = conv
  kernel_size = 11
  stride = 4
  nchannel = 96
```
* **kernel_size** is the convolution kernel size
* **stride** is stride for convolution operation
* **nchannel** is the output channel
* **temp_col_max** is the maximum size in convolution operation. The default value is 64, means the maximum size of temp_col is 64MB. Adjusting this variable may boost speed in training especially the input size is small in the convolution network.    

#### Pooling Layer
Currectly we provide 3 Pooling methods: _Sum Pooling_ , _Max Pooling_ and _Average Pooling_ .
All pooling layers shared same option kinds _stride_ and _kernel_size_


###### Sum Pooling
* **Sum Pooling** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = sum_pooling
  kernel_size = 3
  stride = 2
```

###### Max Pooling
* **Max Pooling** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = max_pooling
  kernel_size = 3
  stride = 2
```

###### Average Pooling
* **Average Pooling** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = avg_pooling
  kernel_size = 3
  stride = 2
```

#### Normalization Layer
Currently we provide Local Response Normalization for convolution layer. LRN normalize the response of nearby kernels. Details can be found in the Alex's paper.
###### Local Response Normalization
```bash
layer[3->4] = lrn
  local_size = 5
  alpha = 0.001
  beta = 0.75
  knorm = 1
``` 
* **local_size** change the nearby kernel size to be evaluated 
* **alpha, beta and knorm** is normalization param.

