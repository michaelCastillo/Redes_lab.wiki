<h1> Modulación FM </h1> 
<h2> Explicación </h2>

<h2> Funcionamiento </h2> 
<p align="justify"> La modulación FM tranforma la señal en su frecuencia de forma tal que la información que se quiere enviar desde un punto a otro a través de cierto canal está contenida en el cambio de la frecuencia de la señal resultante. </p>
<p> Específicamente el cálculo de la señal resultante se obtiene a través de la siguiente fórmula</p> 
<img src ="https://raw.githubusercontent.com/michaelCastillo/Redes_lab/master/FMformula.gif"/>
<br/>
Donde: 
<ul>
  <li>A: Amplitud de la función cosenoidal. </li>
  <li>Wc: Frecuencia de modulación.</li>
  <li>k: Constante de sensibilidad del modulador en frecuencia. </li>
  <li>f(t): Señal contenedora de la información.</li>
</ul>

<p align="justify">Entonces, el cambio que se hace como se puede apreciar en la fórmula no es esta vez en la amplitud, sino que se hace un cambio en la frecuencia de la función cosenoidal portadora. En el siguiente ejemplo se puede apreciar de mejor manera el efecto de aplicar una modulación FM a una señal.</p> <br/>
<img src="https://upload.wikimedia.org/wikipedia/commons/d/df/Frequency-modulation.png" />
<br/>
<p align="justify">Finalmente, el resultado como se puede apreciar es un cambio en la frecuencia al tener picos o bajos de la señal, en la foto se vé como cambia la frecuencia al llegar al bajo al inicio la frecuencia de la señal portadora se adapta y disminuye y en el caso contrario al llegar a un pico la frecuencia aumenta haciendo que la señal portadora se contraiga. </p>

<h2> Ventajas y desventajas </h2>
<p align="justify"> Este tipo de modulación al ser simple tanto conceptualmente como en aplicación tiene una serie de ventajas y desventajas que son expuestas en los puntos siguientes.
<h3> Ventajas </h3>
<ul> 
  <li align="justify"> Como corresponde a una modulación sencilla en donde se hace una convolución entre dos señales su implementación es simple y por lo tanto poco costosa. Además, que su modulación al estar basada en la misma idea de la modulación su implementación también es sencilla y barata. </li>
</ul>
<h3> Desventajas </h3> 
<ul>
  <li align="justify"> Al ser una aplicación sencilla esta tiende a ser afectada por el ruido del canal de comunicación más que el resto de las modulaciones, haciendo que en ocasiones se genere pérdida de información parcial o incluso completa en los casos más extremos donde el grado de ruido del canal es muy alto.
</ul>



