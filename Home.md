**WIKI IS STILL UNDER CONSTRUCTION**
# Table of Contents
1. [Introduction](#introduction)
2. [Walkthrough](#walkthrough)
3. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
4. [Code and Programs for Related Publications](#code-and-programs-for-related-publications)

# Introduction
TODO

# Walkthrough
This section outlines a walkthrough, or tutorial, of the basic functionality of the JHMR software and how it may be applied to solve common  computer assisted surgery workflow tasks, ranging from preoperative planning to intraoperative navigation.
All data used in the workflow is either obtained from freely available online sources, such as [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net), data derived by processing the data available online, simulating new data, or some combination therein.
Links to all of the derived and simulated data files are provided [[here|Walkthrough:-Data]].

Walkthrough Outline:
  1. [[Obtaining the tools|Walkthrough:-Obtaining-the-Tools]]
  2. Preoperative planning
      1. [[DICOM conversion and resampling|Walkthrough:-DICOM-Conversion]]
      2. [[Volume cropping|Walkthrough:-Volume-Cropping]]
      3. [[Bone segmentation|Walkthrough:-Bone-Segmentation]]
      4. [[Mesh creation|Walkthrough:-Mesh-Creation]]
      5. [[PAO planning and fragment creation|Walkthrough:-PAO-Planning]]
  3. Simulated data
      1. [[Random PAO fragment and femur movements|Walkthrough:-Simulated-PAO-Adjustments]]
      2. [[Volumetric modeling of PAO fragment and femur poses|Walkthrough:-Volumetric-Modeling-of-PAO-Adjustments]]
      3. [[Insertion of screws and K-wires and volumetric modeling|Walkthrough:-Volumetric-Modeling-of-Screws-and-Wires-for-PAO]]
      4. [[Fluoroscopy|Walkthrough:-Simulated-Fluoroscopy]]
  4. Intraoperative 3D/3D registration
      1. [[Point cloud to surface registration|Walkthrough:-Point-Cloud-to-Surface-Registration]]
  5. Intraoperative 2D/3D (fluoroscopy/CT) registration
      1. [[Single-view pelvis registration|Walkthrough:-Single-View-Pelvis-Registration]]
      2. [[Multiple-view pelvis/femur/PAO fragment registration|Walkthrough:-Multiple-View-PAO-Fragment-Registration]]

# Frequently Asked Questions (FAQ)
Help generate this section by asking some questions via the repository [issues page](../issues), [email](mailto:grupp@jhu.edu), or [twitter](https://twitter.com/robgrupp)!

1. Are there pre-compiled binaries for Windows/Mac/Linux?
    - Not yet! Once these are available they will be posted on the repository page under [releases](../releases). Stay tuned.
2. How do I select a specific GPU (or OpenCL device) to use on a system with several GPUs (OpenCL devices) available?
    - This may be accomplished by setting the desired device ID with the `--ocl-id` flag or through the use of environment variables (e.g. `CUDA_VISIBLE_DEVICES`). See [[this page|Processing-Backends]] for further information.
3. Is it possible to run on a system that does not have a GPU or a less-capable GPU (e.g. a server)?
    - Yes! Select the CPU backend by passing `--backend cpu` or use the OpenCL backend with a compatible CPU device (e.g. something like `--backend ocl --ocl-id "Intel(R)Core(TM)i7-4850HQCPU@2.30GHz"`. Tools that do not provide a backend flag only perform CPU processing. See [[this page|Processing-Backends]] for further information.
4. My program crashed with some strange OpenCL error message - what happened?
    - This usually occurs when there are insufficient resources, such as memory, on the OpenCL device. The exact reason depends on the processing involved, but typically adjusting the parameters that effect the amount of memory required may resolve the issue. For example, lowering the population sizes for the CMA-ES or Differential Evolution registration strategies will reduce the number of DRRs created during each optimization iteration, and therefore reduce the memory footprint. This may also occur if your code chains together OpenCL ray casters and similarity metrics, but different contexts or command queues are used for each object.
5. Why did you choose OpenCL for GPU computations instead of CUDA?
    - Although CUDA kernels are generally more computationally efficient than their OpenCL counterparts, using OpenCL avoids a lock-in to NVIDIA GPUs. Since most NVIDIA, AMD, and Intel GPUs provide OpenCL support, nearly any hardware setup, ranging from entry-level laptops to state-of-the-art compute clusters, may leverage GPU support. This should enable any interested user to run this software. Support for CUDA, Metal, and Vulkan processing backends is planned for future work.
6. How do I incorporate this library into my software?
    - The JHMR library is most easily incorporated using standard CMake practices, such as `add_subdirectory()` and `find_package()`. See [[this page|Adding-to-Other-Software]] for more details.

# Code and Programs for Related Publications
TODO: introduce
  * TBME
  * IPCAI/IJCARS
  * PMB
  * SPIE MI/CAOS
