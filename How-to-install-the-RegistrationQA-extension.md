## I. Introduction
Currently the extension is not (yet) available via the slicer extension manager, so you have to install the module from source code. The following steps have to be performed to get going.

## II. Installation steps 
### II.1 Get your Slicer4 environment ready
You will have to follow the Slicer4 installation guide for installation from source discribed on the Slicer [wiki page](http://www.slicer.org/slicerWiki/index.php/Documentation/4.0/Developers/Build_Instructions). Make sure your system meets all the requirements, including the compatible versions of the standard C++ libraries, QT, and cmake.

### II.2 Download the SlicerRT source code from GitHub
The RegistrationQA extension requires locally installed and build version of [SlicerRT](http://slicerrt.github.io/). Clone the SlicerRT git repository with the following command:

    $ git clone https://github.com/SlicerRt/SlicerRT.git SlicerRT-Source

### II.3 Build the SlicerRT extension
Create a SlicerRT-Build directory and run cmake:

    $ mkdir SlicerRT-Build
    $ cd SlicerRT-Build
    $ cmake -DSlicer_DIR:PATH=/path/to/Slicer-Superbuild/Slicer-build ../SlicerRT-Source/SlicerRT
    $ make

### II.4 Download the RegistrationQA source code from GitHub
You do not need an account with GitHub if you only want to download and build the extension. Clone the RegistrationQA git repository using the following command on the same directory level as your Slicer4 superbuild directory:

    $ git clone https://github.com/gsi-biomotion/SlicerRegistrationQA.git SlicerRegistrationQA

This will clone all the source code into a directory named SlicerRegistrationQA and you should be ready to compile.

### II.5 Build the SlicerRegistrationQA extension
Create a directory SlicerRegistrationQA-build and change to this directory. You can then build the Slicer extension just as any other Slicer extension running:

    $ mkdir SlicerRegistrationQA-build
    $ cd SlicerRegistrationQA-build
    $ cmake -DSlicer_DIR:PATH=/path/to/Slicer-Superbuild/Slicer-build -DSlicerRT_DIR:PATH=/path/to/SlicerRT-Build ../SlicerRegistrationQA
    $ make


for more details see the Slicer [wiki page](http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Build_Module)

### III.6. Add the Extension's library paths to Slicer
As for any other manually installed Slicer extension you have to add the lib/module_type directories of the module to the search path of Slicer. You do so by editing the applicatin settings after Slicer startup selecting _Edit -> Application Settings -> Modules_, adding the _lib/module_type_ paths from your SlicerRegistrationQA-build directory and restarting Slicer. Voila, you are ready to go.

