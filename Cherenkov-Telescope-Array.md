# ![](https://www.cta-observatory.org/wp-content/themes/ctao/assets/img/logo.png)

This package is created with the 
[Cherenkov Telescope Array (CTA)](https://www.cta-observatory.org/) in mind. 
The upcoming ground-based gamma-ray detection observatory will feature ~100 
telescopes in total. The atmospheric Cherenkov 
shower events that these telescopes capture only last a few billionths of a 
second, and are very faint. Consequently, photomultipliers are the optimal 
sensor for CTA cameras. However, to accommodate the three telescope designs envisaged, 
both PMTs and SiPMs are utilised in the array. A package which allows the 
flexible selection of the Probability Density Function (PDF) used in the SPE 
fitting is therefore necessary to calibrate the entire array. Additionally, in 
order to efficiently calibrate the ~100 telescopes, each with ~1000s of 
photomultiplier pixels, algorithms that are highly optimised are also 
necessary. This is easier to achieve in a structured framework built through 
the collaboration of all camera teams.