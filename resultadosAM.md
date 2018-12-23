## Pruebas
Para las siguientes pruebas, se utilizan los archivos de ejemplo entregados por la coordinación. En este caso, analizaremos dos archivos, ook.wav y handel.wav.

### Ook

Primero, se grafíca la amplitud respecto al tiempo, y la transformada de Fourier de la señal.
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/ookAM1.png)


Luego, se grafíca la señal portadora. En este caso, un coseno con frecuencia de 10.000 Hz
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/ookAM2.png)


Después se grafíca la señal modulada en la portadora.
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/ookAM3.png)


Finalmente, se grafíca la demodulación de la señal.
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/ookAM4.png)

### Handel


Primero, se grafíca la amplitud respecto al tiempo, y la transformada de Fourier de la señal.
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/handelAM1.png)


Luego, se grafíca la señal portadora. En este caso, un coseno con frecuencia de 15.000 Hz
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/handelAM2.png)


Después se grafíca la señal modulada en la portadora.
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/handelAM3.png)


Finalmente, se grafíca la demodulación de la señal.
![](https://github.com/michaelCastillo/Redes_lab/blob/feature/fmTest/plots/handelAM4.png)

## Análisis de los resultados
Al realizar la modulación de las señales, se aprecia la transformada de Fourier (pasandola a convolución) proyecta la señal original duplicandola y centrandola en la señal portadora. Además, en el caso del audio handel.wav, se aprecia que se debe interpolar la señal, debido a que es más larga que la portadora. Finalmente destacar que la modulación es todo un éxito, y si se compara tanto en el gráfico de amplitud vs tiempo como en el de la transformada de Fourier con los gráficos de la señal original, se aprecia claramente una similitud entre ellos.