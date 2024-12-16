
## Introduction
Usually it is said that hydrology starts where a raindrop or snowflake touches the ground. However for that to even happen we need some meteorology. The first page of the wiki is focused on the RainStorm class and all the related functions that can be used to build weather scenarios. These tools will allow the user to create synthetic storms that will be fundamental for further calculations of flood hydrographs. 


***

## Basic 1D storm design

The RainStorm class is used for the construction of spatio-temporal rainfall distributions. It can be used to build rainstorms that follow any of scipy theoretical distributions (e.g 'norm', 'gumbel', 'gamma', etc) or the empirical rain distributions of the SCS type I, IA, II, III and the Chilean synthetic hyetographs of (Espildora and Echavarría 1979), (Benitez and Verni 1985) and (Varas 1985). 

Based on the README example, lets first create a simple example using SCS standards. Imagine that we have an ungauged basin and we want evaluate the height of a bridge for the 100-yr flood. From hystorical records of a nearby weather station it is known that the 100-yr precipitation accumulates a total of 125 mm in 24 hours. Lets say we want to distribute that rainfall in a 24-hr SCS type I storm, with pulses every half an hour. Using the RainStorm class we can do:

```python
from hydrocivil.rain import RainStorm
storm = RainStorm('SCS_I24')
storm = storm.compute(timestep=0.5, duration=24, rainfall=125)
```

so now the class is working under the hood with the dimensionless SCS type I hyetograph and the related time series of storm rainfall. To access the computed time series we can extract the inner data simply by: 

```python
pr = storm.pr
``` 

Now, lets say that we want to create our own rainfall distribution because we are in a climate where the SCS hyetographs dont apply. For example, in midlatitudes is common to have cold frontal precipitation where the maximum intensity is in the beginning of the storm and progressively diminishes with time. We can model that behaviour using the gamma distribution and tuning the parameters as we wish: 

```python
storm = RainStorm('gamma', loc=0.05, shape=0.15, a=1.5)
storm = storm.compute(timestep=0.5, duration=24, rainfall=125)
```

if we want to evaluate a different storm scenario, we can flip the distribution so the peak intensity is in the last part of the storm instead of the beginning:

```python
storm = RainStorm('gamma', loc=0.05, shape=0.15, a=1.5, flip=True)
storm = storm.compute(timestep=0.5, duration=24, rainfall=125)
```

![gamma_v1](https://github.com/lucasglasner/hydrocivil/blob/develop/image/example_gammastorms_v1.png)

***

## Infiltration methods

Continuing with the previous example, we could say that the designed storm is homogeneously distributed over a small basin. This basin has specific soil and land cover properties so the amount of water that effectively drains will be controlled by the potential and accumulated infiltration. Several methods have been proposed to solve this process (SCS abstractions, horton method, Green-Ampt, etc) but currently it is only implemented the SCS-Curve Number method.

### SCS Curve Number method

This method suggests that the ratio of the total infiltration ($F$) with the potential soil retention ($S$) is equal to the ratio of effective rainfall ($P_{e}$) against the potential runoff. For $P - I_0 \geq 0$ the method translates to:

$$ \frac{F}{S} = \frac{Pe}{P-I_0} $$

where $P$ is the total precipitation and $I_0$ the initial losses before soil saturation (waterlogging). Due to the continuity equation the relationship 
$P = P_{e} + F + I_0$ must hold, so when joining with the previous equation and solving for $P_e$ the method can be summarized in:

$$
P_e = 
\begin{cases}
\frac{(P - I_a)^2}{(P - I_a) + S} & \text{if } P \geq I_a \\
0 & \text{if } P < I_a
\end{cases} 
$$ 

The potential maximum retention $S$ in $mm$ can be computed subjectively from the relationship $S = 25.4 (\frac{1000}{CN} + 10)$, where CN (Curve Number) is a coefficient between 0 and 100 function of land cover and hydrological soil type. Additionally from empirical data (unknown source) the methods suggests that the initial losses may be computed as a function of potential soil retention with $I_0 = r\cdot S$, where $r$ is a user-defined ratio typically between 0.05 and 0.2.

The SCS method is included within the package in the following routines: 

```python
from hydrocivil.abstractions import cn_correction, SCS_MaximumRetention, SCS_EquivalentCurveNumber
from hydrocivil.abstractions import SCS_EffectiveRainfall, SCS_Abstractions
```
where `cn_correction(cn_II, amc)` computes the $CN$ correction for antecedent moisture conditions (AMC: 'normal', 'wet', 'dry'), `SCS_MaximumRetention(cn)` computes the potential maximum soil retention in $mm$, `SCS_EquivalentCurveNumber(pr, pr_eff, r=0.2)` computes the equivalent curve number from a given total and effective rain, `SCS_EffectiveRainfall(pr, cn, r=0.2)` computes the water that effectively drains as a function of precipitation and curve number, and `SCS_Abstractions` computes the total losses $F$.

As an example, with the `RainStorm` class we can compute infiltration of the designed storm using the SCS method. Following with the previous example and assuming $CN = 70$ we can compute the effective rain and losses of the design storm with:

```python
storm  = storm.infiltrate(method='SCS', cn=70, r=0.2)
pr_eff = storm.pr_eff
losses = storm.losses
```

As we can see in the following figure, the losses where computed for the events with the peak intensity in the beggining and end of the storm. In both scenarios the total rainfall is $125mm$, and the effective rainfall $32.7mm$. However in the second case the rain starts softly and the waterlogging time is much longer, the maximum rainfall intensity then happens when the soil is already saturated leading to a greater peak runoff. This type of phenomena is exactly what the package is intended for.

![gamma_v2](https://github.com/lucasglasner/hydrocivil/blob/develop/image/example_gammastorms_v2.png)


 
***

## N-dimensional storm design

Under certain circumstances it is needed to design storms taking account several variables. For example one might have multiple basins on different climatic conditions, or we can have multiple design scenarios with different return periods, we could even want to design the passage of a complete storm that takes account the spatial variability of the terrain, land cover and precipitation. In those scenarios we can use the RainStorm class exactly as in the 1D case taking advantage of the tools within the xarray package.  


