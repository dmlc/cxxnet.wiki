### Global setting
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
* **num_round** is used for number of round to train
* **max_round** is used for maximum number of round to train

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
In default, cxxnet treats the configuration file as a training configuration. To make it save out the eval result, add these fields into the configuration file:
```bash
task = predict
model_in = ./models/0014.model
pred = pred.txt
```
In which the _*mode_in*_ is the path to the model which we need to use for prediction. The _*pred*_ field is the file we will save the result.