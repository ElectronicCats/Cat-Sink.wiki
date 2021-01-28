[[/assets/CatSink.jpg]]

En la foto anterior se pueden observar dos switch de 4 posiciones:
El primer switch selecciona la cantidad de corriente que se busca proporcionar (1 a 5 amperes).
El segundo switch selecciona la cantidad de voltaje de salida (5, 9, 12 y 20 volts).

Estos valores dependen del cargador que se utilice al conectarlo al puerto USB. 

En los siguientes 2 ejemplos se muestran dos tipos de cargadores: uno de 30 Watts y otro de 100 Watts. 

# Ejemplo 1

Si se utiliza el cargador de la  imagen anterior la tarjeta CatSink solo podrá proporcionar las siguientes salidas:
[[/assets/Tabla1.png]]
## Caso 1:
[[/assets/Ejemplo1_CatSink.jpg]]

En la imagen anterior se muestra la selección de 5 volts a 3 amperes.

Como el cargador PD proporciona hasta 20 Watts se puede manejar una salida de voltaje de hasta 3 amperes sin tener ningún fallo. 

## Caso 2 Led Fault encendido:
[[/assets/Fallo_catsink.jpg]]

Esto sucede al seleccionar algún perfil no válido para el cargado PD.


El cargador no puede proporcionar una salida de 5 volts a 5 amperes .

Esto sucede por la cantidad de corriente que puede suministrar, que está limitada por la potencia del cargador.

_Potencia= Voltaje x Corriente_

Cuando se genera alguna de estas inconsistencias la tarjeta entra en modo de fallo, encendiendo el indicador, señalando que debe cambiar el voltaje o corriente de salida. 

# Ejemplo 2
Como se muestra en la tabla anterior con un cargador de 30 watts es posible utilizar todos los perfiles de DapCat, brindando un máximo de 5 amperes de salida para 5 volts. 
[[/assets/Tabla2.png]]
## Caso 1:
[[/assets/Salida_maxima.jpg]]

En la imagen anterior se muestra una salida de voltaje de 15 volts, este perfil no existe directamente en CatSink, sin embargo el cargador PD si lo proporciona. Al seleccionar un voltaje de 20 volts a 2 amperes el cargador no puede proporcionar la alimentación necesaria y CatSink ajusta la salida a los 15 volts a 2 amperes que sí puede proporcionar el cargador PD.

[[/assets/Ejemplo2_CatSink.jpg]]
En la imagen anterior se muestra una salida de 20 volts a 1 ampere, salida máxima que puede proporcionar el cargador PD.

# ## Ejemplo de carga

En la siguiente imagen se muestra la alimentación de 3 servomotores a 5 volts y consumiendo un total de 2.2 Amperes, alimentado por un cargador PD de 30 watts utilizando una tarjeta CatSink para regular la alimentación y una tarjeta Bast Pro Mini M0 para el control de las señales PWM.  

[[/assets/Carga_CatSink.jpg]]



