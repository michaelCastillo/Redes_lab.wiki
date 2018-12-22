<h2> Explicación de funcionamiento </h2>

<h3> Funcionamiento</h3>
<p align="justify"> El proyecto consiste en un programa escrito en el lenguaje Python en su versión 3.6.7 en el cual hasta este punto el usuario puede grabar un audio directamente desde el micrófono o abrir un archivo a través de su nombre, cabe destacar que el archivo debe estar en formato .wav. </p>

<p align="justify"> Entonces, el usuario a través de la GUI la cual es simple e intuitiva muestra un gráfico de la señal en tres formas distintas: </p>
<ul>
  <li> Decibeles [dB] vs Tiempo [s]</li>
  <li> Tranformada de Fourier </li>
  <li> Espectrograma </li>
</ul>
<p align="justify">Además, en una ventana adicional el usuario puede ver la misma señal de audio pero con un filtro paso bajo implementado pudiendo ver los mismos gráficos, para que pueda tener la oportunidad de notar los cambios y el comportamiento de la señal con el filtro aplicado. Además, el mismo proceso se replica aplicando un filtro paso banda y paso alto</p>

<h3> Librerías utilizadas </h3> 

<li>Scipy : Manejo de señales y obtención de Transformada de Fourier.</li>
<li>Numpy : Manipulación de arreglos y cálculos numéricos.</li>
<li>Tkinter : Proporciona interfaz de usuario.</li>
<li>Matplotlib : Uso y visualización de gráficos.</li>



