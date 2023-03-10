# The CPA-EoS

An example of using the the CPA-EoS from NeqSim is given in the following python script. The default CPA-EoS will be the version from Statoil.

```
import neqsim
from neqsim.thermo.thermoTools import fluid, TPflash
from neqsim.thermo import dataFrame

system = fluid('cpa')
system.addComponent('methane', 0.5, 'mol/sec')
system.addComponent('water', 0.5, 'mol/sec')
system.setMixingRule(10) # Composition dependent and temperature dependent mixing rule
system.setPressure(10.0, 'bara')
system.setTemperature(25.0, 'C')

TPflash(system)

dataFrame(system)
```

A dataframe with the results of the calculations will be displayed.

![image](https://user-images.githubusercontent.com/41290109/224233470-2a056069-0dc8-4ca5-bf86-d5ef4219964a.png)

# The sCPA-SRK-EoS
The cubic-plus-association (CPA) equation of state combines the Soave–Redlich–Kwong equation with the association term from SAFT based on Chapman's extensions and simplifications of a theory of associating molecules due to Michael Wertheim. The development of the equation began in 1995 as a research project that was funded by Shell, and in 1996 an article was published which presented the CPA equation of state.

$$ P = \frac{RT}{(V - b)} - \frac{a}{V (V + b)} + \frac{RT}{V} \rho \sum_{A} \left[ \frac{1}{X^\text{A}} - \frac{1}{2} \right] \frac{\partial X^\text{A}}{\partial \rho} $$

![image](https://user-images.githubusercontent.com/41290109/224234888-b6bbbd8a-2148-4e62-a465-382f358ae233.png)

where V is the molar volume, XAi is the fraction of A-sites of molecule i that are not bonded with other active sites, and xi is the mole fraction of component i. The letters i and j are used to index the molecules, whereas the letters A and B indicate the bonding sites on a given molecule.

The term ΔAiBj, which is the association (binding) strength between site A on molecule i and site B on molecule j is given by

![image](https://user-images.githubusercontent.com/41290109/224235250-a6991478-31cd-4991-8ac4-ef4900aa1da2.png)

where εAiBj and βAiBj are the association energy and volume of interaction between site A of molecule i and site B of molecule j, respectively, and g(Vm)ref is the contact value of the radial distribution function for the reference fluid (i.e., a fluid of hard spheres, meaning that only repulsive forces are present).

The Radial Distribution Function is given as (for the sCPA EoS)

![image](https://user-images.githubusercontent.com/41290109/224235672-6f571933-676e-413e-a083-ad904f75ecd6.png)

# The sCPA-SRK-EoS-statoil

## Parameters in the sCPA-SRK-EoS-statoil
To improve the flexibility and accuracy of the sCPA-EoS, some modifications have been done to the model:

* Mathias Copeman term for the alpha function
* Volume correction for liquid density
* Composition and temperature dependent mixing rule 

The original α-function has been replaced by the function of Mathias–Copeman:<ref>Mathias P. M., Copeman T. W., “Extension of the Peng-Robinson Equation of State to Complex Mixtures: Evaluation of the Various Forms of the Local Composition Concept”, Fluid Phase Equilib., 13, 91–108, 1983. {{ISSN|0378-3812}}, {{doi|10.1016/0378-3812(83)80084-3}}.</ref>


