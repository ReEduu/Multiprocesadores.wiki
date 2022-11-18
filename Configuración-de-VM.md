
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
