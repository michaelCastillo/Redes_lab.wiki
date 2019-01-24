# Antecedentes
La modulación FSK es un método para señales digitales. Toma una señal compuesta de 0's y 1's, y utiliza dos portadoras con igual amplitud pero distinta frecuencia, las que representarán los 0's y 1's de la señal.

# Modulación
Cabe destacar que se debió utilizar threads, para dividir la señal y escribir los resultados en archivos separados, debido a que al transformar una señal a binario, el tamaño total de los datos es muy grande.

Se utiliza la función FSK(signal, fs, bitRate, threads, title), en donde signal representa la señal de 0's y 1's, fs es la frecuencia de muestreo, bitRate es la cantidad de bits por segundo que se escribirán, threads es la cantidad de threads que se utilizaran, y title sirve para la generación de gráfocos.

Esta función crea dos señales portadoras, la primera con una frecuencia de 15000 [Hz] (representando los 1's), y la segunda con una frecuecia de 2000 [Hz] (representando los 0's). Dado esto, se procede a dividir la señal, enviando trozos de esta a cada una de los threads, en donde cada uno recorre la señal, identificando si el bit actual es un 0 o un 1, para agregar la portadora correspondiente a la señal de salida. Una vez recorrido todo el trozo de de señal, se procede a escribirla en el archivo de salida.

A continuación, se presenta un gráfico de las portadoras:

![](https://github.com/michaelCastillo/Redes_lab/blob/master/FSK.jpeg)

# Demodulación
Para el caso de la demodulación, se utilizan los correlacionadores, los cuales detectan las señales portadoras, pudiendo devolver nuevamente la señal a los 0's y 1's, para finalmente transformar esos datos a la señal original.

A continuación, se presenta un gráfico de las correlacionadoras:

![](https://github.com/michaelCastillo/Redes_lab/blob/master/Corr.jpeg)

En donde se aprecia que cada pico de la primera correlacionadora indica que se detecta un bit 1, mientras que la 2da correlacionadora detecta los bit 0's.
