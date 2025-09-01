# droplet_fall
This repository contain the codes (written in C++) for computation of the free fall of a droplet using the algebraic axi-THINC/WLIC scheme-based CLSVOF method. The flow is considered to be axisymmetric in nature. The governing incompressible Navier-Stokes equation is solved in a mass-momentum consistent framework. Further, the finite volume method is used to discretize the governing equations in a co-located structured mesh. 

The simulation results are qualitatively presented as an animation video:

https://youtu.be/SKjq41zHq3k

This computational technique is published in the journal Computer Physics Communications:

Mookherjee, O., Pramanik, S. and Sharma, A., 2025. A novel THINC scheme-based CLSVOF method for axisymmetric two-phase flows. Computer Physics Communications, p.109673.

# Software requirements
This solver needs:

- gcc

# How to install the required packages (on a Linux system)

To install gcc (compiler for C++ code)

```bash
sudo apt install build-essential
```

# How to compile and run the code

To compile the code

```bash
g++ driver.cpp -o output
```
To run this code

```bash
./output
```
