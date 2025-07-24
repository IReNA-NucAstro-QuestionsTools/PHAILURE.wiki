<details>
  <summary>Click this if your name is Andrea</summary>
  :P
</details>


## Varying the <sup>138</sup>Ba, <sup>88</sup>Sr, <sup>64</sup>Ni, and <sup>56</sup>Fe Neutron Capture Rates
Cescutti et. al. (2018) highlighted the four nuclei listed in the title as critical nuclei in their sensitivity study for the impact of s-process nucleosynthesis in AGB stars. We decided to also vary these four rates in the WinNet REACLIB parameter file to see their relative effects on the final abundances. Rather than taking all the rate parameters from a different database, we decided to just shift a<sub>0</sub>, the first parameter of the rate equation (see "Varying the ¹³C(α,n)¹⁶O Reaction Rate(s)" for this equation). Since temperature remains relatively constant for the AGB burning phases considered here, the temperature-independent, 0th order term will have the most significant impact on the change.  
### <sup>138</sup>Ba
<sup>138</sup>Ba is a neutron magic number nucleus at the high end of the main s-process path. Any significant change in the neutron capture rate could have impactful consequences to any further nucleosynthesis. And in fact, it did. The a<sub>0</sub> parameter for this reaction was doubled at first (see the lefthand panel below) and then was reduced to merely adding a quarter to the rate (from 3.24E+1 to 3.50E+1).

<img width="420" height="310" alt="sprocess_138Ba_3to6" src="https://github.com/user-attachments/assets/793a954b-2cee-4aaa-8280-d45d2e28b56c" />
<img width="420" height="310" alt="sprocess_138Ba_24to50" src="https://github.com/user-attachments/assets/a709d9ac-85f9-47df-97e3-a43c8f363df1" />

It appears that the doubling of the rate completely erased all <sup>138</sup>Ba from the final abundances, and consequently added more fuel to create more nuclei at higher masses. We still see that same trend observed in the righthand plot, but with some <sup>138</sup>Ba still present.

## Extra Movies . . .
We were curious to see what would happen if we included fission rates, neutrino interactions, and weak interactions in the simulation since these are excluded. Here is the plot showing only including the fission rates (despite the fact that this does not happen in AGB stars):


https://github.com/user-attachments/assets/e2c655af-4044-415a-add4-a8a8b6723e17

The reaction network only makes it to the N=82 shell closure and no further. Cool!
<br>
Here is the movie, including neutrino interactions.

https://github.com/user-attachments/assets/c66e2a97-a5a2-4a48-a6c7-4e289d348c55

Sean claims that there are no neutrino interactions in this, and that makes us sad. We love the neutrinos and we think they're doing their best. <3


