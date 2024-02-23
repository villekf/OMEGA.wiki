Full list of features for OMEGA v2

## MATLAB/GNU Octave

* Supports any data that uses ray-tracing
  * Only the source and detector coordinates need to be imported
* Optimized for PET, SPECT and (CB)CT data
* Load GATE ASCII, ROOT or LMF data for cylindrical/ECAT PET systems
* Load Inveon PET list-mode data
* Load Siemens Biograph mCT and Vision list-mode data
  * Supports both binned 32-bit list-mode data as well as 64-bit
  * Supports also .ptd-files
* Automatically convert any of the above PET data into sinograms
* Load GATE CT or SPECT projections images
* Export trues, prompts, randoms and scatter sinograms
  * Rayleigh or Compton scatter in the detector and/or phantom can be separately selected
* Construct dynamic sinograms
* Obtain a ground truth image from GATE ROOT, ASCII or LMF data