# The CPA-EoS

An example of using the the CPA-EoS from NeqSim is given in the following python script:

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

# The CPAs-SRK-EoS-statoil


<body>
<!--StartFragment-->

CPAs-SRK-EOS-statoil
--


<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>




