
# 2. Getting Started

##  2.1. BUBBLES source code contents

The major part of the source code of this project is written in the [CUDA-C](http://docs.nvidia.com/cuda/cuda-c-programming-guide/) language, with some scripts written in shell and python. Some utility scripts for plotting (gnuplot) and visualization (VMD) are also provided. The whole project size is relatively small and its file-structure is represented in ++++++(fig)+++++++



++++++++++++++++++++++++++++++++
LINK TO DEVELOPER SECTION
For the moment, all the source code of the project is written mainly in 
a single file named **mdgpu_np.cu** with its corresponding header file named 
**mdgpu_np.cuh** located in the **src** directory. This decision was taken for the 
sake of simplicity given that the whole project size is relatively small. 
In the future, this approach could be improved with a much more elegant 
solution, by separating the main source code into smaller modules.
++++++++++++++++++++++++++++++++


##  2.2. Installign CUDA

First check that the system is running a CUDA-enabled device: 
https://developer.nvidia.com/cuda-gpus. In UNIX-like environments 
the easiest way is using the following command:   
`$ lspci | grep VGA`   

 For example:   
`$ lspci | grep VGA`   
`01:00.0 VGA compatible controller: NVIDIA Corporation GK106 [GeForce GTX 660] (rev a1)`   
this system is running a GeForce GTX 660 graphics card.

Next, install the nVidia propietary drivers and the CUDA toolkit: 
http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/   
In order to check that the toolkit is succesfully installed, 
the command `nvcc --version` should inform the current CUDA toolkit installation version.
The version of the current nvidia driver can be checked with the 
command:   
`$ cat /proc/driver/nvidia/version`.

##  2.3. Building BUBBLES

[Download](https://github.com/bubbles-suite/BUBBLES/archive/master.zip) the current version 
of the project and uncompress it. Inside a terminal enter:   
`$ wget https://github.com/bubbles-suite/BUBBLES/archive/master.zip`   
`$ unzip master.zip`

Inside the project main directory, run the following commands in order to build the executable:   
`  $ cd src/`   
  `$ sh compile.sh`   
  `$ cd .. `

In case that the compilation ends succesfully, a binary with the name 
**mdgpu_np** should have been created.


## 2.4. Creating the initial configuration of a simulation

[Edit](https://github.com/bubbles-suite/BUBBLES-test/wiki/How-to%27s#41-configuring-the-simulation-box) the simulation box script generator **genConfig.py** and run it:   
`  $ ./genConfig.py`   
or alternatively:   
`  $ python genConfig.py`

This creates the file **config/init.dat** which is an input of the simulation.

## 2.5. Running BUBBLES

[Edit](https://github.com/bubbles-suite/BUBBLES-test/wiki/How-to%27s#42-setting-the-parameters-of-a-simulation) the simulation setup file **setup.dat**.
Run the executable followed by the configuration data file:   
`  $ ./mdgpu_np setup.dat`

Alternatively, in order to run a simulation in background, unattached from the user, enter:   
`  $ nohup ./mdgpu_np setup.dat &`   
This can be useful for running long simulations on a remote server.

##  2.6. Command-line options

There is a single command-line option for **mdgpu_np**, which is the name 
of the specified file of simulation parameters. If unspecified, the default 
setup filename is **setup.dat**. 


##  2.7. Screen output

At runtime, the simulation prints out some information at each stage 
of the execution in case that the `verbose` flag was selected in **setup.dat**. 

During initialization, it prints out some information about the simulation 
parameters and the geometry of the simulation box.

Inside the main loop, it prints out periodic information about the current 
simulation step, temperature and number of adsorbed proteins. Each time 
the concentration of the simulation box is set up using the external buffer, 
the concentration of proteins in each zone is also informed.

