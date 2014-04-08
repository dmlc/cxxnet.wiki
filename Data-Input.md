#### Introduction
This page will introduce data input method in cxxnet

=

**General Data Iterator Setting**
* [General](https://github.com/antinucleon/cxxnet/wiki/Data-Input#data-iterator)

**Preprocessing options**
* [Preprocessing](https://github.com/antinucleon/cxxnet/wiki/Data-Input#preprocessing-options)

**Iterations**
* [MNSIT](https://github.com/antinucleon/cxxnet/wiki/Data-Input#mnist-iterator)
* [CIFAR](https://github.com/antinucleon/cxxnet/wiki/Data-Input#cifar-iterator)
* [Image](https://github.com/antinucleon/cxxnet/wiki/Data-Input#image-iterator)
* [Image Binary](https://github.com/antinucleon/cxxnet/wiki/Data-Input#image-binary-iterator)

=
##### Data Iterator
* We provide basic iterators for MNIST, CIFAR-10, Image, Binary Image. To boost performance, we provide thread buffer for loading. 
Declarer the iterator in the form
```bash
iter = iterator_type
options 1 = 
options 2 = 
...
iter = end
``` 
* The basic iterator type is **mnist** , **cifar** , **image** , **imgbin**
* To use thread buffer, declare in this form
```bash
iter = iterator_type
options 1 = 
options 2 = 
...
iter = threadbuffer
iter = end
``` 

=
##### General Preprocessing Options 
```bash
divideby = 256
image_mean = "img_mean.bin"
```
* **divideby** normalize the data by dividing a value
* **image_mean** normalize the data by minus the mean of all image. The value is the path of the mean image file. If the file doesn't exist, cxxnet will generate one. 

##### MNIST/CIFAR Preprocessing Options
```bash
shuffle = 1
```
* **shuffle** set 1 to shuffle the **training data**. **shuffle only works on 


##### Image/Image Binary Preprocessing Option
```bash
rand_crop = 1
rand_mirror = 1
```
* **rand_crop** set 1 for cropping image to a larger space
* **rand_mirror** set 1 for random mirroring the **training data**


=
##### MNIST Iterator
* Required fields
```bash
path_img = path to gz file of image
path_label = path to gz file of label
input_flat = 1
```
* **input_flat** means loading the data in shape 1,1,784 or 1,28,28 

=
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

=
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

=
##### Image binary iterator
Image binary iterator aims to reduce to IO cost in random seek. It is especially useful when deal with large amount for data like in ImageNet.
* Required field
```bash
image_list = path to the image list file
image_bin = path to the image binary file
```
* The **image_list** file is described [above](https://github.com/antinucleon/cxxnet/wiki/_preview#image-list-file)
* To generate **image_bin** file, you need to use the tool [im2bin](https://github.com/antinucleon/cxxnet/blob/master/tools/im2bin.cpp) in the tools folder.