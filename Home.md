# Approximate Computing of CNN on FPGA

## Introduction

With increasing scale of Deep Neural Networks as seen by the size of state-of-art architectures like VGG16 (533MB), VGG19 (574MB) and ConvNet (682 Million Weights), the computations within these networks are power hungry and memory reliant in nature. Approximate Computing is a domain of computing where selective approximations are performed on the computations with a small compromise in the accuracy of the network. The approximations provide larger power and energy savings and also secondary memory savings. Utilizing Approximate Computing in Neural Networks has been an active research area. FPGA's yield themselves to approximate computing at a hardware level by allowing the exploration of custom kernels for the desired approximation. In this project, we look to study the tradeoff between accuracy and approximations. We implement the approximate models on an FPGA to obtain Pareto frontiers.

## Milestones
The anticipated goals for the project are the following:
1) Software implementation of Neural Network - Done
We have completed the software implementation for
training the network for different precision with control
hooks for the approximation of weights and bias for different
layers in the network.
2) Design hardware kernel on FPGA - Convolution layers
completed
The implementation of the design block for the convolutional
IP has been completed and verified with the
FPGA. We have used fixed-point arithmetic and other
optimizations in the HLS kernel that can be varied based
on the precision. We will be implementing the Max
pooling, Fully connected and Rectified Linear (ReLU)
layers of the network next.
3) Analyze performance of design - Sample end-to-end flow
completed
Port the design onto the FPGA and evaluate the performance
of the kernel in terms of latency and accuracy for
different precisions.
4) Repeat the previous steps for implementing varied precision
for different layers
5) Analyze the results for different precision in the approximation
design space and obtain Pareto frontiers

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

2) Hardware implementation of fully connected layers completed 
