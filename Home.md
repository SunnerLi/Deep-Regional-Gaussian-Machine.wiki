Deep Regional Gaussian Machine
---

Abstraction
---
In the structure of deep neural network, the computation of feature transformation can be learned by the training process. Conversely, combining the traditional kernel method into deep learning framework can also obtain the benefit. In this report, we demonstrate another idea which called deep regional gaussian machine. The whole network is composed by the regional gaussian module and the neural network module. In region gaussian module, the numerous but simple kernel machines will compute the similarity map cooperatively. Through the training process, the whole network can learn how to become the combination toward these machines. Additionally, the regional gaussian module can be deployed 1 to any common deep learning model. The deep regional gaussian machine is also tested toward MNIST and CIFAR10 dataset. The results show that the faster convergence phenomenon can be obtained.
