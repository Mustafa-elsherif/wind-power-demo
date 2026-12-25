# How much will this wind turbine make in half an hour?

**[Open the page](https://mustafa-elsherif.github.io/wind-power-demo/)**

Give it the last three hours of a turbine's power and wind, and it says how many kilowatts to expect thirty minutes from now. If the turbine has just come back after a stop, it knows to trust only part of what came before.

The model is a set of boosted trees written from scratch, exported to [`model.json`](model.json) and run by the page itself. Nothing you type is sent anywhere. Three examples from the test months are one press away.

## How good is it?

On turbines of the Kelmarsh wind farm in England, in months that the model never saw:

| | Mean error |
|---|---:|
| Assume that nothing changes | 145.5 kW |
| This kind of model, all rows | 145.7 kW |
| Assume that nothing changes, after a restart | 124.3 kW |
| This kind of model, after a restart | 121.9 kW |

Each turbine can make 2,050 kW. Half an hour ahead, "nothing changes" is hard to beat, and the gain is small. The study, its data and all its tests are in **[wind-power-forecasting](https://github.com/Mustafa-elsherif/wind-power-forecasting)**, by Ahmed Alham Mahmoud, Mustafa Nabil, Mohamed Osama Emara and Omar Ahmed Wafik.

## Run it yourself

```sh
python -m http.server 8000      # then open http://localhost:8000
```

Data: [Kelmarsh wind farm](https://zenodo.org/records/16807551), Cubico Sustainable Investments, CC BY 4.0.
