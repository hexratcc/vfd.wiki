# VFD
VFD (**V**iscous **F**luid **D**ynamics) is a simple, real-time fluid simulation tool for computer graphics and simulation enthusiasts with special focus on highly-viscous simulations. The current focus is to get the basic structure of the engine to a working state. The engine is currently in development and is not yet ready for use. 

<!-- <img src="https://github.com/Goubermouche/VFD/blob/master/Images/1.png" alt="Image" width="50%"></img><img src="https://github.com/Goubermouche/VFD/blob/master/Images/2.png" alt="Image" width="50%"></img>
<img src="https://github.com/Goubermouche/VFD/blob/master/Images/3.png" alt="Image" width="50%"></img><img src="https://github.com/Goubermouche/VFD/blob/master/Images/4.png" alt="Image" width="50%"></img> -->

<a href="https://github.com/Goubermouche/VFD/blob/52535c243e1d6b4a52dbbd385d0c8c1011b6d6e0/Media/Images/Viscosity1.gif"><img src="https://github.com/Goubermouche/VFD/blob/52535c243e1d6b4a52dbbd385d0c8c1011b6d6e0/Media/Images/Viscosity1.gif" alt="Viscous fluid simulation" width="50%"></img></a><a href="https://github.com/Goubermouche/VFD/blob/188f161ccc3a53a5cda57489aec61b618904425a/Media/Images/Viscosity2.gif"><img src="https://github.com/Goubermouche/VFD/blob/188f161ccc3a53a5cda57489aec61b618904425a/Media/Images/Viscosity2.gif" alt="Viscous fluid simulation" width="50%"></img></a>

## Getting up and running
Visual Studio 2022 is recommended, but older versions should work after a few updates to the [Setup.bat](https://github.com/Goubermouche/VFD/blob/master/Setup.bat) and [premake5.lua](https://github.com/Goubermouche/VFD/blob/master/premake5.lua) files. Additionally, an **Nvidia GPU** is required for running the CUDA code.

<ins>**1. Downloading CUDA**</ins>   
Download the [CUDA toolkit](https://developer.nvidia.com/cuda-toolkit) and follow the setup instructions for your system. The project runs on CUDA toolkit version 11.7, however, older or newer versions will probably work aswell. Older versions of the toolkit can be found [here](https://developer.nvidia.com/cuda-toolkit-archive). Note that if you're using a different version of CUDA you will have to update the [premake5.lua](https://github.com/Goubermouche/VFD/blob/master/premake5.lua) file.

<ins>**2. Downloading Vulkan**</ins>   
Download the [Vulkan SDK](https://vulkan.lunarg.com/) and follow the setup instructions for your system. 

<ins>**3. Downloading the repository:**</ins>   
Clone the repository with `git clone --recursive https://github.com/Goubermouche/VFD.git`.
If the repository was cloned non-recursively previously, use `git submodule update --init` to clone the necessary submodules.

<ins>**4. Configuring the dependencies:**</ins>   
Run the [Setup.bat](https://github.com/Goubermouche/VFD/blob/master/Setup.bat) file found in the root directory. This will create project files for VS2022.

## Acknowledgements
- Implementation of the DFSPH simulator is largely based off of [SPlisHSPlasH](https://github.com/InteractiveComputerGraphics/SPlisHSPlasH).   

The project currently implements techniques from the following publications: 
- Jan Bender, Tassilo Kugelstadt, Marcel Weiler, Dan Koschier. *Volume Maps: An Implicit Boundary Representation for SPH*. ACM SIGGRAPH Conference on Motion. Interaction and Games, 2019
- Marcel Weiler, Dan Koschier, Magnus Brand, Jan Bender. *A Physically Consistent Implicit Viscosity Solver for SPH Fluids*. Computer Graphics Forum (Eurographics). 37(2). 2018
- F. Zorilla, M. Ritter, J. Sappl, W. Rauch, M. Harders. *Accelerating Surface Tension Calculation in SPH via Particle Classification and Monte Carlo Integration*. Computers 9, 23, 2020.