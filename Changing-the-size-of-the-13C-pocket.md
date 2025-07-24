## Why change the pocket size?
The size of the pocket (or the abundance of <sup>13</sup>C) determines the amount of the neutron-producing reaction in contact with other reaction seed components. While changing the pocket size should not change the reaction pathway or the reaction rate substantially, it should change the abundances of s-process nuclei throughout the network. We are varying the pocket size as a method to determine how sensitive the final abundances are to these changes. 

## Starting Simulation

Running the Example_AGB_cescutti.par parameter file gives the following network:

https://github.com/user-attachments/assets/5d3cb9f6-7641-4d30-bd90-429c0b608d7b


<br>

## Increasing <sup>13</sup>C Abundance
To compare, we raised the initial abundance of <sup>13</sup>C by a factor of 2 in initab_C13pocket. Mass had to be conserved in the input file, and so each abundance must sum to 1. To account for this change, we decreased the <sup>12</sup>C abundance by the same amount the <sup>13</sup>C abundance was increased. This was chosen because <sup>12</sup>C(p, γ)<sup>13</sup>N(β+)<sup>13</sup>C reaction necessitates that a higher <sup>13</sup>C abundance also correlates to a lower <sup>12</sup>C abundance. The reaction network for this change is shown below:


https://github.com/user-attachments/assets/be2938ed-a1ac-4240-8277-9580b847fedc



<br>
Similarly, increasing the <sup>13</sup>C abundance by a factor of 3 and decreasing the <sup>12</sup>C abundance by the same amount gives the following reaction network:

https://github.com/user-attachments/assets/710034df-926a-42e9-8742-5203b812bc27

<br>

The following reaction network is the same calculation, scaled by a factor of 10:

https://github.com/user-attachments/assets/db7e89cc-d727-46f5-9ebe-10faa6329426


It is easy to see that when the initial abundance of <sup>13</sup>C increases, the final abundance of high A nuclei also increases, however the reaction pathway does not substantially differ between different abundances.

<br>

## Decreasing <sup>13</sup> Abundance
Now, the same network calculation, scaled by a factor of 1/2:

https://github.com/user-attachments/assets/59ab2b36-9527-42b5-b4a1-724c141cae92


<br>

And again, the same calculation, scaled by a faction of 1/3:

https://github.com/user-attachments/assets/bc53b792-3392-4bf7-8188-578184d06ece


<br>

## Final Abundance Plot

The figure below shows the differences in abundance for a given starting abundance of <sup>13</sup>C:
<img width="3000" height="350" alt="abundances" src="https://github.com/user-attachments/assets/5256368d-3edc-4156-bd8d-667441b5336d" />
It is easy to see that changing the initial abundance of <sup>13</sup>C not only affects the final abundances of species in the reaction network, but also changes the ratios of these elements. This makes sense, as a higher <sup>13</sup>C abundance means that there will be more available neutrons to capture, which will push the abundance fraction toward higher A nuclei. Similarly, a small <sup>13</sup>C abundance means lower numbers of available neutrons, which pushes the abundance fraction toward lower A nuclei. As expected, changing the initial abundance values does not significantly affect the network reaction pathway. 
