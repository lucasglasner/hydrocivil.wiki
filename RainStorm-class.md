
## Basics
Hydrology starts where a raindrop or snowflake touches the ground, for that to even happen we need some meteorology.

So, the first page of the wiki is focused on the RainStorm class and all the related functions that can be used to build weather scenarios. These tools will allow the user to create synthetic storms that will be fundamental for computing flood hydrographs. 


***

The RainStorm class is used for the construction of spatio-temporal rainfall distributions. The class can be used to build rainstorms that follow any of scipy theoretical distributions (e.g 'norm', 'skewnorm', 'gamma', etc) or the empirical rain distributions of the SCS type I, IA, II, III and the Chilean synthetic hyetographs of (Espildora and Echavarría 1979), (Benitez and Verni 1985) and (Varas 1985). 

Based on the README example, lets first create a simple example using SCS standards. Imagine that we want evaluate the height of a bridge for the 100-yr flood. From hystorical records it is known that the 100-yr precipitation accumulates a total of 125 mm in 24 hours. Lets say we want to distribute that rainfall in a 24-hr SCS type I storm, with pulses every half an hour. Using the RainStorm class we can do:

```python
storm = RainStorm('SCS_I24')
storm = storm.compute(timestep=0.5, duration=24, rainfall=125)
```

so now the class is working with the dimensionless SCS type I hyetograph under the hood and the related time series of the storm rainfall. To access the computed time series we can extract the inner xarray-DataArray simply by: 

```python
pr = storm.pr
``` 

Now, lets say that we want to create our own rainfall distribution because we are in a climate where the SCS hyetographs doesnt work. For example, in midlatitudes is common to have cold frontal precipitation where the maximum intensity is in the beginning of the storm and progressively diminishes with time. We can model that behaviour using the gamma distribution and tuning the parameters to our own desire. The following code will do the trick: 

```python
storm = RainStorm('gamma', loc=0.1, shape=0.1, a=1.5)
storm = storm.compute(timestep=0.5, duration=24, rainfall=125)
storm.pr.plot()
```

Now, lets say that we want to evaluate the unfavorable condition where the peak rainfall is in the last part of the storm... In that case we can just flip our previous gamma-type storm and put the peak intensity in the end of the time series with: 

```python
storm = RainStorm('gamma', loc=0.1, shape=0.1, a=1.5, flip=True)
storm = storm.compute(timestep=0.5, duration=24, rainfall=125)
storm.pr.plot()
```


