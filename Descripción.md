<hr/>
<h1> Que realiza ? </h1>
<p> El presente proyecto en la versión actual presenta las siguientes caracteristicas o funcionalidades: </p>
<ol> 
  <li> Grabar audio </li>
  <li> Reproducir audio </li>
  <li> Cálculo de transformada de Fourier </li>
  <li> Gráfica de la señal analógica del audio ingresado </li>
  <li> Gráfica transformada de fourier </li>
  <li> Espectrograma de la señal </li>
  <li> 
     Filtro de la señal:
    <ul>
      <li> Paso bajo </li>
      <li> Paso banda </li>
      <li> Paso alto </li>
    </ul>
  </li>
</ol>
<hr/>
<h1> Como lo hace ? </h1>
<p> El proyecto consiste en un programa escrito en el lenguaje Python en su versión 3.6.7 en el cual hasta este punto el usuario puede grabar un audio directamente desde el micrófono o abrir un archivo a través de su nombre, cabe destacar que el archivo debe estar en formato.wav. </p>
<p> Entonces, el usuario a través de la GUI la cual es simple e intuitiva muestra un gráfico de la señal en tres formas distintas: 
<ul>
  <li> Decibeles [dB] vs Tiempo [s]</li>
  <li> Tranformada de Fourier </li>
  <li> Espectrograma </li>
</ul>
<p> Además, en una ventana adicional el usuario puede ver la misma señal de audio pero con un filtro paso bajo implementado pudiendo ver los mismos gráficos, para que pueda tener la oportunidad de notar los cambios y el comportamiento de la señal con el filtro aplicado. Además, el mismo proceso se replica aplicando un filtro paso banda y paso alto </p> 