# THIS DOCUMENTATION IS FOR VERSIONS 1.2.1 AND BELOW. FOR VERSION 2.0 AND UP, SEE [https://omega-doc.readthedocs.io/en/latest/](https://omega-doc.readthedocs.io/en/latest/). MOST OF THE PET RELATED DOCUMENTATION HERE IS STILL VALID FOR VERSION 2.0 AND UP THOUGH.

Welcome to the OMEGA wiki!

The same documentation can be found in HTML format in the doc-folder and can be viewed in MATLAB documentation under the "Supplemental software" label. You can also manually view it by opening [contents.html](https://github.com/villekf/OMEGA/blob/master/doc/contents.html).

# Help contents

[Getting started](https://github.com/villekf/OMEGA/wiki/Getting-started)

Basic information on the toolbox. You should read this first.

[Installation help](https://github.com/villekf/OMEGA/wiki/Installation-help)

If you are having trouble installing some of the specific features, see this page for more detailed information.

[Toolbox overview](https://github.com/villekf/OMEGA/wiki/Toolbox-overview)

This page explains the general workings of the toolbox, i.e. how the toolbox actually works. It also explains some of the technical aspects of the toolbox.

[PET Tutorials](https://github.com/villekf/OMEGA/wiki/PET-Tutorial)

This page contains a simple PET tutorial and an advanced example. 

[CT Tutorials](https://github.com/villekf/OMEGA/wiki/CT-Tutorial)

This page contains tutorial information on the use of CT data.

[Function help](https://github.com/villekf/OMEGA/wiki/Function-help)

This article explains what each variable in the main-files (e.g. [`gate_main.m`](https://github.com/villekf/OMEGA/blob/master/gate_main.m)) does and also explains what each function in OMEGA actually does. Additional help can be obtained from MATLAB/Octave itself by typing `help function_name`, e.g. `help plotMichelogram`.

[Extracting GATE scatter, randoms and trues data](https://github.com/villekf/OMEGA/wiki/Extracting-GATE-scatter,-randoms-and-trues-data)

This page explains how you can obtain the scatter, randoms and/or trues data from the [GATE](http://www.opengatecollaboration.org/) input.

[Useful information](https://github.com/villekf/OMEGA/wiki/Useful-information)

This page contains information that should be useful when starting to use the toolbox. It contains recommendations on choosing the right projector and implementation as well as general tips and things to take into consideration when using OMEGA.

[Visualization](https://github.com/villekf/OMEGA/wiki/Visualization)

This page contains tips and information on how to visualize the reconstructed data.

[Using GATE PET data](https://github.com/villekf/OMEGA/wiki/Using-GATE-PET-data)

Contains details on what to take into account when simulating GATE PET data to be used in OMEGA.

[Using GATE CT data](https://github.com/villekf/OMEGA/wiki/Using-GATE-CT-data)

Contains details on what to take into account when simulating GATE CT data to be used in OMEGA.

[Using TOF data](https://github.com/villekf/OMEGA/wiki/Using-TOF-data)

This page explains how to use and construct TOF data with OMEGA.

[Extracting the system matrix](https://github.com/villekf/OMEGA/wiki/Extracting-the-system-matrix)

If you want to obtain a system matrix for your PET system, this page explains how that can be achieved. The system matrix is the matrix _A_ in the equation _y_ = _Ax_, where _y_ are the measurements and _x_ the reconstructed image.

[Computing the forward and/or backward projections](https://github.com/villekf/OMEGA/wiki/Computing-the-forward-and-or-backward-projections)

This page explains how you can compute the matrix-vector operations _y_ = _Ax_ and _x_ = _A^Tz_, i.e. forward and backprojections (_T_ is the transpose operator). Any input vectors _x_ and _z_ can be used, while the system matrix _A_ is computed by OMEGA. Contrary to the above system matrix extraction, this can be performed completely matrix free.

[Custom detector coordinates and/or list mode reconstruction](https://github.com/villekf/OMEGA/wiki/Custom-detector-coordinates-and-or-list-mode-reconstruction)

This document explains how to perform image reconstruction by using your own input detector coordinates, including detector coordinates obtained from list-mode data. 

[Using custom gradient-based priors](https://github.com/villekf/OMEGA/wiki/Using-custom-gradient-based-priors)

Here you can find tutorial on how to implement your own gradient-based priors with any or all of the OMEGA MAP-algorithms. Any gradient-based priors implemented in MATLAB/Octave can be input into OMEGA and also computed matrix free.

[Using non-cylindrical PET scanners](https://github.com/villekf/OMEGA/wiki/Using-non-cylindrical-PET-scanners)

This short article explains how to use non-cylindrical PET scanners or PET scanners that do not have discrete detectors (e.g. continuous detectors).

[Using Inveon PET data](https://github.com/villekf/OMEGA/wiki/Using-Inveon-PET-data)

This page explains the contents of the open PET data [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3528056.svg)](https://doi.org/10.5281/zenodo.3528056), how to reconstruct it, and also some recommendations on how to reconstruct it for best results.

[Using Inveon CT data](https://github.com/villekf/OMEGA/wiki/Using-Inveon-CT-data)

This page explains the contents of the open CT data and how to reconstruct it.

[Using Biograph PET data](https://github.com/villekf/OMEGA/wiki/Using-Biograph-PET-data)

Here you can find short instructions on how to extract measurement data from the Biograph mCT or Vision list-mode data.

[Contributing code to OMEGA](https://github.com/villekf/OMEGA/wiki/Contributing-code-to-OMEGA)

This page explains how you can contribute your own code to OMEGA.

[Contact](https://github.com/villekf/OMEGA/wiki/Getting-started#contact)

Contact information.