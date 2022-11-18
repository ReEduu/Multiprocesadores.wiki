# Proyecto Final

Para el siguiente proyecto se configuró Ubuntu en una máquina virtual de un servicio en la nube, en este caso Azure, esto con el objetivo de ejecutar las actividades en las que está involucrado fopenmp, siendo estas las actividades 1.3, 1.4, 1.5, 2.1 y 2.2, para finalmente comparar los resultados obtenidos con los del equipo personal.  
A continuación se muestran las distintas secciones:

* Configuración
* Conexión con la VM
* Actividad 1.3
* Actividad 1.4
* Actividad 1.5
* Actividad 2.1
* Actividad 2.2
* Resultados
* Conclusión

## Configuración de VM en Azure

- Entramos a portal.azure.com e iniciamos sesión

  ![](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Inicio_sesion.png)
  
- En mi caso estoy usando una cuenta educativa que me regala 100 dólares para usar

  ![Inicio de sesion_1](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Inicio_sesion_1.png)
  
- Una vez con la sesión iniciada la pantalla de inicio se ve de la siguiente manera. Seleccionamos máquinas virtuales

  ![Pantalla inicio](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/pantalla_inicio.png)

- Nos dirigirá a la siguiente página 

  ![Pantalla inicio](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/vm_inicio.png)
  
- Seleccionamos crear --> Máquina virtual de Azure

  ![Pantalla Crear](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/vm_crear.png)
  
- Lo que sigue es configurar varios parámetros de la máquina virtual, como por ejemplo la región

  ![Conf_1](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/conf_1.png)

- Seleccionamos un sistema operativo basado en Linux en este caso Ubuntu Server

  ![Ubuntu](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Ubuntu_2.png)
  ![Ubuntu](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Ubuntu_1.png)

- El siguiente paso será seleccionar la Máquina Virtual a utilizar.
  
  Se eligió una de las más básicas con las siguientes características:
  - 1 vCPU
  - 1 GiB de RAM
  ![VM seleccion](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/VM_sel.png)

- En el siguiente pasó se permite la conexión por medio de SSH, por lo que se habilita el puerto 22

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/ssh.png)
  
- Lo que sigue es elegir un disco duro en este caso es un SSD estándar de 30 GB. Damos click en el botón revisar y crear

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/discos_1.png)

- Nos pedirá validar los datos, si todo está correcto damos click en Crear

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/validacion.png)

- Si la máquina virtual se creó de manera correcta, después de un tiempo aparecerá la siguiente pantalla

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/vm_creada.png)

## Conexión a la VM
  
- Seleccionamos conectar --> Bastion. Ya que es una de las formas más sencillas de conectarse

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/bastion_1.png)
  
- Si no tenemos ninguna instancia de Bastion creada entonces creamos una

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/bastion.png)
  
- Esperamos a que se cree y nos podremos conectar a la VM introduciendo usuario y contraseña

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/bastion_connect.png)
  
- Nos abrirá otra pestaña con la terminal de Ubuntu

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/consola.png)
  
## Subir los archivos a la VM

Para subir los archivos se ejecuta el siguiente comando en una terminal de la PC local
```
scp -r C:\Users\ibmor\OneDrive\Documentos\lalo\Codigos ReEdu@20.83.188.43:
```
La sintaxis es muy sencilla
scp -r origen destino

En este caso el origen es una carpeta de la PC local y el destino la VM, la cual se indica con el nombre_de_usuario@dirección_ip_publica. Esto se puede invertir para descargar archivos de la VM, en lugar de subirlos

Si no se conoce la ip publica, esta se encuentra en la página principal de la VM 

![IP](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/ip.png)

Una vez que el comando se ejecutó de forma correcta, los archivos se subirán

![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/subir_archivos.png)

Si se requiere descargar los archivos generados en la VM, se ejecuta el mismo comando de forma inversa
```
scp -r ReEdu@20.83.188.43:~\Codigos C:\Users\ibmor\OneDrive\Documentos\lalo\Final\Resultados
```
Una vez ejecutado se observa el proceso de descarga

![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/bajar_archivos.png)

## Ejecución de las actividades

Se ejecutó cada una de las actividades tanto en la máquina virtual como en la computadora personal. A continuación se mencionan las caracteristicas de cada una  

- VM
  - 1 vCPU
  - 1 GiB de RAM
  - SSD
  - Ubuntu Server 

- PC
  - 12 GB de RAM
  - 4 Nucleos
  - Procesador Intel I7-1165G7
  - SSD
  - Windows
  

- ### Actividad 1.3

  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/hello_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/hello_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
       
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/1.png)  
    
   
    
- Actividad 1.4
  
  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/integrall_parallel_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/integrall_parallel_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
    
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/2.png)  
  

- Actividad 1.5
  
  Euler (Disco duro)

  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/euler_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/euler_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
    
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/3.png)
    
    
  Euler (RAM)

  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/euler_arr_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/euler_arr_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
    
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/4.png)
    
  
- Actividad 2.1
  
  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/flip_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/flip_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
    
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/5.png)  
    
  
- Actividad 2.2
  
  Sin paralelizar 
  
  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/blurr_1_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/blurr_1_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
    
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/6.png)  
    
    
  Paralelizado 
  
  - **PC**
    
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/blurr_2_pc.png)  
    
  - **VM**
  
    ![Subida](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/blurr_2_azure.png)  
    
  - **SpeedUp**

    Los resultados del SpeedUp de la PC se muestran a continuación. 
    
    ![Speedup](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/7.png)  
    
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
