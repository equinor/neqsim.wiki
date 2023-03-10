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
The cubic-plus-association (CPA) equation of state combines the Soave–Redlich–Kwong equation with the association term from SAFT<ref name="Chapman1988">{{cite journal|last1=Chapman|first1=Walter G.|date=1988|title=Theory and Simulation of Associating Liquid Mixtures|journal=Doctoral Dissertation, Cornell University|language=en}}</ref><ref name="ChapmanGubbins1988">{{cite journal|last1=Chapman|first1=Walter G.|last2=Jackson|first2=G.|last3=Gubbins|first3=K.E.|date=11 July 1988|title=Phase equilibria of associating fluids: Chain molecules with multiple bonding sites|journal=Molecular Physics|language=en|volume=65|pages=1057–1079|doi=10.1080/00268978800101601}}</ref> based on Chapman's extensions and simplifications of a theory of associating molecules due to Michael Wertheim.<ref name="Wertheim1986a">{{cite journal|last1=Wertheim|first1=Michael S.|date=31 May 1985|title=Fluids with Highly Directional Attractive Forces. III. Multiple Attraction Sites|journal=J. Stat. Phys.|language=en|volume=42|issue=3–4 |pages=459–476|doi=10.1007/BF01127721 |s2cid=122840701 }}</ref> The development of the equation began in 1995 as a research project that was funded by Shell, and in 1996 an article was published which presented the CPA equation of state.<ref name=":0">{{cite journal|last1=Kontogeorgis|first1=Georgios M.|last2=Michelsen|first2=Michael L.|last3=Folas|first3=Georgios K.|last4=Derawi|first4=Samer|last5=von Solms|first5=Nicolas|last6=Stenby|first6=Erling H.|date=2006|title=Ten Years with the CPA (Cubic-Plus-Association) Equation of State. Part 1. Pure Compounds and Self-Associating Systems|journal=Industrial and Engineering Chemistry Research|volume=45|issue=14|pages=4855–4868|doi=10.1021/ie051305v}}</ref><ref>{{cite journal|last1=Kontogeorgis|first1=Georgios M.|last2=Voutsas|first2=Epaminondas C.|last3=Yakoumis|first3=Iakovos V.|last4=Tassios|first4=Dimitrios P.|date=1996|title=An Equation of State for Associating Fluids|journal=Industrial & Engineering Chemistry Research|volume=35|issue=11|pages=4310–4318|doi=10.1021/ie9600203}}</ref>

: <math>P = \frac{RT}{(V - b)} - \frac{a}{V (V + b)} + \frac{RT}{V} \rho \sum_{A} \left[ \frac{1}{X^\text{A}} - \frac{1}{2} \right] \frac{\partial X^\text{A}}{\partial \rho}</math>

In the association term <math>X^\text{A}</math> is the mole fraction of molecules not bonded at site A.

# The sCPA-SRK-EoS-statoil



