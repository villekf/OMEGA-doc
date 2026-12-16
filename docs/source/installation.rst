Installation
============

.. contents:: Table of Contents
   :depth: 2
   :local:

This page describes how to install OMEGA and the software it depends on. Pick the route that fits your use:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Route
     - When to use it
   * - MATLAB toolbox (``.mltbx``)
     - MATLAB users. Includes precompiled files and adds the necessary folders to the MATLAB path automatically.
   * - ``pip install omegatomo``
     - Python users. Includes precompiled library files, but no examples and no macOS binaries.
   * - Source checkout (release archive or git clone)
     - MATLAB/Octave users who want to build the MEX-files themselves, Python users who want to compile the libraries, and anyone who wants the examples or the latest development version.

As a general rule, if you want to use `built-in algorithms <https://omega-doc.readthedocs.io/en/latest/reconstruction.html#built-in-reconstruction>`_ (implementation 2), you MUST also install ArrayFire and a GPU backend (OpenCL, CUDA, HIP or Metal; the ArrayFire CPU backend also works).

Python custom algorithms (forward and backward projection operators) do NOT need ArrayFire or any compilation, only the GPU packages listed in the :ref:`Python <install-python>` section.

Requirements at a glance
------------------------

If the precompiled binaries (included in the MATLAB toolbox, in the pip package and in the release archives) work on your system, you do not need a compiler or any SDK. You only need a GPU driver/runtime (OpenCL, CUDA or HIP) and, for the built-in algorithms (implementation 2), ArrayFire. You need the rest of the components only if you build OMEGA yourself.

.. list-table::
   :header-rows: 1
   :widths: 22 53 25

   * - Component
     - Needed for
     - Platforms
   * - C++ compiler
     - Building the MEX-files (MATLAB/Octave) or the libraries (Python). Not needed with working precompiled binaries or for Python custom algorithms.
     - Windows, Linux, macOS
   * - GPU driver/runtime
     - Running on a GPU with any backend.
     - Windows, Linux, macOS
   * - OpenCL library
     - Linking the OpenCL backend when building (``OpenCL.lib`` or ``libOpenCL.so``).
     - Windows, Linux
   * - CUDA toolkit
     - Building the CUDA backend (Nvidia GPUs).
     - Windows, Linux
   * - ROCm (HIP)
     - Building the HIP backend (AMD GPUs).
     - Windows, Linux
   * - Xcode + metal-cpp (Metal)
     - Building the Metal backend. The only backend on macOS.
     - macOS
   * - ArrayFire
     - Built-in algorithms (implementation 2); also used for device information in Python.
     - Windows, Linux, macOS
   * - ROOT
     - Loading ROOT data (optional).
     - Windows, Linux
   * - Python packages
     - ``numpy`` is required for Python; the others are optional, see :ref:`Python <install-python>`.
     - Windows, Linux, macOS

.. _install-getting:

Getting OMEGA
-------------

MATLAB
^^^^^^

Ignore this section if you intend to only use Python or Octave.

Install MATLAB for your platform. MATLAB R2016b or newer is recommended (some features require it); the latest release is always recommended. Only the 64-bit version is supported.

Image Processing Toolbox and Parallel Computing Toolbox are used for some specific features. In most cases (slower) fallback alternatives are used if these toolboxes are not found. The only function that requires Image Processing Toolbox is the anisotropic diffusion MRP (AD-MRP) prior when using either implementation 1 or 4. A warning is produced if the AD-MRP prior is used without the toolbox. Parallel Computing Toolbox is used, if available, with arc correction. MATLAB ``gpuArray`` inputs for implementation 5 operators additionally require the CUDA build of implementation 5, see :ref:`CUDA <install-cuda>`.

To get OMEGA itself, you have two options:

* Download the toolbox package (``OMEGA.-.Open-source.MATLAB.emission.tomography.software.mltbx``) from the `releases <https://github.com/villekf/OMEGA/releases>`_ and open it. All the necessary folders are added to the MATLAB path automatically.
* Download a release version from `releases <https://github.com/villekf/OMEGA/releases>`_, clone the current master (``git clone https://github.com/villekf/OMEGA.git`` or e.g. `GitHub Desktop <https://desktop.github.com/>`_) or download an archive of the `master branch <https://github.com/villekf/OMEGA/archive/master.zip>`_ and extract it to a folder of your choosing. Then add the ``source`` and ``mat-files`` folders to the MATLAB path. Add the ``biograph`` folder as well if you intend to use mCT or Vision list-mode data files.

In MATLAB you can add the folders by right clicking them and selecting "Add to path -> Selected folders", or by selecting the OMEGA folder itself and selecting "Add to path -> Selected folders and subfolders". You can also add the folders to the list of folders in "Set path", or use ``addpath``:

.. code-block:: matlab

   addpath('/path/to/OMEGA/source')
   addpath('/path/to/OMEGA/mat-files')
   % or everything at once
   addpath(genpath('/path/to/OMEGA'))

Octave
^^^^^^

Ignore this section if you intend to only use Python or MATLAB.

Install Octave for your platform:

* Windows: download the `binary installer <https://www.gnu.org/software/octave/download.html#ms-windows>`_ (Windows-64; the large data version should work as well).
* Linux: see the `Octave wiki <https://wiki.octave.org/Category:Installation>`_ for instructions for various distributions. You also need the Octave development files (e.g. ``liboctave-dev`` on Debian/Ubuntu). Alternatively, you can use `distribution independent <https://wiki.octave.org/Octave_for_GNU/Linux#Distribution_independent>`_ methods or `build from source <https://wiki.octave.org/Building>`_.
* macOS: see the `Octave wiki <https://wiki.octave.org/Octave_for_macOS>`_.

The io, image and statistics packages are required for some features. Install them in the Octave user interface with

.. code-block:: octave

   pkg install -forge io
   pkg install -forge image
   pkg install -forge statistics

after which you need to load the statistics and image packages (in every session):

.. code-block:: octave

   pkg load statistics
   pkg load image

The AD-MRP prior with implementations 1 and 4 does not work on Octave. A warning is produced if it is used.

Add the OMEGA folders to the path as described in the MATLAB section above.

.. _install-python:

Python
^^^^^^

Ignore this section if you intend to only use MATLAB or Octave.

Python 3.8 or newer is required. On Windows you can install Python manually or from the Microsoft Store, on Linux with the package manager of your distribution (e.g. ``sudo apt install python3``; often some version is preinstalled).

There are two ways to install OMEGA for Python.

**pip**

.. code-block:: bash

   pip install omegatomo

This installs ``numpy``, ``pymatreader``, ``scikit-image``, ``arrayfire`` and ``SimpleITK`` automatically and includes prebuilt library files (except on macOS, where you must compile the libraries yourself, see :ref:`Building OMEGA <install-building>`). The examples are NOT included in the pip package. Download them from https://github.com/villekf/OMEGA/tree/master/source/Python.

**Manual install (source checkout)**

Download OMEGA as described in the MATLAB section above and add ``/path/to/OMEGA/source/Python`` to PYTHONPATH (on Windows ``C:\path\to\OMEGA\source\Python``). In Spyder you can do this in Tools --> PYTHONPATH manager. Install the packages below with ``pip`` or ``conda``, e.g. ``pip install arrayfire``. The libraries have to be compiled, see :ref:`Building OMEGA <install-building>`.

**Required and optional packages**

* Required: ``numpy`` (version 1.20 or higher).
* ``scikit-image``: binning and some extended FOV cases.
* ``pymatreader``: loading mat-files (v7 and v7.3), mainly for precomputed data such as the example data used by the OMEGA examples. MATLAB or Octave is NOT required. SciPy only supports v7 mat-files.
* ``SimpleITK``: loading MetaImage-files, mainly for PET, e.g. GATE attenuation images.
* ``arrayfire``: displaying device info and custom algorithms with ArrayFire arrays. Highly recommended.
* ``pydicom``: loading DICOM data (e.g. ``createAttenMatrixCT``).
* PyROOT: loading ROOT data. Make sure that PyROOT is in PYTHONPATH.

**Packages for custom algorithms**

The custom algorithm reconstruction does not need ArrayFire or compilation, but depends on the GPU backend:

* OpenCL: ``pyopencl`` (or ``arrayfire`` arrays with the ArrayFire OpenCL backend).
* CUDA: ``cupy``, optionally ``torch`` (CUDA build). PyCUDA is no longer supported.
* HIP (AMD GPUs): ROCm builds of ``cupy`` and/or ``torch``, see :ref:`HIP <install-hip>`.
* Metal (macOS): ``torch`` with MPS, see :ref:`Metal <install-metal>`.

If you compute your own algorithms with OpenCL using ArrayFire, take into account this issue: https://github.com/arrayfire/arrayfire-python/issues/265, and this one as well if you use a CUDA device: https://github.com/arrayfire/arrayfire-python/issues/267.

C++ compiler
------------

Ignore this section if you use working precompiled binaries or only custom reconstructions in Python.

Compiled binaries are provided, but they might not work on all systems/configurations. In that case you need to compile the code yourself. A compiler is needed to build the MEX-files in MATLAB/Octave or the library files for Python. Building is described in :ref:`Building OMEGA <install-building>`. C++17 is needed for the HIP, Metal and Inveon builds; the build scripts handle this.

Windows
^^^^^^^

Install `Visual Studio <https://visualstudio.microsoft.com/downloads/>`_ with the "Desktop development with C++" workload. No additional features are needed. Depending on your MATLAB version you might need an `older version <https://visualstudio.microsoft.com/vs/older-downloads/>`_; for a list of the compilers supported by each MATLAB release see https://www.mathworks.com/support/requirements/previous-releases.html. Visual Studio Build Tools, for example https://aka.ms/vs/17/release/vs_BuildTools.exe, may also work, but their use has not been tested with MATLAB.

* MATLAB: the command ``mex -setup C++`` shows the currently selected compiler, lists all available compilers and shows the commands needed to switch compiler.
* Python: any version of Visual Studio should suffice.
* CUDA support with MATLAB on Windows requires Visual Studio (not MinGW).
* MATLAB allows the use of `MinGW-w64 <https://se.mathworks.com/matlabcentral/fileexchange/52848-matlab-support-for-mingw-w64-c-c-compiler>`_, but then ArrayFire (implementation 2) does not work unless ArrayFire is built from source with MinGW (see :ref:`ArrayFire <install-arrayfire>`), and CUDA is not available.
* Octave uses its built-in MinGW compiler. Implementation 2 works only with a self-built ArrayFire (see :ref:`ArrayFire <install-arrayfire>`), and CUDA never works.

Linux
^^^^^

Install g++, for example on Ubuntu with

.. code-block:: bash

   sudo apt install build-essential

With MATLAB it is recommended to use the g++ version supported by your MATLAB release (see the list at https://www.mathworks.com/support/requirements/previous-releases.html), though newer versions work almost all the time. Some combinations of MATLAB and g++ lead to errors, see :ref:`Troubleshooting <troubleshooting>`. With Octave and Python the g++ version should not matter.

macOS
^^^^^

Install `Xcode <https://apps.apple.com/us/app/xcode/id497799835?mt=12>`_ from the App Store, including the command line tools (clang). See the :ref:`Metal <install-metal>` section for the other requirements. CUDA is not supported on macOS.

GPU backends
------------

Ignore this section if you intend to only use custom reconstructions in Python without building anything (you still need the packages listed in :ref:`Python <install-python>`).

OMEGA supports four GPU backends. Use the one that matches your hardware and platform:

* OpenCL: any GPU (Nvidia, AMD, Intel) and also CPUs, on Windows and Linux. OpenCL is always built.
* CUDA: Nvidia GPUs, on Windows and Linux.
* HIP: AMD GPUs, on Windows and Linux (new in 2.3).
* Metal: Apple Silicon, on macOS. On macOS Metal is the only supported backend.

.. _install-opencl:

OpenCL
^^^^^^

The OpenCL headers are bundled with OMEGA (``source/cpp/CL``) and always used. Do not install OpenCL headers.

**Running** requires a driver/runtime (ICD):

* For GPUs the official driver from the GPU vendor is enough (`AMD <https://www.amd.com/en/support>`_, Nvidia, Intel).
* For CPUs, install either `PoCL <https://portablecl.org/>`_ (`releases <https://github.com/pocl/pocl/releases>`_) or the `Intel CPU runtime <https://www.intel.com/content/www/us/en/developer/articles/tool/opencl-drivers.html>`_. PoCL is especially recommended for AMD CPUs. If you use the default PoCL install path on Linux, move ``/usr/local/etc/OpenCL/vendors/pocl.icd`` to ``/etc/OpenCL/vendors/``.
* A useful, but not necessary, program is `clinfo <https://github.com/Oblomov/clinfo>`_ (e.g. ``sudo apt-get install clinfo``) that lists all the available OpenCL platforms and devices.

**Building** additionally needs the OpenCL library to link against:

* Windows: ``OpenCL.lib`` from any OpenCL SDK: the CUDA toolkit, the `Khronos OpenCL-SDK <https://github.com/KhronosGroup/OpenCL-SDK/releases>`_ or the `OCL-SDK <https://github.com/GPUOpen-LibrariesAndSDKs/OCL-SDK/releases>`_. ``install_mex`` and ``compile.py`` look for the SDK using the environment variables ``CUDA_PATH``, ``OCL_ROOT`` (``lib/x86_64`` or ``lib``), ``INTELOCLSDKROOT`` and ``AMDAPPSDKROOT``, and for an ``OCL_SDK_Light`` folder in Documents, Downloads and Program Files (x86).
* Linux: ``libOpenCL.so``, e.g. on Debian/Ubuntu

  .. code-block:: bash

     sudo apt install ocl-icd-opencl-dev

  Alternatives are ``nvidia-opencl-dev`` or ``intel-opencl-icd`` (Intel runtime). By default ``/opt/intel/opencl``, ``/usr/local/cuda`` (``targets/x86_64-linux``) and ``/usr/lib/x86_64-linux-gnu`` are searched.

Without an OpenCL SDK, ``install_mex`` and ``compile.py`` skip only the OpenCL builds (with a warning); the CUDA, HIP and CPU builds do not need it.

If the library is in a non-standard location, give the paths manually: in MATLAB ``install_mex(0, OPENCL_INCLUDE_PATH, OPENCL_LIB_PATH)`` (the include path is still accepted and on Windows used to locate the SDK, but its headers are not used) and in Python ``python compile.py -O /path/to/OpenCL`` (uses ``<path>/include``; the library is searched in the first existing of ``lib/x64``, ``lib/x86_64`` and ``lib`` on Windows, and ``lib``, ``lib64`` and ``lib/x86_64`` on Linux).

.. _install-cuda:

CUDA
^^^^

CUDA is for Nvidia GPUs. Install the `CUDA toolkit <https://developer.nvidia.com/cuda-downloads>`_ (needed for building; both the Development and Runtime libraries are required). On Linux ``/usr/local/cuda`` (and ``/usr/local/cuda-X.Y``) is searched, on Windows the ``CUDA_PATH`` environment variable is used. CUDA support with MATLAB on Windows needs Visual Studio (not MinGW).

* MATLAB: select CUDA with ``options.use_CUDA = true`` (implementation 2). The ``install_mex`` inputs ``USE_CUDA`` (default true) and ``CUDA_PATH`` control the build.
* Python: ``options.useCUDA = True``. Custom algorithms need ``cupy`` (required for CUDA) and optionally ``torch`` (CUDA build).
* MATLAB ``gpuArray`` inputs for implementation 5 operators need the CUDA build of implementation 5, which is built when the toolkit is found.

.. _install-hip:

HIP (AMD GPUs)
^^^^^^^^^^^^^^

HIP is new in OMEGA 2.3 and works on Linux and Windows. It supports implementation 2 (built-in algorithms, MATLAB and Python) and Python custom operators.

**Common facts**

* Implementation 2 needs ArrayFire built with the HIP backend from the ``experimental/hip`` branch https://github.com/arrayfire/arrayfire/tree/experimental/hip (it is not in official ArrayFire releases). Use the CMake option ``AF_BUILD_HIP=ON``. The HIP backend is built as the library ``afcuda``, so it replaces the CUDA backend: HIP and CUDA backends cannot be built together. ROCm 7.0 or newer is required. The HIP compiler can be given e.g. with ``-DCMAKE_HIP_COMPILER=/opt/rocm/llvm/bin/clang++``. The general ArrayFire build instructions are on the `ArrayFire wiki <https://github.com/arrayfire/arrayfire/wiki>`_.
* ``install_mex`` and ``compile.py`` try HIP only when a ROCm root is found, and build the CUDA version otherwise. If the HIP build fails, a warning is shown before the CUDA version is built. Both produce the same files (``CUDA_matrixfree*`` MEX-files, ``CUDA_matrixfree*_lib`` libraries); OpenCL is always built as well. On a machine with ROCm the "CUDA" option therefore uses HIP: in MATLAB ``options.use_CUDA = true`` and in Python ``options.useCUDA = True``. If you want the CUDA build on a machine that also has ROCm, unset ``HIP_PATH`` and ``ROCM_PATH`` (on Linux ``/opt/rocm`` is also detected automatically).
* ROCm is searched as follows:

  * Linux: ``ROCM_PATH``, then ``HIP_PATH``, then ``/opt/rocm``. The folder must contain ``include/hip`` and the libraries in ``lib`` (not ``lib64``).
  * Windows: ``HIP_PATH``, then ``ROCM_PATH``, then ``C:\Program Files\AMD\ROCm\X.Y``. The folder must contain ``include\hip``.
  * MATLAB: if none is found, the 7th input of ``install_mex`` (``CUDA_PATH``) is used as the ROCm root if it contains ``include/hip``.

* Python custom operators use ROCm builds of ``cupy`` and/or ``torch``. They are selected the same way as CUDA (``options.useCUDA = True``, ``options.useCuPy = True``, PyTorch device ``"cuda"``); HIP is detected automatically. ``options.useMAD`` controls HIP unsafe atomics (faster backprojection, gfx90a only).
* Limitation: CuPy has no texture support on ROCm, so forward projector types 4 and 5 and backprojector type 5 are not available in Python custom operators. Buffers are used automatically (``useImages`` is set to False). Types 1, 2, 3 and backprojector 4 (``projector_type`` 14) work.
* Limitation on gfx90a (MI200 series, e.g. LUMI): ROCm refuses 3D textures with linear interpolation, which CT projector types 4 and 5 use with ``useImages = true``. Use ``options.useImages = false`` there.
* Device numbers differ between backends (HIP and OpenCL can order the GPUs differently).

**Linux**

#. Install ROCm following `AMD's instructions <https://rocm.docs.amd.com/projects/install-on-linux/en/latest/>`_.
#. Build ArrayFire from the ``experimental/hip`` branch against it (see above).
#. Add the ArrayFire library folder and ``/opt/rocm/lib`` to ``LD_LIBRARY_PATH`` (or configure ``ldconfig``).
#. Build OMEGA, see :ref:`Building OMEGA <install-building>`.

**Windows**

.. warning::

   The Windows HIP support is experimental and has been tested on a single configuration only (Radeon RX 7900 XT).

The tested route uses the ROCm Python wheels from AMD's TheRock project (https://github.com/ROCm/TheRock/blob/main/RELEASES.md). The AMD HIP SDK installer has not been tested with OMEGA (ArrayFire's HIP branch did not work with it).

#. Install the ROCm wheels:

   .. code-block:: powershell

      pip install --index-url https://nightly.repo.amd.com/rocm/whl-next/ "rocm[libraries,devel,device-gfx1100]"

   Replace ``device-gfx1100`` with the target of your GPU (see RELEASES.md; the stable index is https://stable.repo.amd.com/rocm/whl-next/). Check the installation with ``rocm-sdk test``. ``rocm-sdk path --root`` prints the SDK root (the ``_rocm_sdk_devel`` folder).

#. Build ArrayFire from the ``experimental/hip`` branch against the SAME ROCm version. Use the MSVC toolset 14.40 or newer of Visual Studio for both ArrayFire and OMEGA.

#. For building, set ``HIP_PATH`` to the ROCm SDK root, for example the folder printed by ``rocm-sdk path --root``. It must contain ``include\hip`` and a ``lib`` folder with ``amdhip64.lib`` and ``hiprtc.lib``. Then run ``install_mex`` or ``compile.py``.

   At run time, ``HIP_PATH`` must point to one of the ``_rocm_sdk_*`` folders inside the wheel's ``site-packages`` (tested with ``_rocm_sdk_core``). OMEGA (Python) adds ``HIP_PATH\bin``, ``HIP_PATH\lib`` and all sibling ``_rocm_sdk_*`` folders to the DLL search path, so that the ROCm libraries needed by ArrayFire (hipblas, hipfft, etc.) are found.

#. MATLAB only: the AMD display driver installs its own ``amdhip64`` DLL in System32, which shadows the copy in the wheel. The tested workaround is to run the following at the start of each MATLAB session (in a fresh session, before any OMEGA call):

   .. code-block:: matlab

      pyenv('Version', 'C:\path\to\python.exe', 'ExecutionMode', 'InProcess');
      py.rocm_sdk.initialize_process(pyargs('preload_shortnames', ...
          py.list({'amdhip64','hiprtc','hipblas','hipfft','hipsparse','hipsolver'})));
      setenv('HIP_PATH', 'C:\path\to\site-packages\_rocm_sdk_core');
      setenv('ROCM_PATH', 'C:\path\to\site-packages\_rocm_sdk_core');

   Do not add ``amd_comgr`` to the preload list. MATLAB R2024b and older ship a C++ runtime (``msvcp140`` older than 14.40) that crashes the HIP ArrayFire, so use R2025b or newer.

#. Check that the build really is HIP (if the HIP build fails, ``install_mex`` shows the warning "HIP build failed, building the CUDA version instead" and builds the CUDA version under the same file names; ``install_mex(1)`` also shows the compiler error):

   .. code-block:: powershell

      dumpbin /DEPENDENTS CUDA_matrixfree.mexw64

   The output should list ``amdhip64``, ``hiprtc`` and ``afcuda``, not ``nvcuda`` or ``nvrtc``.

.. _install-metal:

Metal (macOS)
^^^^^^^^^^^^^

.. note::

   These are initial instructions and may change.

On macOS only Metal is supported (Apple Silicon). There is no CUDA, HIP or OpenCL support on macOS. Metal supports projector types 1, 2, 4 and 6 and has been tested with selected SPECT and CBCT examples. 64-bit atomics are not available (``use_64bit_atomics`` is switched off automatically with a warning) and layered textures are disabled with Metal.

What gets built:

* MATLAB/Octave: ``install_mex`` builds implementation 2 (``OpenCL_matrixfree*``, using the ArrayFire Metal backend) and implementation 5 (``OpenCL_matrixfree_multi_gpu``). Implementations 1, 3 and 4 (CPU, plain OpenCL) are NOT built on macOS.
* Python: ``compile.py`` builds only the Metal implementation 2 library. Custom operators use PyTorch with MPS: ``options.useTorch = True``, ``options.useMetal = True`` and device ``"mps"``. Metal operators require ``useTorch = True``. Initial support covers SPECT and CBCT, see the PyTorch examples, e.g. ``SPECT_main_DIP_PyTorch.py`` and ``SPECT_custom_algorithm_example_PyTorch.py``.

Requirements for building:

#. Xcode (from the App Store) including the command line tools.
#. `metal-cpp <https://developer.apple.com/metal/cpp/>`_ (also on `GitHub <https://github.com/apple/metal-cpp>`_). Generate the single header in the extracted folder:

   .. code-block:: bash

      ./SingleHeader/MakeSingleHeader.py Foundation/Foundation.hpp QuartzCore/QuartzCore.hpp Metal/Metal.hpp

   This creates ``SingleHeader/Metal.hpp``. Put it for example in ``~/Documents/metal-cpp/include/Metal.hpp`` (the default location checked by ``install_mex``) and set ``METALCPP_INCLUDE_PATH`` to the folder that contains ``Metal.hpp``:

   .. code-block:: bash

      export METALCPP_INCLUDE_PATH="$HOME/Documents/metal-cpp/include"

   If MATLAB is not started from that shell, set the variable in MATLAB before running ``install_mex``:

   .. code-block:: matlab

      setenv('METALCPP_INCLUDE_PATH', fullfile(getenv('HOME'), 'Documents', 'metal-cpp', 'include'))

   ``install_mex`` also checks ``source/cpp/Metal.hpp`` (for backwards compatibility). ``compile.py`` looks for ``Metal.hpp`` in ``METALCPP_INCLUDE_PATH``, then in ``source/cpp``, then in ``~/Documents/metal-cpp/include`` (the same as ``install_mex``).

#. ArrayFire with the Metal backend, see :ref:`ArrayFire <install-arrayfire>`.

Both ``install_mex`` and ``compile.py`` need ``libafmetal.dylib`` in ``<ArrayFire>/lib`` (``compile.py`` links against it and stops with a message if it is missing), and ``install_mex`` gives an error if ``Metal.hpp`` or the Metal ArrayFire is not found. ``install_mex`` reads the minimum macOS version from ``libafmetal.dylib`` and matches it.

.. _install-arrayfire:

ArrayFire
---------

Ignore this section if you intend to only use custom reconstructions in Python.

ArrayFire is required for the built-in algorithms (implementation 2). For the HIP and Metal backends ArrayFire must be built from source (see below).

Windows
^^^^^^^

Download the Windows binary from https://arrayfire.com/download/ and install it. The installer sets the ``AF_PATH`` environment variable, which ``install_mex`` and ``compile.py`` use to find ArrayFire. For more help see http://arrayfire.org/docs/installing.htm#Windows. Make sure that ArrayFire is added to PATH (needed by MATLAB/Octave; Python finds the DLLs on its own from ``AF_PATH``, ``CUDA_PATH`` and ``HIP_PATH``/``ROCM_PATH``).

This applies to MATLAB and Python with Visual Studio. For Octave and for MATLAB with MinGW-w64 you need to build ArrayFire manually, and only OpenCL is supported. For details see https://github.com/villekf/OMEGA/wiki/Building-ArrayFire-with-Mingw-on-Windows.

Linux
^^^^^

Download the Linux binary from `ArrayFire <https://arrayfire.com/download/>`_ and install it. For more help see `here <http://arrayfire.org/docs/installing.htm#Linux>`_. If you want a simple install of OMEGA, install ArrayFire to the default location in ``/opt``.

If you use MATLAB and/or Octave, you must rename the ``libforge`` files in ``/opt/arrayfire/lib64`` to something else (e.g. ``libforge.so.old``), or simply delete them, since ArrayFire's graphics features (Forge) are not used in OMEGA. Alternatively, you can use a "`no-GL <http://arrayfire.s3.amazonaws.com/3.6.2/ArrayFire-no-gl-v3.6.2_Linux_x86_64.sh>`_" version, which is older but should work. Leaving the ``libforge.so`` files with their original names will most likely lead to crashes as of ArrayFire 3.9.0 and earlier (except the no-GL versions) with MATLAB or Octave, see :ref:`Troubleshooting <troubleshooting>`.

Alternatively, `build from source <https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-Linux>`_. If you build ArrayFire from source, it is recommended to disable Forge (set ``AF_BUILD_FORGE`` to ``OFF``), otherwise you might get unstable behavior.

Make sure ``/path/to/arrayfire/lib64`` (or ``lib`` if you built from source) is in ``LD_LIBRARY_PATH``. If you have sudo permission and installed ArrayFire with its installer, this is already taken care of. Otherwise add the path in the terminal:

.. code-block:: bash

   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/path/to/arrayfire/lib64

To avoid typing this every time you open a terminal, add it to ``.bashrc``, ``.profile`` or similar. Alternatively, configure ``ldconfig``.

HIP and Metal builds
^^^^^^^^^^^^^^^^^^^^

The HIP and Metal backends are not part of official ArrayFire releases and need ArrayFire built from source from experimental branches:

* HIP (Linux and Windows): branch ``experimental/hip`` with the CMake option ``AF_BUILD_HIP=ON``. See :ref:`HIP <install-hip>`.
* Metal (macOS): branch ``experimental/metal`` (https://github.com/arrayfire/arrayfire/tree/experimental/metal) with the CMake option ``AF_BUILD_METAL=ON`` (library ``afmetal``). Install it to ``/opt/arrayfire``, which is the default location for both ``install_mex`` and ``compile.py``; otherwise give the path. See :ref:`Metal <install-metal>`.

For general build instructions see the `ArrayFire wiki <https://github.com/arrayfire/arrayfire/wiki>`_.

.. _install-building:

Building OMEGA
--------------

Ignore this section if the precompiled files work or you only use custom reconstructions in Python. If you have trouble building, you can also try the precompiled files from the `releases <https://github.com/villekf/OMEGA/releases>`_ page.

MATLAB and Octave
^^^^^^^^^^^^^^^^^

Add the OMEGA folders to the path (see :ref:`Getting OMEGA <install-getting>`) and run

.. code-block:: matlab

   install_mex

``install_mex(1)`` shows the compiler errors. The full signature is

.. code-block:: matlab

   install_mex(VERBOSE, OPENCL_INCLUDE_PATH, OPENCL_LIB_PATH, AF_PATH, ROOT_PATH, USE_CUDA, CUDA_PATH, IMPLEMENTATION)

Pass ``[]`` for any input to keep its default, e.g. ``install_mex(0, [], [], '/path/to/arrayfire')``. See also ``help install_mex``.

.. list-table::
   :header-rows: 1
   :widths: 5 25 70

   * - #
     - Input
     - Description
   * - 1
     - ``VERBOSE``
     - Set to 1 to show compiler output and errors.
   * - 2
     - ``OPENCL_INCLUDE_PATH``
     - OpenCL include folder. Still accepted; on Windows used to locate the OpenCL SDK, but its headers are not used (the bundled headers are always used).
   * - 3
     - ``OPENCL_LIB_PATH``
     - Folder containing the OpenCL library.
   * - 4
     - ``AF_PATH``
     - ArrayFire folder.
   * - 5
     - ``ROOT_PATH``
     - ROOT folder.
   * - 6
     - ``USE_CUDA``
     - Build the CUDA (or HIP) backend. Default true.
   * - 7
     - ``CUDA_PATH``
     - CUDA toolkit folder. Also used as the ROCm root if no ROCm is found and the folder contains ``include/hip``.
   * - 8
     - ``IMPLEMENTATION``
     - Default 0 builds everything. 1 or 4 builds implementations 1 and 4, 2 builds implementation 2, and 3 builds implementations 3 and 5. On macOS use 2 or 5.

Default search locations and environment variables:

* ArrayFire: on Windows the ``AF_PATH`` environment variable (set by the ArrayFire installer); on Linux ``/opt/arrayfire``, ``/usr/local``, ``/usr/local/arrayfire``, ``~/arrayfire`` and ``~/ArrayFire-X.Y.Z-Linux``; on macOS ``/opt/arrayfire``.
* ROOT: ``root-config``, or ``/opt/root`` and ``C:\Program Files\root``.
* Other environment variables read: ``CUDA_PATH``, ``OCL_ROOT`` (and the other OpenCL SDK variables, see :ref:`OpenCL <install-opencl>`), ``HIP_PATH``, ``ROCM_PATH`` and, on macOS, ``METALCPP_INCLUDE_PATH``.

Messages to expect include "OpenCL support enabled", "HIP support enabled" or "CUDA support enabled", and "Implementations 3 and 5 built". To build only a single implementation, use the last input, e.g. ``install_mex(0, [], [], [], [], [], [], 2)``.

On macOS only the Metal implementations are built, see :ref:`Metal <install-metal>`.

Python
^^^^^^

**Source checkout**

Add ``/path/to/OMEGA/source/Python`` to PYTHONPATH, then navigate to that folder in a terminal (on Windows either the command prompt or PowerShell) and run

.. code-block:: bash

   python compile.py

(``python3 compile.py`` or, on Windows, ``py compile.py`` also work.) Optional arguments:

* ``-A /path/to/ArrayFire``: ArrayFire location. On Windows the script otherwise uses ``AF_PATH`` or the ArrayFire folders in Documents and Downloads, and gives an error if ArrayFire is not found. On Linux ``/opt/arrayfire`` (``lib64``) or ``AF_PATH`` is used.
* ``-O /path/to/OpenCL``: OpenCL SDK location, see :ref:`OpenCL <install-opencl>`.
* ``-R /path/to/ROOT``: ROOT location.

On Windows the script finds Visual Studio (2017 to 2026, including Build Tools) automatically with ``vswhere``. If it fails, run the compilation from "x64 Native Tools Command Prompt for VS" (any Visual Studio version) from the Windows start menu; the process is otherwise identical. On Linux g++ is required.

At run time Python on Windows finds the DLLs on its own from ``AF_PATH``, ``CUDA_PATH`` and ``HIP_PATH``/``ROCM_PATH`` (Python 3.8 and newer no longer use PATH for DLLs). On Linux the ArrayFire library folder (``lib64`` or ``lib``) must be in ``LD_LIBRARY_PATH`` (or configured with ``ldconfig``).

**pip install**

With the pip version you should not need to compile anything. If you run into issues with the precompiled files, or you use macOS, you can compile the libraries yourself in an interactive Python session:

.. code-block:: python

   from omegatomo.util.compile import compileOMEGA
   compileOMEGA()

The ArrayFire, OpenCL and ROOT paths can be given with the same options as above, either as a list or as a single string:

.. code-block:: python

   compileOMEGA(['-A', '/path/to/arrayfire', '-R', '/path/to/ROOT'])
   compileOMEGA('-A /path/to/arrayfire -R /path/to/ROOT')

With the string form, put paths that contain spaces in quotes, e.g. ``compileOMEGA('-A "C:\Program Files\ArrayFire\v3"')``; the list form needs no quotes.

macOS
^^^^^

On macOS there are no precompiled binaries in the pip package, so you must compile (``compileOMEGA()`` or ``python compile.py``, optionally with ``-A /path/to/arrayfire``, i.e. ``compileOMEGA(['-A', '/path/to/arrayfire'])``). Only the Metal implementation 2 library is built, see :ref:`Metal <install-metal>`. MATLAB/Octave users run ``install_mex`` as above.

Checking the installation
-------------------------

Use the device info functions to check that the GPUs are visible:

* MATLAB/Octave: ``OpenCL_device_info()`` lists the OpenCL platforms and devices, ``ArrayFire_OpenCL_device_info()`` lists the ArrayFire devices.
* Python:

  .. code-block:: python

     from omegatomo.util.devinfo import deviceInfo
     deviceInfo()      # OpenCL devices (needs pyopencl)
     deviceInfo(True)  # ArrayFire devices

Note that device numbers differ between backends (e.g. HIP and OpenCL can order the GPUs differently).

.. _troubleshooting:

Troubleshooting
---------------

MATLAB on Linux: libstdc++ errors
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you are using MATLAB R2017b or EARLIER, you will most likely encounter problems when running the mex-files. The same can happen if you use the latest gcc/g++ with MATLAB R2020a or earlier. One alternative is to install the supported compiler of the MATLAB version in use (see `here <https://www.mathworks.com/support/requirements/previous-releases.html>`_) and then re-run ``install_mex`` (the supported compiler is used if available). You can also try one of the solutions presented `here <https://www.mathworks.com/matlabcentral/answers/329796-issue-with-libstdc-so-6>`_ or the precompiled mex-files from `releases <https://github.com/villekf/OMEGA/releases>`_. In short there are three possibilities:

1. Install the compiler that MATLAB supports. If you are using, for example, Ubuntu 20, you can install an older g++ as outlined `here <https://askubuntu.com/questions/1229774/how-to-use-an-older-version-of-gcc>`_. Note that you need to install g++ (e.g. ``sudo apt install g++-6``). If you are using R2017b or earlier, see `here <https://askubuntu.com/questions/1036108/install-gcc-4-9-at-ubuntu-18-04>`_. Then re-run ``install_mex``.

2. Locate the system version of ``libstdc++.so.6`` and create an alias in ``.bashrc`` for MATLAB to use it, for example

   .. code-block:: bash

      alias matlab='LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libstdc++.so.6 /path/to/MATLAB/bin/matlab -desktop'

   and then run MATLAB in the terminal with the command ``matlab``. Or simply run MATLAB with the same ``LD_PRELOAD``.

3. Rename the ``libstdc++.so.6`` file that ships with MATLAB, located in ``/path/to/MATLAB/sys/os/glnxa64/``, e.g.

   .. code-block:: bash

      sudo mv /path/to/MATLAB/sys/os/glnxa64/libstdc++.so.6 /path/to/MATLAB/sys/os/glnxa64/libstdc++.so.6.old

ROOT data in MATLAB on Linux: libtbb errors
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When importing ROOT data, you might run into errors (the crashes with R2018b and earlier can be fixed by running MATLAB with ``matlab -nojvm``, however, errors can still occur after this). These occur if you are using ROOT 6.16 or later with MATLAB (Octave and Python are unaffected). R2020b (and probably newer ones) is unaffected. The errors can be fixed by methods similar to the above, with two additional possibilities:

1. Locate the ROOT version of ``libtbb.so.2`` and create an alias in ``.bashrc`` for MATLAB to use it, for example

   .. code-block:: bash

      alias matlab='LD_PRELOAD=/opt/root/lib/libtbb.so.2 /path/to/MATLAB/bin/matlab -desktop'

   and then run MATLAB in the terminal with the command ``matlab``. Or simply run MATLAB with the same ``LD_PRELOAD``.

2. Rename the ``libtbb.so.2`` file that ships with MATLAB, located in ``/path/to/MATLAB/bin/glnxa64/``, e.g.

   .. code-block:: bash

      sudo mv /path/to/MATLAB/bin/glnxa64/libtbb.so.2 /path/to/MATLAB/bin/glnxa64/libtbb.so.2.old

   This is not recommended if the system is used by other users who use the same MATLAB.

3. Install ROOT 6.14 or earlier.

4. Use Octave or Python for ROOT data import.

ArrayFire crashes
^^^^^^^^^^^^^^^^^

On Linux, crashes when using ArrayFire (as of ArrayFire 3.9.0 and earlier) with MATLAB or Octave are most likely caused by the ``libforge`` files. Rename or delete them, or build ArrayFire with ``AF_BUILD_FORGE=OFF``, see :ref:`ArrayFire <install-arrayfire>`. Also make sure that the ArrayFire library folder is in ``LD_LIBRARY_PATH``.

Octave
^^^^^^

* The AD-MRP prior with implementations 1 and 4 does not work on Octave.
* On Windows, building implementations 3 and 5 fails with Octave 9.2. Octave 8.3 works.
* Implementation 2 on Octave (Windows) works only with a self-built ArrayFire, see :ref:`ArrayFire <install-arrayfire>`.

Windows: "could not find module or one of its dependencies"
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This error means that a runtime DLL cannot be found. In MATLAB it reads "Invalid MEX-file ... The specified module could not be found." and in Python "Could not find module ... (or one of its dependencies)". The folders containing the required DLLs are not in the DLL search path, i.e. the folders containing the required DLLs are not in the DLL search path. Check that ``AF_PATH``, ``CUDA_PATH`` and/or ``HIP_PATH`` point to the correct folders. To see which DLLs a MEX-file or library needs, use ``dumpbin`` (available in a Visual Studio developer prompt):

.. code-block:: powershell

   dumpbin /DEPENDENTS CUDA_matrixfree.mexw64

HIP build falls back to CUDA
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If the HIP build fails, ``install_mex`` shows the warning "HIP build failed, building the CUDA version instead" and builds the CUDA version under the same file names. You can also recognise this from the output: "CUDA support enabled" instead of "HIP support enabled". Run ``install_mex(1)`` to see the compiler error. ``compile.py`` prints "HIP build failed" (or "ROCm/HIP not found.") before trying CUDA. On Windows you can check which backend was built with ``dumpbin /DEPENDENTS CUDA_matrixfree.mexw64`` (from a Visual Studio developer prompt), which should list ``amdhip64``, ``hiprtc`` and ``afcuda`` for HIP, not ``nvcuda`` or ``nvrtc``. See :ref:`HIP <install-hip>`.

Optional software
-----------------

This section describes the optional software that can be used in OMEGA, but which are not required for any of the core functions. Most of these are for MATLAB only.

If you wish to use NIfTI data or save data as NIfTI format, on MATLAB you'll need EITHER image processing toolbox OR `Tools for NIfTI and ANALYZE image <https://se.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image>`_.
For Octave, only Tools for NIfTI and ANALYZE image can be used, though it hasn't been tested. For Python you can try `NiBabel <https://nipy.org/nibabel/>`_.

For Analyze data, you'll need the above `Tools for NIfTI and ANALYZE image <https://se.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image>`_ in all cases.

For DICOM data, you'll need image processing toolbox on MATLAB and `dicom package <https://octave.sourceforge.io/dicom/index.html>`_ on Octave (untested). In Python you can use ``pydicom`` package to load DICOM data.

For 3D volumetric visualization, there is built-in support for `vol3d <https://www.mathworks.com/matlabcentral/fileexchange/22940-vol3d-v2>`_ in `visualize_pet.m <https://github.com/villekf/OMEGA/blob/master/visualize_pet.m#L344>`_.

For random subset sampling (``subset_type = 3``), `Shuffle <https://www.mathworks.com/matlabcentral/fileexchange/27076-shuffle>`_ can speed up the process as it is both faster and more memory efficient than the built-in function. Note that you need to
enable this by setting ``options.shuffle = true``. MATLAB only!
