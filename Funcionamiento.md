<h2> Explicación de funcionamiento </h2>

<h3> Funcionamiento</h3>
<p align="justify"> El proyecto consiste en un programa escrito en el lenguaje Python en su versión 3.6.7 en el cual hasta este punto el usuario puede grabar un audio directamente desde el micrófono o abrir un archivo a través de su nombre, cabe destacar que el archivo debe estar en formato .wav. </p>

<p align="justify">El usuario a través de la GUI tiene dos posibles acciones: Grabar un audio y realizar la Modulación Analógica.</p>
<ol>
  <li align="justify">Grabar audio: Se muestra una ventana solicitando el nombre con el cual quiere guardar el archivo .wav y la cantidad de segundos que se quiere grabar el audio. Una vez finalizado la grabación, el archivo queda guardado para que pueda ser escuchado posteriormente.</li>
  <li align="justify">Modulación Analógica: Es posible realizar la Modulación AM y FM. Se le solicita al usuario el nombre del archivo .wav que contiene la señal a modular y la frecuencia la cual se quiere modular. 

Lo que se observa son 5 figuras con distintos gráficos que corresponden a las dos tipos de Modulaciones, en donde se aprecian gráficos de Amplitud [dB] vs Tiempo [s] y de Amplitud [dB] vs Frecuencia [Hz], esta último correspondiente a la Transformada de Fourier, también se puede apreciar las señales resultantes luego de aplicarles la Modulación y en el caso de la Modulación Am, se visualiza el proceso inverso en gráfico (Demodulación).</p>

<p align="justify"> Entonces de esta manera el usuario puede visualizar todos los gráficos y realizar un análisis de como se comporta una señal cuando se le aplica una Modulación FM y una Modulación AM, pudiendo también apreciar la demodulación AM volviendo a la señal original. </p>


<strike> Entonces, el usuario a través de la GUI la cual es simple e intuitiva muestra un gráfico de la señal en tres formas distintas: </strike>
<ul>
  <strike><li> Decibeles [dB] vs Tiempo [s]</li></strike>
  <strike><li> Tranformada de Fourier </li></strike>
  <strike><li> Espectrograma </li></strike>
</ul>
<strike>Además, en una ventana adicional el usuario puede ver la misma señal de audio pero con un filtro paso bajo implementado pudiendo ver los mismos gráficos, para que pueda tener la oportunidad de notar los cambios y el comportamiento de la señal con el filtro aplicado. Además, el mismo proceso se replica aplicando un filtro paso banda y paso alto</strike>

<h3> Librerías utilizadas </h3> 

<li>Scipy : Manejo de señales y obtención de Transformada de Fourier.</li>
<li>Numpy : Manipulación de arreglos y cálculos numéricos.</li>
<li>Tkinter : Proporciona interfaz de usuario.</li>
<li>Matplotlib : Uso y visualización de gráficos.</li>



