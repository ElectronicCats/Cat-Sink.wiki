[[/assets/CatSink.jpg]]

In the previous picture, you can observe two 4-position switches:
The first switch selects the amount of current you want to provide (1 to 5 amperes).
The second switch selects the output voltage (5, 9, 12, and 20 volts).

These values depend on the charger you use when connecting it to the USB port.

In the following two examples, we show two types of chargers: one with 30 Watts and another with 100 Watts.

# Example 1

If you use the charger from the previous image, the CatSink board can only provide the following outputs:
[[/assets/Tabla1.png]]
## Case 1:
[[/assets/Ejemplo1_CatSink.jpg]]

In the image above, you can see the selection of 5 volts at 3 amperes.

Since the PD charger provides up to 20 Watts, you can handle an output voltage of up to 3 amperes without any issues.

## Case 2 LED Fault on:
[[/assets/Fallo_catsink.jpg]]

This happens when you select an invalid profile for the PD charger.

The charger can't provide an output of 5 volts at 5 amperes.

This is due to the amount of current it can supply, which is limited by the charger's power.

_Power= Voltage x Current_

When any of these inconsistencies occur, the board goes into a fault mode, turning on the indicator, signaling that you need to change the output voltage or current.

# Example 2
As shown in the table above, with a 30-watt charger, you can use all the DapCat profiles, providing a maximum of 5 amperes of output at 5 volts.
[[/assets/Tabla2.png]]
## Case 1:
[[/assets/Salida_maxima.jpg]]

In the image above, you can see an output voltage of 15 volts. This profile doesn't exist directly in CatSink, but the PD charger provides it. By selecting a voltage of 20 volts at 2 amperes, the charger can't provide the necessary power, so CatSink adjusts the output to 15 volts at 2 amperes, which the PD charger can provide.

[[/assets/Ejemplo2_CatSink.jpg]]
In the image above, you can see an output of 20 volts at 1 ampere, the maximum output the PD charger can provide.

# Charging Example

The following image shows the powering of 3 servomotors at 5 volts, consuming a total of 2.2 Amperes, powered by a 30-watt PD charger using a CatSink board to regulate the power and a Bast Pro Mini M0 board for PWM signal control.

[[/assets/Carga_CatSink.jpg]]



