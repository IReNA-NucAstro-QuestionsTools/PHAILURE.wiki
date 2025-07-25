<details>
  <summary>Click this if your name is Andrea</summary>
  :P
</details>


## Varying the <sup>138</sup>Ba, <sup>88</sup>Sr, <sup>64</sup>Ni, and <sup>56</sup>Fe Neutron Capture Rates
Cescutti et. al. (2018) highlighted the four nuclei listed in the title as critical nuclei in their sensitivity study for the impact of _s_-process nucleosynthesis in AGB stars. We decided to also vary these four rates in the WinNet REACLIB parameter file to see their relative effects on the final abundances. Rather than taking all the rate parameters from a different database, we decided to just shift a<sub>0</sub>, the first parameter of the rate equation (see "Varying the ¹³C(α,n)¹⁶O Reaction Rate(s)" for this equation). Since temperature remains relatively constant for the AGB burning phases considered here, the temperature-independent, 0th order term will have the most significant impact on the change.  
### <sup>138</sup>Ba
<sup>138</sup>Ba is a neutron magic number nucleus at the high end of the main _s_ process path. Any significant change in the neutron capture rate could have impactful consequences to any further nucleosynthesis. And in fact, it did. The a<sub>0</sub> parameter for this reaction was doubled at first (see the lefthand panel below) and then was reduced to merely adding a quarter to the rate (from 3.24E+1 to 3.50E+1).

<img width="420" height="310" alt="sprocess_138Ba_3to6" src="https://github.com/user-attachments/assets/793a954b-2cee-4aaa-8280-d45d2e28b56c" />
<img width="420" height="310" alt="sprocess_138Ba_24to50" src="https://github.com/user-attachments/assets/a709d9ac-85f9-47df-97e3-a43c8f363df1" />

It appears that the doubling of the rate completely erased all <sup>138</sup>Ba from the final abundances, and consequently added more fuel to create more nuclei at higher masses. We still see that same trend observed in the righthand plot, but with some <sup>138</sup>Ba still present.

### <sup>88</sup>Sr
<sup>88</sup>Sr is another neutron magic number nucleus, on the N=50 shell closure, which is where a lot of the _s_-process bottlenecks and branching points occur. We suspect that changing this rate will also impact further heavy element nucleosynthesis. The a<sub>0</sub> parameter for this neutron capture reaction was increased from 1.488E+1 to 1.75E+1 and the results are shown below. Surprisingly, the rate change did not greatly enhance the production of heavier-mass nuclei. However, given that <sup>88</sup>Sr is the last in its chain of stable isotopes, and part of the N=50 shell closure, varying its rate by a small factor should not greatly change the overall abundances and pathway through the N=50 bottleneck.

<img width="420" height="310" alt="sprocess_88Sr" src="https://github.com/user-attachments/assets/54b9022c-3fd0-4b1f-8b28-40af60b5108f" />

### <sup>56</sup>Fe and <sup>64</sup>Ni
Cescutti et. al. (2018) highlighted these two nuclei as important to the overall abundance patterns they observed. The resulting graphs for increasing the neutron capture reaction rates are shown below, <sup>56</sup>Fe first followed by <sup>64</sup>Ni.

<img width="420" height="310" alt="sprocess_56Fe" src="https://github.com/user-attachments/assets/37e3ec3f-ce49-404a-9616-31f5b5356c2d" />

The <sup>56</sup>Fe a<sub>0</sub> parameter was changed from 3.58E+1 to 3.85E+1. We can see that this change greatly impacts the abundance pattern both immediately following and then further up in mass as well. We believe this makes sense because <sup>56</sup>Fe is a seed nucleus for the _s_-process; when its rate is increased and it is burned more quickly, so are the isotopes that most closely follow it up the chain. The bottleneck reactions around the first peak act as a guardian for the remaining nucleosynthesis, and the abundances have a chance to build back to the amount that they were before the <sup>56</sup>Fe neutron capture rate was changed (in orange). Then, the heavy isotope abundances are also less by comparison due to the lack of fuel by that point in the burning cycle.

<img width="420" height="310" alt="sprocess_64Ni" src="https://github.com/user-attachments/assets/0c0dd91a-c039-4b79-a5a2-2df09ac4b098" />

<sup>64</sup>Ni is an r-only isotope at the end of its isotopic chain. So changing its rate, we hypothesized, should have minimal effect on the propagation. And it appears that that is true; however, then, we are unsure why the Cescutti et. al. (2018) paper highlighted this reaction as important for the _s_ process. A mystery to dive into later...


## Extra Movies . . .
We were curious to see what would happen if we included fission rates, neutrino interactions, and weak interactions in the simulation since these are excluded. Here is the plot showing only including the fission rates (despite the fact that this does not happen in AGB stars):


https://github.com/user-attachments/assets/e2c655af-4044-415a-add4-a8a8b6723e17

The reaction network only makes it to the N=82 shell closure and no further. Cool!
<br>
Here is the movie, including neutrino interactions. We also recognize that the neutrino interactions file in WinNet is formulated for _r_ process nucleosynthesis, and any neutrinos within an AGB star would definitely not ever see the outside of the star, but it was fun to try...

https://github.com/user-attachments/assets/c66e2a97-a5a2-4a48-a6c7-4e289d348c55

Sean claims that there are no neutrino interactions in this, and that makes us sad. We love the neutrinos and we think they're doing their best. <3


