Preliminary TOF support has been added to OMEGA. Both GATE simulated data and measured data can be used. Below you'll first find information on how to enable TOF in GATE data and then how to use measured GATE data.

## TOF properties

The following parameters can and need to be set to use TOF data:

`options.TOF_bins` this variable determines both the number of TOF bins and also whether TOF data is used at all. Setting it to 1 will disable the use of TOF data, however, it will not convert TOF data into non-TOF data (for that see `options.TOF_bins_used` below). This value needs to correspond to the number of TOF bins you have (or want to have when using GATE data).

`options.TOF_width` this is the width of each TOF time bin (in seconds). Currently each bin needs to have identical lengths.

`options.TOF_offset` this value specifies possible offset in the TOF data (in seconds). What this means is that if your TOF bins are not centered in zero (center of FOV) you can specify the offset here. Offset is applied to Biograph mCT and Vision data obtained from the scanner.

`options.TOF_noise_FWHM` This parameter has two properties. The first one applies to any TOF data that is saved by OMEGA (GATE, Inveon/Biograph list-mode), the second only to GATE data. The first use of this parameter is in naming purposes as this value is included in the filename. If you use Biograph data it is recommended to set this to the actual time resolution of the scanner although it is not necessary. This variable is ignored if you manually load the measurement data. The second use of this variable is to add temporal noise to the GATE data with the specified full width at half maximum (FWHM, in seconds). For more information on creating GATE TOF data see the next section.

## Enabling TOF in GATE data

TOF in GATE data can either be included directly in GATE by setting the [temporal resolution module](https://opengate.readthedocs.io/en/latest/digitizer_and_detector_modeling.html#time-resolution) or by simply adding the preferred temporal noise in OMEGA. In the first case, you will only be able to use the one temporal resolution that you set in GATE, but in the latter case you will be able to choose any temporal resolution and use the same data to create different TOF data sets each with different temporal resolution. 

If you are using TOF data with the temporal resolution module, you should set `options.TOF_noise_FWHM = 0` such that no additional noise is included.