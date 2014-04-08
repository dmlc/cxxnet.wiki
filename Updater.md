#### Introduction 
this page introduce updater setting for cxxnet

* [General SGD Updater]()
* [Constant Learning Rate Scheduling]()
* [Exp Decay Learning Rate Scheduling]()

=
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

=
#### Learning Rate Scheduling
There are some advanced feature for SGDUpdater, like learning rate scheduling. We provides 3 learning rate scheduling method: _constant_ , _expdecay_ and _polydecay_ .

#### Constant Scheduling
* Example of **constant** scheduling : In this way the learning rate keep same
```bash
updater = sgd
eta = 0.01
momentum = 0.9
wd = 0.0005
schedule = constant
```

#### Exp Decay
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


#### Poly Decay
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

