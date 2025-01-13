### Elaborado por:
* Diana Rocio Nieves Cabrera 
* Paola Fernanda Tenesaca Otavalo

# Resumen
*  Desarrollamos un script en Bash que incluye un administrador colaborativo para gestionar usuarios y grupos en CentOS. Mediante este menú listamos los usuarios, grupos y terminales, e incluso información detallada de cada uno de ellos, visualizamos la existencia de usuarios y grupos para evitar errores. También utilizamos otras funciones prácticas para subir archivos de logs al servidor, empleamos AWK para filtrar la información y crear un archivo CSV, el cual lo revisamos en Excel.

# Introducción
* Este proyecto incluye un script en Bash diseñado para facilitar la administración de usuarios y grupos en un sistema Linux. El script ofrece un menú interactivo con varias opciones útiles, como listar usuarios y grupos, y mostrar información detallada de usuarios y terminales.
* En cada una de las opciones, se valida que el usuario o grupo existan, mostrando un mensaje de error en caso contrario. Además, el proyecto incluye el proceso para subir un archivo de logs al servidor utilizando SCP o MobaXterm, y realizar un filtrado de datos utilizando AWK para generar informes personalizados. Finalmente, el informe generado se puede descargar y abrir en Windows (Excel) para su correcta visualización.

# Objetivos
## Objetivo General
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
## Objetivos Específicos
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.
# Desarrollo:
## Generar un script en bash

* Ingresamos a la terminal de CentOS y usamos un editor de texto como nano o vin para la creación del script, en mi este caso vamos ha utilizar nano,
y ejecutamos el siguiente comando: 
```
nano script.sh
```
![Captura de pantalla 2025-01-09 213929](https://github.com/user-attachments/assets/59f94a1b-d4d7-475d-bd65-5b2351b01cc9)

![Captura de pantalla 2025-01-09 214028](https://github.com/user-attachments/assets/9b9f226e-36af-4258-91ca-6fb065f08ab5)

![Captura de pantalla 2025-01-09 214111](https://github.com/user-attachments/assets/dabb1b6a-8b6c-4a1f-a98b-dbcdbcc0d1bd)

*  Una vez realizado el script, procedemos a guardar el archivo presionando las teclas ctrl+o, le damos enter y finalmente ponemos ctrl+x para salir.

## Verificación de la Ejecución del Script realizado en nuestro sistema
* Es importante verificar que el script se haya ejecutado correctamente, ya que valida que todo el código funcione como se esperaba, permitiendo la detección y corrección de errores, entre otras funciones. 
* Ejecutamos el siguiente comando:
``` sh
chmod +x script.sh
```

 ![Captura de pantalla 2025-01-09 220157](https://github.com/user-attachments/assets/1f1e15f8-b4d9-42b1-a6e0-9eba4d60cc91)

## Ingreso de Información Necesaria
* En la terminal  de CentOS ponemos: 
``` sh
./script.sh 
```
* Al ejecutar este comando, se permitirá ingresar la información requerida para continuar con el proceso. Este paso es crucial para garantizar que todas las tareas necesarias se ejecuten correctamente y se obtengan los datos necesarios.

![image](https://github.com/user-attachments/assets/ec23ddd7-536b-4122-8164-3ca50710def1)

## Funcionalidades del Sistema
1. **Listar los usuarios existentes en el sistema**: Verificamos con la opción **1** la información de todos los usuarios que hay en el sistema de una manera más ordenada, siendo ideal para conocer quienes tienen acceso al sistema.
```sh
Opción: 1
```
![Captura de pantalla 2025-01-10 003041](https://github.com/user-attachments/assets/338b6f88-953e-4f97-aba3-1fb3a04a9093)

![image](https://github.com/user-attachments/assets/e24e2654-21e1-466d-8259-2a064b59ac58)
* Del mismo podremos observar la lista de usuarios, pero en formato de texto plano.
```sh
cat /etc/passwd
```
 ![image](https://github.com/user-attachments/assets/1699105a-b229-4fa6-8ded-7141fabff71b)

 ![image](https://github.com/user-attachments/assets/7ad65ce1-deaf-4ea0-a7d9-16d75612a5cf)

2. **Listar todos los grupos existentes en el sistema**: Mediante la opción **2** podremos conocer todos los grupos creados en el sistema, el cual los grupos son conjuntos de usuarios que comparten permisos y roles comunes.
```sh
Opción: 2
```
 ![image](https://github.com/user-attachments/assets/b1880dfb-2756-41ef-a90f-faf029dfbedf)

 ![Captura de pantalla 2025-01-09 185238](https://github.com/user-attachments/assets/9bd7dd66-fe2a-4a99-96d6-74ee2fce7817)
* También lo podemos visualizar con el comando:
```sh
 cat /etc/group
```
![image](https://github.com/user-attachments/assets/f392c0b4-68ab-48b9-b3ba-9d76f8a9501d)

![Captura de pantalla 2025-01-12 162310](https://github.com/user-attachments/assets/d112b986-24aa-4c05-9b3c-7ab2c5c4cdab)

3. **Listar las terminales disponibles en el sistema**: Con la opción **3** se logra presentar un registro de todas las terminales existentes en el sistema.  Las terminales son plataformas que permiten a los usuarios interactuar con el sistema. 
```sh
Opción: 3
```
![image](https://github.com/user-attachments/assets/b29fa8af-2354-489d-9822-b3c912c2d0c0)
* También hay otra otra forma de visualizar las terminales (shells) disponibles en el sistema mediante este comando a continuación:
```
cat /etc/shells
```
![image](https://github.com/user-attachments/assets/d888e0ed-febf-4ee0-9d76-18fe60a006ed)

4. **Elija un usuario o ingrese el nombre de un usuario y muestre a qué grupos pertenece**: Con la opción **4** identificaremos a que grupo pertenece un usuario en concreto, en este caso daemon y tcpdump. Esto garantiza entender la composición del grupo y los permisos compartidos que tienen ambos. 
```sh
Opción 4: daemon
``` 
![Captura de pantalla 2025-01-09 203232](https://github.com/user-attachments/assets/3dfabaac-daeb-4740-ab0d-e7b0141d5a44)
```sh
Opción 4: tcpdump
```
![image](https://github.com/user-attachments/assets/412af334-f5fe-45ba-90d6-9a8fe9ac9963)

5. **Elija un grupo o ingrese el nombre de un grupo y muestre los usuarios de ese grupo**: Al seleccionar la opción **5**, si ubicamos un grupo específico podremos observar todos los usuarios que son miembros de ese grupo, en este caso dcabrera y audio. Con ayuda de esto comprenderemos la estructura del grupo y los permisos conjuntos.
```sh
Opción 5: dcabrera
```
![Captura de pantalla 2025-01-09 210826](https://github.com/user-attachments/assets/44387e7f-31cb-4866-97b6-4cd4a820dd5e)
```sh 
Opción 5: audio
```
![image](https://github.com/user-attachments/assets/22a7d865-2275-4cbc-8fb5-5eb0634da389)



* Otra forma de obtener información detallada sobre un grupo específico y listar todos los usuarios que pertenecen a él, podemos utilizar el siguiente comando:
```sh
cat /etc/group | grep -w dcabrera
```
![image](https://github.com/user-attachments/assets/0da3e89e-45c2-4e67-9072-f869ebe5398a)
```
cat /etc/group | grep -w audio
```
![Captura de pantalla 2025-01-12 200422](https://github.com/user-attachments/assets/caef03d6-6834-459c-8412-f3b31a7aa9d3)

6. **Mostrar toda la información disponible respecto a un usuario**:
   - **Grupos**: Indica a qué grupos se encuentra asociado el usuario
   - **Terminal**: Señala la terminal que el usuario está empleando.
   - **Permisos**: Lista los permisos específicos que tiene el usuario.
   - **Contraseña**: Información relacionada con la administración de la contraseña del usuario (sin embargo no se visualiza la contraseña en sí, debido a medidas de seguridad).
* Seleccionamos la opción **6**, el cual mostrara la información de un usuario especifico en este caso: root y nginx  
```sh
Opción 6: root
```
![Captura de pantalla 2025-01-09 211113](https://github.com/user-attachments/assets/9adb9d69-5e2a-4d25-b95c-4ddb39041216)

![Captura de pantalla 2025-01-09 211134](https://github.com/user-attachments/assets/42ce47a4-292e-4458-a6ff-85e5ff31cc3d)
```sh
Opción 6: nginx
```
![Captura de pantalla 2025-01-09 211353](https://github.com/user-attachments/assets/53a555f6-042e-4b65-991a-825cb5626c35)
 
7. **Salir**: Presionamos la opción **7** para salir del script en el que nos encontramos actualmente.

![Captura de pantalla 2025-01-09 211210](https://github.com/user-attachments/assets/1f3aff45-1b06-428f-aca6-caafa1ffb081)

* Estas funciones son importantes para la gestión y mantenimiento de usuarios y grupos en el sistema, garantizando que podamos supervisar y regular el acceso de forma eficaz.

## TRANSFERENCIA DEL ARCHIVO HACIA EL SERVIDOR CENTOS 
* A través de MobaXterm se puede visualizar el archivo: logs_01SO01-Oct24–Mar25_20241221-0944.csv que se transfiere desde windows (cliente), hacia el servidor SSH.
* Se comprueba que el archivo se encuentre en el directorio establecido mediante:
```sh
 ls /home/paolat/Documentos/
```
![image](https://github.com/user-attachments/assets/dbfa5ddd-273d-470e-8d21-618a342b388c)
## USO DEL COMANDO AWK PARA FILTRAR
* Para ver una lista con valores únicos de los datos sobre el “Nombre completo de usuario” contenidos en el archivo se ejecuta el comando: 
```sh
awk -F’,’ ‘{print $2}’ logs_01SO01-Oct24–Mar25_20241221-0944.csv | sort | uniq | sed ‘s/”//g’ 
```
* El uso de <print > se debe a que la columna del archivo de interés se encuentra en la posición 2.
* El comando <sort> permite que los datos puedan ordenar en orden alfabético, mientras que el comando <uniq> elimina aquellas datos que se encuentran duplicados. 
![image](https://github.com/user-attachments/assets/012423ef-673c-43b7-928c-384c90146cbd)
* Pese al filtrado anterior los datos del archivo contienen comillas, por lo que se agrega el comando:
```sh
<sed>
```
![image](https://github.com/user-attachments/assets/af4440ef-8704-459a-ab09-6e24c658f088)
* Para filtrar el “Nombre de evento” se emplea el comando:
```sh
 awk -F’,’ ‘{print $6}’ logs_01SO01-Oct24–Mar25_20241221-0944.csv | sort | uniq | sed ‘s/”//g
```
![image](https://github.com/user-attachments/assets/6287a89f-0771-4213-8ecb-e7860988cae3)
* Para filtrar el se “Dirección IP” se ejecuta el comando:
```sh
awk -F’,’ ‘{print $9}’ logs_01SO01-Oct24–Mar25_20241221-0944.csv | sort | uniq | sed ‘s/”//g
```
![image](https://github.com/user-attachments/assets/5538a326-7a2a-4525-b3dc-0b58427121b6)
## SELECCIÓN DE UN USUARIO ESPECÍFICO
* Se puede seleccionar un usuario en específico, del cual se filtra el “Nombre de evento” y “Marca de tiempo” mediante el comando:
```sh
awk -F’,’ ‘$2 ~ /PAOLA FERNANDA TENESACA OTAVALO/ {gsub(/”/, “”, $1); gsub(/”/, “”, $1); OFS=”\t”; print $1, $6}’ logs_01SO01-Oct24–Mar25_20241221-0944.csv 
```
![image](https://github.com/user-attachments/assets/c970872e-ae6f-4e16-84d0-5f5c8eec8a79)
```sh
awk -F’,’ ‘$2 ~ /DIANA ROCIO NIEVES CABRERA/ {gsub(/”/, “”, $1); gsub(/”/, “”, $1); OFS=”\t”; print $1, $6}’ logs_01SO01-Oct24–Mar25_20241221-0944.csv 
```
![image](https://github.com/user-attachments/assets/919c6d14-2c1a-4c96-adbd-a0ce45f33ffd)
* De la selección anterior se crea un archivo de salida separado por “;” con el nombre de archivo “usuario-fechaActual.csv”. Para ello, se crea un script llamado:
```sh
 newscript.sh
```
![image](https://github.com/user-attachments/assets/f71e277e-7ad4-46cd-99d6-2d4a2ca372b0)

* Dentro de este se ejecutan los siguientes comandos.
![image](https://github.com/user-attachments/assets/89e008dd-a27f-4a4e-8429-b6872ffcf184)
* Por último, se ejecuta el script, que indica que el archivo ha sido guardado con el nombre de usuario específico, para eso ejecutamos lo siguiente:
```sh
./newscript.sh
```
![image](https://github.com/user-attachments/assets/75caef1d-ac81-422e-a292-db6bed3bfed7)
* Luego de otorgar los permisos necesarios se visualiza el documento en la terminal de Linux con el siguiente comando:
```sh 
cat PAOLA_FERNANDA_TENESACA_OTAVALO-10_01_2025.csv
```
![image](https://github.com/user-attachments/assets/09617def-84ce-4cea-9736-8ffaaa416918)

## ENVÍO DEL ARCHIVO FUERA DEL SERVIDOR HACIA WINDOWS (EXCEL)
* Mediante MobaXterm, se envía el documento generado en linux llamado PAOLA_FERNANDA_TENESACA_OTAVALO-10_01_2025.csv hacia una carpeta del usuario Windows.

![image](https://github.com/user-attachments/assets/a29d3261-ebf5-4538-83c9-acd081a87534)

* Se abre el documento en Excel y se visualiza correctamente. 

![image](https://github.com/user-attachments/assets/c04bef48-118f-4647-9483-016c03e82795)





# Conclusiones
* El script es una herramienta muy útil que simplifica el trabajo al organizar las tareas de manera más clara y comprensible, lo que ayuda a evitar diversos errores. Además, proporciona información valiosa para entender mejor el funcionamiento del sistema y detectar posibles problemas, siendo de gran ayuda para los usuarios.
* El uso de herramientas como MobaXterm para la transferencia de archivos y AWK para filtrar, obtener y organizar datos específicos asegura que la información se gestione de manera precisa y segura en el sistema.
* Mediante el uso del script awk, podemos manejar y cambiar datos en formato de texto. Esto nos permite analizar y extraer información relevante de manera precisa y eficiente, especialmente cuando se trata de volúmenes grandes de datos.

# Recomendaciones
* Familiarizarse con la creación y ejecución de scripts en Bash ya que proporciona un mayor control y comprensión sobre el funcionamiento de nuestro sistema.
* Experimentar con diferentes comandos y scripts en Bash facilita la comprensión del scripting, lo que puede hacer que la realización de trabajos académicos sea mucho más sencilla.
* Usar MobaXterm para funciones de registro y monitoreo, el cual sirve para rastrear transferencias de archivos y detectar posibles problemas o errores que puede ocurrir en el sistema.  


# Referencias

[1] B, G., & B, G. (2024, 26 julio). Bash Script: qué es, cómo escribir uno y ejemplos. Tutoriales Hostinger. https://www.hostinger.es/tutoriales/bash-script-linux

[2] De los Santos, S., & De los Santos, S. (2016, 13 junio). Bash Scripting en la Administración de Servidores Linux. Infranetworking. https://blog.infranetworking.com/bash-scripting-administracion-servidores-linux/

[3] Hosting. (2024, 12 julio). Bash Script para Administradores de Linux: Tutorial y Ejemplos. Hosting Peru. https://www.hosting.com.pe/bash-script-para-administradores-de-linux-tutorial-y-ejemplos.php

[4] Mallón, X. (2024, 23 abril). Gestión de usuarios y grupos en Linux. KeepCoding Bootcamps. https://keepcoding.io/blog/gestion-de-usuarios-y-grupos-en-linux/

[5] Cómo usar MOBAXTERM - programador clic. (s. f.). https://programmerclick.com/article/71152310635/

[6] Izquierdo, G. (2019, 7 mayo). MobaXterm – exportar e importar todas las sesiones a un fichero. Aprendiendo A Virtualizar. https://aprendiendoavirtualizar.com/mobaxterm-exportar-e-importar-todas-las-sesiones-a-un-fichero/