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

where
$$\alpha = \left(1 + (0.480 + 1.574\cdot\omega - 0.176\cdot\omega^2) (1-\sqrt{T_r})\right)^2$$
$$a = \frac{1}{9(\sqrt[3]{2}-1)}\cdot \frac{R^2\, {T_c}^2}{P_c} = 0.42748\cdot \frac{R^2\cdot {T_c}^2}{P_c}$$
$$b = \frac{\sqrt[3]{2}-1}{3}\cdot \frac{R\cdot T_c}{P_c} = 0.08664\cdot \frac{R\cdot T_c}{P_c}$$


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

* Mathias–Copeman term for the alpha function
* Volume correction for liquid density
* Composition and temperature dependent mixing rule 

The original α-function has been replaced by the function of Mathias–Copeman.

$$ \alpha(T_r) = \left[1 + c_1 \left(1 - \sqrt{T_r}\right) + c_2 \left(1 - \sqrt{T_r}\right)^2 + c_3 \left(1 - \sqrt{T_r}\right)^3 \right]^2. $$

Peneloux proposed a simple correction for this by introducing a volume translation

$$V_{\text{m},\text{SRK}} = V_\text{m} + c$$

where $c$ is an additional fluid component parameter that translates the molar volume slightly.

![image](https://user-images.githubusercontent.com/41290109/224239292-3a60f48d-c22b-4bae-b180-d42f00fc9a16.png)

The binary interaction parameters and mixing rules are composition dependent and temperature dependent. There is one symmetric parameter Aij , and one a-symmetric parameter, Bij

![image](https://user-images.githubusercontent.com/41290109/224240179-12304509-0d05-45df-9581-e47b2c6a3325.png)


## Parameters in the sCPA-SRK-EoS-statoil


* Mathias Copeman Parameters

To improve vapour pressure predictions for TEG, the folloing C1, C2 and C3 have been used.

C1: 0.903477158616734

C2: 1.514853438

C3: -1.86430399826


* Volume correction parameters
![image](https://user-images.githubusercontent.com/41290109/224241266-c7ff6bf0-88e1-48a5-9a92-a73a00a0fc8b.png)

![image](https://user-images.githubusercontent.com/41290109/224241323-61480707-3882-46ba-9206-0552f04943fa.png)

For components with a given RacketZ different from 0 (some polar components), the volcorr is calculated based on the RacketZ factor based on the above formula.

* Mixing Rule parameters
![image](https://user-images.githubusercontent.com/41290109/224241453-14ffdfcd-e4eb-4d80-9c62-b5d75ca7ac15.png)

![image](https://user-images.githubusercontent.com/41290109/224241544-eecc417b-20cc-499d-b1ca-b8832d17d73a.png)


Se [Excel sheet and Access database with all parameters](https://github.com/equinor/neqsim/tree/master/docs/wiki).

















