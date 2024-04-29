6. Todo repositorio de Github viene con una seccion para documentacion, llamada "wiki". La wiki puede ser utilizada para compartir contenido sobre tu proyecto, por ejemplo: como utilizarlo, como se diseñó, etc. un archivo README es una descripción rapida sobre el proyecto, en cambio la wiki se puede usar para ofrecer documentación adicional.
7. La diferencia entre memoria estática y dinámica es que la memoria estática una vez que se declara en el programa, no puede cambiar su tamaño, el lugar en el que esta posicionado en la memoria, ni puede ser liberada. En cambio, la memoria dinámica se puede modificar o liberar durante la ejecución del programa.
Memoria estática:
- Esta almacenada en el stack.
- Se reserva y libera de forma automática.
- No se puede modificar ni liberar una vez reservada.
Memoria dinámica:
- Esta almacenada en el heap.
- Se reserva y libera de forma manual.
- Se puede modificar o liberar en la ejecución del programa.
La memoria estática puede servir para variables que se van a usar a lo largo de todo el programa ya que no podran ser liberadas una vez reservadas, tambien se puede usar para arreglos cuando sabemos la cantidad de elementos que tendran estos. En cambio la memoria dinámica se usa por lo general para arreglos o matrices dinámicas que no sabemos bien la cantidad de elementos que tendran.