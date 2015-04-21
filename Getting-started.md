
# 2. Getting Started

##  2.1 BUBBLES source code contents

For the moment, all the source code of the project is written mainly in 
a single file named mdgpu_np.cu with its corresponding header file named 
mdgpu_np.cuh located in the src directory. This decision was taken for the 
sake of simplicity given that the whole project size is relatively small. 
In the future, this approach could be improved with a much more elegant 
solution, by separating the main source code into smaller modules.


##  2.2 Building BUBBLES

First check that the system is running a CUDA-enabled device: 
https://developer.nvidia.com/cuda-gpus. 
Next, install the nVidia propietary drivers and the CUDA toolkit: 
http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/

Download the project package and uncompress it. Inside the project main 
directory, run the following in a terminal:   
`  $ cd src/`   
  `$ sh compile.sh`   
  `$ cd .. `

In case that the compilation ends succesfully, a binary with the name 
mdgpu_np should have been created.


##  2.3 Running BUBBLES

Edit the simulation box script generator genConfig.py and run it:   
`  $ ./genConfig.py`   
or alternatively:   
`  $ python genConfig.py`

This will create a file called init.dat inside the directory config 
which is an input of the simulation.

Edit the simulation setup file called setup.dat.
Run the executable followed by the configuration data file:   
`  $ ./mdgpu_np setup.dat`

Alternatively, run the simulation in background, unattached from the user:   
`  $ nohup ./mdgpu_np setup.dat &`


##  2.4 Command-line options

There is a single command-line option for mdgpu_np, which is the name 
of the specified file of simulation parameters. If unspecified, the default 
filename is setup.dat. 


##  2.5 Screen output

At runtime, the simulation prints out some information at each stage 
of the execution in case that the verbose flag was selected in setup.dat. 

During initialization, it prints out some information about the simulation 
parameters and the geometry of the simulation box.

Inside the main loop, it prints out periodic information about the current 
simulation step, temperature and number of adsorbed proteins. Each time 
the concentration of the simulation box is set up using the external buffer, 
the concentration of proteins in each zone is also informed.

