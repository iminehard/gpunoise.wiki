Welcome to the gpunoise wiki!

For those of you who don't know there are an increasing number of people that "mine" various crypto currencies using GPUs from the likes of Nvidia, AMD, etc. If you have heard of this you're probably upset because you haven't been able to purchase a gaming GPU for a while. I don't know what to say about that...

Anyway, I happen to have a GPU mining farm as documented here:

https://www.reddit.com/r/gpumining/comments/7844d6/20_kw_mining_farm_now_with_pictures/

You know, because "I mine HARD". Get it?

I noticed fairly early on that cellular devices were unavailable in close proximity to this install, as mentioned on various reddit threads/comments:

https://www.reddit.com/r/gpumining/comments/8mb7so/faraday_shielding_for_rigs/

https://www.reddit.com/r/gpumining/comments/8mb7so/faraday_shielding_for_rigs/dzmfqyl/

...etc. I was curious why I didn't seem to get cell service when standing next to more than 100 Nvidia GPUs in an open air configuration, with no chassis, "grounding" etc. If you think my setup is bad you should see what some other "miners" are up to... Anyway, luckily we live in an amazing age where $20 and some internet knowledge brings you the RTL-SDR and you can figure these things out. That's what this project is about.

Survey equipment:

- Laptop (wifi and bt disabled), running Ubuntu 18.04
- E4000-based RTL-SDR tuner (we need to get to 2.2 GHz, yo)
- El-cheapo omnidirectional telescoping antenna in a fixed configuration/location (unless otherwise noted). We're trying to measure noise so I wasn't too concerned about this. I'm trying to count coins and gains, not SWR! That said I did do the insane LTE base station PPM calibrations for my hardware so these results and frequencies are at least somewhat valid...

**"Back off man, I'm a scientist"**

Let's look at results.

The first set of results comes from a different, undisclosed location with a single EVGA GTX 1060 installed in a SuperMicro server case. First run is with overclock and fan settings enabled. Second run is with [bminer](https://www.bminer.me/) mining equihash resulting in 100% GPU utilization as reported by nvidia-smi.

"Ranges" are the lazy ranges from the script in this project (as of this writing):

Range 1: 617 - 746 MHz
Range 2: 1710 - 1790 MHz
Range 3: 2110 - 2190 MHz

LTE "range 1":

![LTE range 1](https://github.com/iminehard/gpunoise/blob/master/results/1060case/uslte1-oc-1060case.png)

LTE "range 2":

![LTE range 2](https://github.com/iminehard/gpunoise/blob/master/results/1060case/uslte2-oc-1060case.png)

LTE "range 3":

![LTE range 3](https://github.com/iminehard/gpunoise/blob/master/results/1060case/uslte3-oc-1060case.png)


So, basically no difference.