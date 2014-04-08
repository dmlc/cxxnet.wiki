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

