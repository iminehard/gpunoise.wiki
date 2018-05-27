Welcome to the gpunoise wiki!

As documented on various reddit threads/comments:

https://www.reddit.com/r/gpumining/comments/8mb7so/faraday_shielding_for_rigs/

https://www.reddit.com/r/gpumining/comments/8mb7so/faraday_shielding_for_rigs/dzmfqyl/

...etc. I was curious why I didn't seem to get cell service when standing next to more than 100 Nvidia GPUs. Luckily we live in an amazing age where $20 and some internet knowledge brings you the RTL-SDR and you can figure these things out. That's what this project is about.

Let's look at results.

The first set of results comes from an EVGA GTX 1060 installed in a SuperMicro server case. First run is with overclock and fan settings enabled. Second run is with bminer mining equihash resulting in 100% GPU utilization as reported by nvidia-smi.

LTE "range 1":

![LTE range 1](https://github.com/iminehard/gpunoise/blob/master/results/1060case/uslte1-oc-1060case.png)

LTE "range 2":

![LTE range 2](https://github.com/iminehard/gpunoise/blob/master/results/1060case/uslte2-oc-1060case.png)

LTE "range 3":

![LTE range 3](https://github.com/iminehard/gpunoise/blob/master/results/1060case/uslte3-oc-1060case.png)


So, basically no difference.