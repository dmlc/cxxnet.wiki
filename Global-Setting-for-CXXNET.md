### General 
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

### Print evaluation information on training data.
* To print training error evaluation, just set this field to 1
```bash
eval_train = 1
```
* in default this field is 0, which means [CXXNET](https://github.com/antinucleon/cxxnet) won't print anything about training error.

### 