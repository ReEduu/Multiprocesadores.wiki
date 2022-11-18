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
  
- En mi caso estoy usando una cuenta educativa que me regala 100 dolares para usar

  ![Inicio de sesion_1](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Inicio_sesion_1.png)
  
- Una vez con la sesión iniciada la pantalla de inicio se ve de la siguiente manera. Seleccionamos maquinas virtuales

  ![Pantalla inicio](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/pantalla_inicio.png)

- Nos dirigirá a la siguiente página 

  ![Pantalla inicio](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/vm_inicio.png)
  
- Seleccionamos crear --> Maquina virtual de Azure

  ![Pantalla Crear](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/vm_crear.png)
  
- Lo que sigue es configurar varios parametros de la maquina virtual, como por ejemplo la región

  ![Conf_1](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/conf_1.png)

- Seleccionamos un sistema operativo basado en Linux en este caso Ubuntu Server

  ![Ubuntu](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Ubuntu_2.png)
  ![Ubuntu](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/Ubuntu_1.png)

- El siguiente paso será seleccionar la Maquina Virtual a utilizar.
  
  Se eligió una de las más básicas con las siguientes caracteristicas:
  - 1 vCPU
  - 1 GiB de RAM
  ![VM seleccion](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/VM_sel.png)

- En el siguiente pasó se permite la conexión por medio de SSH, por lo que se habilita el puerto 22

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/ssh.png)
  
- Lo que sigue es elegir un disco duro en este caso es un SSD estandar de 30 GB. Damos click en el botón revisar y crear

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/discos_1.png)

- Nos pedirá validar los datos, si todo está correcto damos click en Crear

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/validacion.png)

- Si la maquina virtual se creó de manerá correcta, despues de un tiempo aparecerá la siguiente pantalla

  ![SSH](https://github.com/ReEduu/Multiprocesadores/blob/main/Proyecto%20Final/imgs/vm_creada.png)
