## Resultados

Los resultados obtenidos se pueden observar de mejor manera en la siguiente tabla:

| Actividad | Programa               | Tiempo (PC) | Tiempo (Azure) |
|-----------|------------------------|-------------|----------------|
| 1.3       | Hello                  | 0.2120      | 0.04033        |
| 1.4, 1.5  | Integrall              | 0.0140      | 0.0036         |
| 1.5       | Euler(Disco Duro)      | 4.1230      | 6.0906         |
| 1.5       | Euler (RAM)            | 1.0750      | 0.3044         |
| 2.1       | Flip Image             | 8.7680      | 0.0536         |
| 2.2       | Blurring (No Parallel) | 3.3230      | 3.9045         |
| 2.2       | Blurring (Parallel)    | 1.1710      | 3.8942         |

## Conclusiones

Podemos observar que contrario a lo pensado (que la PC siempre tenga mejores tiempos, al tener mejores características) la VM resulta obtener mejores resultados en algunos programas, sin embargo la diferencia no llega a ser mucha, esto se puede deber a que la VM no está ejecutando un entorno gráfico, con lo cual se consumen menos recursos, además debemos tomar en cuenta que la VM ejecuta Linux y eso también puede influir en el rendimiento. También me gustaría resaltar que en el programa de blurring, la VM no denota diferencia entre ejecutar el programa en paralelo o secuencial, cosa que sí se nota en la PC, esto se debe seguramente a que la VM únicamente tiene un núcleo con lo cual no tiene caso paralelizar los programas, ya que siempre se usará únicamente un núcleo 

Respecto a la configuración de la VM en Azure, es una configuración que no resulta demasiada complicada, pero que se necesita saber cómo realizarse de manera correcta, considero que quizá es un poco más complicado que en otras plataformas como Google Cloud, ya que esta necesita ir configurando cada uno de los componentes, también me gustaría decir que me ayudó ya contar con una cuenta en Azure, que al ser educativa me proporcionó algunos créditos para gastar, ya que de otra manera, hubiera tenido que agregar una tarjeta con el riesgo de que me cobren. Por último, la razón por la que se decidió el uso de Azure, es que es una plataforma con la que ya tenía algo de experiencia, aunque aun así tuve aprender algunas cosas, como la forma de subir archivos
