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

# The sCPA-SRK-EoS-statoil



