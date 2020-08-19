# What are Single Photoelectron spectra?

Devices such as Photomultiplier Tubes (PMTs) and Silicon Photomultipliers 
(SiPMs) are capable of high resolution photon-counting by amplifying the charge 
produced by individual incident photons. In addition to the Poisson 
fluctuations that are naturally present in such a photon-counting exercise, 
the photomultiplier imposes its own response function on the resulting 
amplified charge, which may change depending on the configuration of the 
instrument. Therefore, a technique is required in order to reconstruct back 
from the measured amplified signal to the initial amount of photoelectrons 
(photons which interacted with the photocathode/silicon substrate, i.e. 
converted into a corresponding electron).

A common technique employed in the calibration of photomultipliers is to 
collect events at a very low illumination where only singular photons are 
incident on the photomultiplier at any one time (enough time between events so 
that they can be distinguished, as determined by the timing resolution of the 
equipment). The resulting distribution of these measured charges will feature 
peaks corresponding to the number of photoelectrons generated in each event 
(see figure below). This is known as the Single Photoelectron (SPE) spectra.

TODO: figure

In a simplified description - The height of each peak is Poisson distributed - 
with the Poisson average (λ) corresponding to the average illumination 
(photoelectrons/event). Each of these peaks are Gaussian distributed, 
where the width is determined by the resolution of the multiplication. 
From this charge distribution it is therefore possible to extract what measured 
charge corresponds to 1 photoelectron.