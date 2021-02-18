# Calibrate DOSXYZnrc from dose per particle to dose per MU


One needs to run a calibration simulation that mimics the linac calibration. The calibration point is set at the location of 1 cGy = 1 MU. The user needs to find the dose per particle value at that location. This value is your DOSXYZnrc calibration value. For a generic 6MV beam you might have a value around 1.34e-14 at the location of 1 cGy = 1 MU. This is the value of equation (1)

Once you have this value you should copy it to Configurations > Beam models > Treatment Head Calculation settings. From then on, whenever you use this beam energy in the future, this value will get assigned to your DOSXYZnrc "Calibration dose" value.

Dose to water can be left as 1. This is only useful if you want to convert dose to water from your dose to media calculation using a fixed mass-energy absorption ratio.

From this point on, when you import a 3ddose file into MMCTP, equation 2 is used to normalize the dose into cGy using the value from equation 1 and the number of MUs for that beam.