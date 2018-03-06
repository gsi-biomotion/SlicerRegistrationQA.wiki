### I. Introduction
This is an upcoming project at the very first beginning of its development. Currently the extension is not (yet) available via the slicer extension manager, so you have to install the module from source. The following steps have to be performed to get going.

### II. Installation steps 
#### II.1 Get your Slicer4 environment ready
You will have to follow the Slicer4 installation guide for installation from source discribed on the Slicer [wiki page](http://www.slicer.org/slicerWiki/index.php/Documentation/4.0/Developers/Build_Instructions). Make sure your system meets all the requirements, including the compatible versions of the standard C++ libraries, QT, and cmake. _Note for GSI members:_ At GSI we have suitable pre-installed versions of cmake and QT.

#### II.2 Download the RegistrationQA source code from GitHub
You do not need an account with GitHub if you only want to download and build the extension. Clone the slicer-dirqa git repository using the following command on the same directory level as your Slicer4 superbuild directory:

    $ git clone https://github.com/gsi-biomotion/SlicerRegistrationQA.git SlicerRegistrationQA

This will clone all the source code into a directory named SlicerRegistrationQA and you should be ready to compile.

#### II.3 Build the SlicerRegistrationQA extension
Create a directory SlicerRegistrationQA-build and change to this directory. You can then build the Slicer extension just as any other Slicer extension running:

    $ mkdir SlicerDIRQA-build
    $ cd SlicerDIRQA-build
    $ cmake -DSlicer_DIR:PATH=/path/to/Slicer-Superbuild/Slicer-build ../SlicerRegistrationQA


for more details see the Slicer [wiki page](http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Build_Module)

#### III.4. Add the Extension's library paths to Slicer
As for any other manually installed Slicer extension you have to add the lib/module_type directories of the module to the search path of Slicer. You do so by editing the applicatin settings after Slicer startup selecting _Edit -> Application Settings -> Modules_, adding the lib/module_type paths from your SlicerRegistrationQA-build directory and restarting Slicer. See also the instructions [here](). Voila, you are ready to go.

