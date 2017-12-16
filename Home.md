# Approximate Computing of CNN on FPGA

## Introduction

With increasing scale of Deep Neural Networks as seen by the size of state-of-art architectures like VGG16 (533MB), VGG19 (574MB) and ConvNet (682 Million Weights), the computations within these networks are power hungry and memory reliant in nature. Approximate Computing is a domain of computing where selective approximations are performed on the computations with a small compromise in the accuracy of the network. The approximations provide larger power and energy savings and also secondary memory savings. Utilizing Approximate Computing in Neural Networks has been an active research area. FPGA's yield themselves to approximate computing at a hardware level by allowing the exploration of custom kernels for the desired approximation. In this project, we look to study the tradeoff between accuracy and approximations. We implement the approximate models on an FPGA to obtain Pareto frontiers.

## Milestones
The key milestones for the project which were anticipated and achieved are the following:

1) Software implementation of Neural Network
Design the software implementation for training the
network for different precision with control hooks for
approximation of weights and bias for different layers
in the network.
2) Design hardware kernel on FPGA
Implement all the layers of the network (convolution,
maxpooling, fully connected, ReLU and softmax) and
intgrate into Vivado to realise the accelerator. Develop
parametric design to allow for customizing the sizes of
all layers. Use fixed precision data types for HLS kernel.
3) Analyze power and performance of accelerator
Port the design onto the FPGA and evaluate the performance
of the kernel in terms of latency and power
consumption for different precisions.
4) Explore design space dimensions
Vary the bit precision of weights for individual layers and
also for the full network to analyze the impact of network
accuracy.
5) Explore hybrid configurations for network precision
Based on the impact of approximation for each layer
obtained from the previous step, evaluate the overall accuracy
for having different precision for different layers.
6) Analyze the results for different precision in the approximation
design space

## Progress Updates

1) Results obtained for reducing the precision of bits of Fully Connected and Convolutional layers. 

Baseline 32 bits - 98.34%

10 bits - 98.29%

8 bits - 98.15%

6 bits - 96.44%

Hybrid Combinations:
L1 (5 bits) and other layers at 6 bits - 95.4%

L1 (4 bits) and other layers at 6 bits - 11.35%


L5 (4 bits) and other layers at 6 bits - 95.91%

L5 (3 bits) and other layers at 6 bits - 94.95%

L5 (2 bits) and other layers at 6 bits - 94.65%

2) Hardware implementation of all layers done 

3) Initial HLS kernel latency numbers

32 bit - 24510154 cycles (10ns clk)

6 bit - 6849860 cycles 

-> 3.57x improvement in performance wrt baseline

4) Power Reports from Vivado
 
**Power Consumption of FPGA (W)**

32 bit - 0.507

16 bit - 0.367

8 bit   - 0.29

6 bit   - 0.268

##Final Results

6 bits - 96.44%

52% power reduction

3.57x latency improvement

85% energy reduction

