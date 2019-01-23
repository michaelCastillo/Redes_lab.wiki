### Próxima entrega

Para la siguiente entrega el equipo luego de analizar las ventajas y desventajas de cada modulación que se ha probado en el presente sistema ha decidido realizar una combinación de la modulación QPSK y FSK debido a que lo que necesitamos es una mayor tasa de símbolos por segundo pero sin pérdida de calidad ya que al ser nuestro canal de comunicación el medio audible tiende a ser muy ruidoso y para entregar mayor fiabilidad de datos la tasa de bits debe ser reducida lo que se traduce en una señal más larga para que los correlacionadores en el otro extremo (Receptor) no se confundan debido a lo corto de la señal portadora que identifica los símbolos. 
Por lo tanto, se ha pensado en utilizar la siguiente estructura: 

## Símbolos y portadoras
<ul> 
  <li> 00: Portadora 1: frecuencia 16 KH y fase π/2 </li>
  <li> 01: Portadora 1: frecuencia 4  KH y fase 0 </li>
  <li> 10: Portadora 1: frecuencia 16 KH y fase π/2 </li>
  <li> 11: Portadora 1: frecuencia 4 KH y fase 0 </li>
</ul>

Se ha hecho una evaluación de la estructura pensada respecto a la tasa de bits vs % de error haciendo pruebas en un array de bits aleatorio, pasando por una tasa de 1000 a 2500 símbolos por segundo que se representan en la siguiente gráfica:

Concluyéndo así la utilización de 2000 símbolos por segundo. 



