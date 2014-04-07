#### Global setting
Global setting is to set parameters which is used globally. Global setting parameters are in any sectiions outside netconfig and iter. To understand better, you may find compare to the [MNIST.conf](https://github.com/antinucleon/cxxnet/blob/master/example/MNIST.conf) can be helpful
#### Set working hardware
* To use CPU, set the field
```bash
dev = cpu
```
* To use GPU, set the field
```bash
dev = gpu
```
We can also set specific device(say device 1) by using
```bash
dev = gpu:1
```

#### Print information
* To print training error evaluation, just set this field to 1
```bash
eval_train = 1
```
* in default this field is 0, which means cxxnet won't print anything about training error.
* To turn off all information while training, set this field to 1
```bash
silent = 1
```
* In default this field is 0
* To control print frequent, change this field
```bash
print_step = 100
``` 
* In default it will print every 100 batch 

#### Set round of training
There are two field handle training round together: _**num_round**_ and _**max_round**_
* _**num_round**_ is used for number of round to train
* _**max_round**_ is used for maximum number of round to train
```bash
num_round = 15
max_round = 15
```
This configuration will  make cxxnet train for 15 round on the training data.

#### Saving model and continue training
* To save model while training round, set this field to saving frequent(a number)
```bash
save_model = 2
name_model_dir = path_of_dir_to_save_model
```
* In default, this field is 1, means cxxnet will save a model in every round
* To continue a training process, you need to set these field correctly
```bash
continue_training = 1
name_model_in = path of model file
```
#### Prediction
* In default, cxxnet treats the configuration file as a training configuration. To make it save out the eval result, add these fields into the configuration file:
```bash
task = predict
model_in = ./models/0014.model
pred = pred.txt
```
* In which the _*mode_in*_ is the path to the model which we need to use for prediction. The _*pred*_ field is the file we will save the result.

#### Data Iterator
* We provide basic iterators for MNIST, CIFAR-10, Image, Binary Image. To boost performance, we provide thread buffer for loading. 
Declarer the iterator in the form
```bash
iter = iterator_type
options 1 = 
options 2 = 
...
iter = end
``` 
* The basic iterator type is **mnist** , **spfeat** , **cifar** , **image** , **imgbin**
* To use thread buffer, declare in this form
```bash
iter = iterator_type
options 1 = 
options 2 = 
...
iter = threadbuffer
iter = end
``` 
##### Preprocessing options
```bash
rand_crop = 1
rand_mirror = 1
divideby = 256
shuffle = 1
image_mean = "img_mean.bin"
```
* **rand_crop** set 1 for cropping image to a larger space
* **rand_mirror** set 1 for random mirroring the **training data**
* **divideby** normalize the data by dividing a value
* **image_mean** normalize the data by minus the mean of all image. The value is the path of the mean image file. If the file doesn't exist, cxxnet will generate one. 
* **shuffle** set 1 to shuffle the **training data**

##### MNIST Iterator
* Required fields
```bash
path_img = path to sz file of image
path_label = path to gz file of label
input_flat = 1
```
* **input_flat** means loading the data in shape 1,1,784 or 1,28,28 

##### CIFAR Iterator
* Required fields
```bash
path = path to CIFAR file folder
input_flat = 0
test = 1
batch1 = 1
batch2 = 0
batch3 = 1
batch4 = 0
batch5 = 0
```
* **test** , **batch1** , **batch2** , **batch3** , **batch4** , **batch5** , is binary variable to choose which batch file to be used.

##### Image Iterator
* Required fields
```bash
image_list = path to the image list file
image_root = path to the image folder
```
###### Image list file
The **image_list** is a formatted file. The format is 
```c++
image_index\tlabel\tfile_name
```
A valid image list file is like:
```bash
1       0       cat.5396.jpg
2       0       cat.11780.jpg
3       1       dog.11254.jpg
4       0       cat.6791.jpg
5       0       cat.7937.jpg
6       1       dog.9329.jpg
```
A sample script is provided to generate image list file for [cat & dog competition in kaggle] (https://www.kaggle.com/c/dogs-vs-cats) is provided to be an [example](https://github.com/antinucleon/cxxnet/blob/master/example/cat_dog/mklst.py).
 
* **image_root** is the path to the folder contains files in the image list file.

##### Image binary iterator
Image binary iterator aims to reduce to IO cost in random seek. It is especially useful when deal with large amount for data like in ImageNet.
* Required field
```bash
image_list = path to the image list file
image_bin = path to the image binary file
```
* The **image_list** file is described [above](https://github.com/antinucleon/cxxnet/wiki/_preview#image-list-file)
* To generate **image_bin** file, you need to use the tool [im2bin](https://github.com/antinucleon/cxxnet/blob/master/tools/im2bin.cpp) in the tools folder.

#### Updater
In default, the cxxnet will use the SGDUpdater. 
* Basic configuration:
```bash
updater = sgd
eta = 0.01
momentum = 0.9
wd = 0.0005
```
* **eta** is known as learning rate
* **momentum** is momentum
* **wd** is known as weight decay
There are some advanced feature for SGDUpdater, like learning rate scheduling. We provides 3 learning rate scheduling method: _constant_ , _expdecay_ and _polydecay_ .
* Example of **constant** scheduling : In this way the learning rate keep same
```bash
updater = sgd
eta = 0.01
momentum = 0.9
wd = 0.0005
schedule = constant
```
* Example of **expdecay** scheduling: In this way the learning rate drop in exponential way
```bash
updater = sgd
eta = 0.01
momentum = 0.9
wd = 0.0005
schedule = expdecay
start_epoch = 15
minimum_lr = 0.001
gamma = 0.1
```
* **start_epoch** start learning rate scheduling after epoch
* **minimum_lr** minimum of learning rate
* **gamma** learning decay param, detail is [here]()

* Example of **polydecay**  scheduling: In this way the learning rate drop in polynomial way
```bash
updater = sgd
eta = 0.01
momentum = 0.9
wd = 0.0005
schedule = polydecay
start_epoch = 15
minimum_lr = 0.001
alpha = 0.001
gamma = 0.1
```
* **start_epoch** start learning rate scheduling after epoch
* **minimum_lr** minimum of learning rate
* **gamma** learning decay param, detail is [here]()
* **alpha** learning decay param, detail is [here]()

#### Connection Layer
Connection Layer is used to connect two nodes. We provide three connection layers; _Flatten Layer_ , _Fully Connection_ and _Drop Connection_ .
* **Flatten Layer** is used for flatten convolution layer. After flattening, we can use convolution output in the feed forward neural network. Here is an example:
```bash
layer[15->16] = flatten
```
* **Fully Connection Layer** fully connection layer is the basic element in feed forward neural network.
```bash
layer[18->19] = fullc
  nhidden = 1024
```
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

* **Rectified Linear** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = relu:rl3
```
* **Tanh** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[2->3] = tanh:th2
```
* **Soft Plus** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[2->3] = softplus:sp2
```
* **Dropout** Layer need to set _to_num_ equal the _from_num_, eg
```bash
layer[3->3] = dropout:dp
  threshold = 0.5
```
* **threshold** is the threshold to abandon an edge.
* **Softmax** Layer need to set _to_num_ equal the _from_num_, eg
```bash
layer[5->5] = softmax:sm
```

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
* **Sum Pooling** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = sum_pooling
  kernel_size = 3
  stride = 2
```
* **Max Pooling** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = max_pooling
  kernel_size = 3
  stride = 2
```
* **Average Pooling** need to set _to_num_ different to the _from_num_ , eg
```bash
layer[4->5] = avg_pooling
  kernel_size = 3
  stride = 2
```

#### Normalization Layer
Currently we provide Local Response Normalization for convolution layer. LRN normalize the response of nearby kernels. Details can be found in the Alex's paper.
```bash
layer[3->4] = lrn
  local_size = 5
  alpha = 0.001
  beta = 0.75
  knorm = 1
``` 
* **local_size** change the nearby kernel size to be evaluated 
* **alpha, beta and knorm** is normalization param.