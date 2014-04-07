### Global setting
Global setting is to set parameters which is used globally. Global setting parameters are in any sectiions outside netconfig and iter. To understand better, you may find compare to the [MNIST.conf](https://github.com/antinucleon/cxxnet/blob/master/example/MNIST.conf) can be helpful
### Set working hardware
* To use CPU, set the field
```bash
dev = cpu
```
* To use GPU, set the field
```bash
dev = gpu
```
- If complied with [NVML](https://developer.nvidia.com/nvidia-management-library-nvml), [CXXNET](https://github.com/antinucleon/cxxnet) will automatically choose the GPU device with largest free memory as the computing device; Or it will choose device 0. 

### Print information
* To print training error evaluation, just set this field to 1
```bash
eval_train = 1
```
* in default this field is 0, which means [CXXNET](https://github.com/antinucleon/cxxnet) won't print anything about training error.
* To turn off all information while training, set this field to 1
```bash
silent = 1
```
* In default this field is 0

### Set round of training
There are two field handle training round together: _**num_round**_ and _**max_round**_
* **num_round** is used for
* **max_round** is used for

### Saving model and continue training
* To save model while training round, set this field to saving frequent(a number)
```bash
save_model = 2
```
* In default, this field is 0, means [CXXNET](https://github.com/antinucleon/cxxnet) won't save any model file
* To continue a training process, you need to set these field correctly
```bash

```