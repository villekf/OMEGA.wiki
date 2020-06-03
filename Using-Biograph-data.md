# Biograph data

Main-files for the Biograph machines [mCT](https://github.com/villekf/OMEGA/blob/master/Biograph_mCT_main.m) and [Vision](https://github.com/villekf/OMEGA/blob/master/Biograph_Vision_main.m) are available. All the detector parameters as well as sinogram settings are set correctly for the machines.

For mCT supported are 64-bit list-mode data, 32-bit list-mode data, UNCOMPRESSED sinograms and GATE data. For Vision 64-bit list-mode data, UNCOMPRESSED sinograms and GATE data. 

The mex-files used to load this data are provided as a closed-source release ONLY, i.e. the source code for these files are not available. These mex-files are stored in the biograph-folder where you can find subfolders for Windows and Linux (no Mac support). Included are files for both MATLAB and Octave. For MATLAB, version 2015a or newer should work. It is recommended to delete the versions that you do not need. For MATLAB the files have an ending mexw64 (Windows) and mexa64 (Linux), for Octave simply mex in both cases.

When using list-mode or sinogram data, you will be prompted for the location of the files. For list-mode data, the data can be either .ptd or .l files. For sinograms, either .ptd or .s. 