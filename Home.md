The crowning achievement of this code is that it can take a stellar density profile 
(which I have since lost) as input and evolve it with an initial pressure distribution.

To simulate an explosion, very high pressure was initialized in the innermost cell (0 pressure elsewhere)
and allowed to evolve at t=0. This caused a shockwave to be created which disturbed the
"star" from the inside outwards. The velocity of this shock front is shown in the bottom plot
of the image below, while the initial density distribution is shown in the plot above. Here we see
that as the gradient of the density steepens, the shock positively accelerates, which is in accordance with what is expected:

![](https://s14.postimg.org/w96kf5ukx/Screen_Shot_2016_09_05_at_5_55_33_PM.png)
