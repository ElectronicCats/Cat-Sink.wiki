
# ¿Porque al cambiar los perfiles de voltaje o corriente de CatSink no se ven afectados sin mostrar el indicador de error?

Deberás de revisar que el cargador a utilizar cuente con un protocolo PD (Power Delivery), muchos cargadores tipo C, no manejan este estándar, aunque en su etiqueta maneje diferentes perfiles de voltaje y corriente. 

# Se enciende el indicador de error constantemente
Debes de comprobar que la potencia del cargador sea capaz de suministrar el voltaje o corriente de salida que se selecciona, de otra manera CatSink no será capaz de suministrar el perfil seleccionado. 
