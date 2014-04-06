### Before you start
* Download the [MNIST](http://yann.lecun.com/exdb/mnist/) dataset, keep the gz files and don't decompress it

### Change the [MNIST.conf](https://github.com/antinucleon/cxxnet/blob/master/example/MNIST.conf) file
* Change _**path_image**_ to the path of training image file, change _**path_label**_  to the path of training label file you download just now
```bash
data = train
iter = mnist
    path_img = "../data/mnist/train-images-idx3-ubyte.gz"
    path_label = "../data/mnist/train-labels-idx1-ubyte.gz"
    shuffle = 1
    batch_size = 100
iter = end
```
* Change _**path_image**_ to the path of test image file, change _**path_label**_ to the path of test label file you download just now
```bash
eval = test
iter = mnist
    path_img = "../data/mnist/t10k-images-idx3-ubyte.gz"
    path_label = "../data/mnist/t10k-labels-idx1-ubyte.gz"
    batch_size = 100
iter = end
```
Then just run
```bash
cxxnet_learner ./example/MNIST.conf
```
Then you will get a nearly 98% correct result in just several seconds.
