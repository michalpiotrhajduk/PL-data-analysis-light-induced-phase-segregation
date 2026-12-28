PL data analysis: light-induced phase segregation

This repository contains a Python script used for processing and analysing photoluminescence spectra during my BEng thesis, titled "The impact of gas-phase halogen sorption on the properties of semiconducting perovskite materials", supervised by Dr. Krzysztof Gałkowski. 

The initial version of the code was written by Dr. Krzysztof Gałkowski and subsequently extended and adapted by me for the needs of this thesis. The script is written in Python and requires two external libraries (pandas and numpy) to be installed.

Below is an overview of the data-processing workflow (the original purpose of the description was to be published in the thesis) along with a brief description of the generated output files.

Data processing

The data obtained from each measurement series using the spectrometer consisted of a file with the reference spectrum, measured in darkness before the start of the series, and a file containing a series of spectra assigned to the time elapsed since the start of the measurement series. Before running the analysis program, it was necessary to define the spectral ranges in which the laser light, the sample photoluminescence, and two background regions were recorded. The background regions are located on the short- and long-wavelength sides of the laser and sample emission. The program began by loading the pair of files and then subtracting the dark reference background. This was intended to eliminate the influence of instrument noise. Next, to cancel the effect of baseline drift, a separate background was determined for each spectrum by averaging the counts from two background regions located at the extreme ends of the spectrum. The resulting value was subtracted from the counts across the entire spectral range.
Next, the total luminescence intensity was determined by summing the spectrometer counts in the spectral range corresponding to the emission of the studied sample. This parameter was denoted PL_c and calculated according to the formula below:

    PL_c = sum_i I_i
    
where I_i is the number of counts recorded by the spectrometer for a given wavelength λ_i. An analogous procedure was also carried out for the range in which the laser light was partially recorded despite the dichroic filter. This was intended to monitor the stability of the light source during long measurements. An alternative way of determining the total luminescence intensity would have been to fit the spectra with functions and calculate their integrals. This method was rejected because of concerns about the low quality of fits performed automatically, given the complicated evolution of the spectra during phase segregation. This procedure would also have been more computationally demanding.
The weighted mean wavelength of light in the range in which the sample photoluminescence is recorded was also calculated. The weights were the counts assigned to given wavelengths. Determining this parameter was intended to enable analysis of the spectrum evolution during measurements lasting many hours. The operation is expressed by the formula below:

    λ_sw = sum_i (I_i * λ_i) / sum_i I_i

where λ_sw denotes the weighted mean emission wavelength, and I_i is the photoluminescence intensity assigned to wavelength λ_i. This procedure was also carried out for the spectral range in which the laser light is recorded. In addition, the full width at half maximum (FWHM) of the spectrum was determined. The algorithm searched for the maximum intensity in the analyzed spectrum. It then looked for the wavelengths on both sides of the peak at which the intensity equaled half of that maximum. The difference between these wavelengths was the FWHM. This parameter served as a measure of the homogeneity of the material: a high value could indicate simultaneous emission from two phases.
The program also calculated symmetric time derivatives of λ_sw and PL_c, intended for an in-depth analysis of the kinetics of phase segregation. The following formula was used:

    dλ_sw,i / dt = (λ_sw,i+1 - λ_sw,i-1) / (t_i+1 - t_i-1)

where λ_sw,i-1 and λ_sw,i+1 are the values of λ_sw obtained from the measurements taken before and after the measurement that gave λ_sw,i. The derivative of PL_c was calculated using an analogous formula. The output file also stored the mean background intensity on the short-wavelength side, on the long-wavelength side, and their arithmetic mean. The purpose was to make it easier to identify possible recording of light from outside the setup, or baseline drift.
Groups of measurements taken in the dark phases (measurements were performed during light phases - illumination of samples; and dark phases - recovery of samples in the dark, illumination only during infrequent measurements) were averaged because of rapid changes of λ_sw and PL_c within them, which reduced the readability of the plots.

Output file

The Results file consists of the following eleven columns:
1. Time
2. PL_c
3. λ_sw
4. Laser light total intensity
5. Weighted mean wavelength of laser light
6. FWHM
7. Time derivative of PL_c
8. Time derivative of λ_sw
9. Mean background intensity - short-wavelength side
10. Mean background intensity - long-wavelength side
11. Mean background intensity - arithmetic mean of both sides

