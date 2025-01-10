# Resumen
* Desarrollamos un script en Bash que incluye un administrador colaborativo para gestionar usuarios y grupos en CentOS. Mediante este menú listamos los usuarios, grupos y terminales, e incluso información detallada de cada uno de ellos, visualizamos la existencia de usuarios y grupos para evitar errores. También utilizamos otras funciones practicas para subir archivos de logs al servidor, empleamos AWK para filtrar la información y crear un archivo CSV, el cual lo revisamos en Excel.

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
y ejecutamos el siguiente comando: nano script.sh

 
![Captura de pantalla 2025-01-09 213929](https://github.com/user-attachments/assets/59f94a1b-d4d7-475d-bd65-5b2351b01cc9)

![Captura de pantalla 2025-01-09 214028](https://github.com/user-attachments/assets/9b9f226e-36af-4258-91ca-6fb065f08ab5)

![Captura de pantalla 2025-01-09 214111](https://github.com/user-attachments/assets/dabb1b6a-8b6c-4a1f-a98b-dbcdbcc0d1bd)

* Una vez realizado el script, procedemos a guardar el archivo presionando las teclas Ctrl+O, le damos Enter y finalmente ponemos Ctrl+X para salir.
## Verificación de la Ejecución del Script
* Es importante verificar que el script se haya ejecutado correctamente, ya que valida que todo el código funcione como se esperaba, permitiendo la detección y corrección de errores, entre otras funciones. 
* Ejecutamos el siguiente comando: chmod +x script.sh
* ![Captura de pantalla 2025-01-09 220157](https://github.com/user-attachments/assets/1f1e15f8-b4d9-42b1-a6e0-9eba4d60cc91)

## Ingreso de Información Necesaria
* En la terminal  de CenTOS ponemos: ./script.sh 
* Al ejecutar este comando, se permitirá ingresar la información requerida para continuar con el proceso. Este paso es crucial para garantizar que todas las tareas necesarias se ejecuten correctamente y se obtengan los datos necesarios.
* ![image](https://github.com/user-attachments/assets/ec23ddd7-536b-4122-8164-3ca50710def1)

## Funcionalidades del Sistema
1. **Listar los usuarios existentes en el sistema**: Verificamos con la opción 1 la información de todos los usuarios que hay  en el sistema, siendo ideal para conocer quienes tienen acceso al sistema o también lo podemos observar con el comando: cut -d: -f1 /etc/passwd
* ![Captura de pantalla 2025-01-10 003041](https://github.com/user-attachments/assets/338b6f88-953e-4f97-aba3-1fb3a04a9093)
*  ![image](https://github.com/user-attachments/assets/e24e2654-21e1-466d-8259-2a064b59ac58)

2. **Listar todos los grupos existentes en el sistema**: Mediante la opción 2 podremos conocer todos los grupos creados en el sistema, el cual los grupos son conjuntos de usuarios que comparten permisos y roles comunes.
*También lo podemos visualizar con el comando: cut -d: -f1 /etc/group
* ![image](https://github.com/user-attachments/assets/b1880dfb-2756-41ef-a90f-faf029dfbedf)
 *  ![Captura de pantalla 2025-01-09 185238](https://github.com/user-attachments/assets/9bd7dd66-fe2a-4a99-96d6-74ee2fce7817)

3. **Listar las terminales disponibles en el sistema**: Con la opción 3 se logra presentar un registro de todas las terminales existentes en el sistema.  Las terminales son plataformas que permiten a los usuarios interactuar con el sistema. 
* ![image](https://github.com/user-attachments/assets/b29fa8af-2354-489d-9822-b3c912c2d0c0)

4. **Elija un usuario o ingrese el nombre de un usuario y muestre a qué grupos pertenece**: Con la opción 4 identificaremos a que grupo pertenece un usuario en concreto.  Esto garantiza entender la composición del grupo y los permisos compartidos que tienen ambos.  
* ![Captura de pantalla 2025-01-09 203232](https://github.com/user-attachments/assets/3dfabaac-daeb-4740-ab0d-e7b0141d5a44)
* ![Captura de pantalla 2025-01-09 211628](https://github.com/user-attachments/assets/0e1075b1-b054-4d82-ad09-6b396e9546d1)

5. **Elija un grupo o ingrese el nombre de un grupo y muestre los usuarios de ese grupo**: Al seleccionar la opción 5, y ubicamos un grupo específico podremos observar ver todos los usuarios que son miembros de ese grupo. Esto facilita la comprensión de la estructura del grupo y los permisos conjuntos.
* ![Captura de pantalla 2025-01-09 210826](https://github.com/user-attachments/assets/44387e7f-31cb-4866-97b6-4cd4a820dd5e)
* ![Captura de pantalla 2025-01-09 211003](https://github.com/user-attachments/assets/cbfa7e86-0ce9-4056-b216-544036074fe0)


6. **Mostrar toda la información disponible respecto a un usuario**:
   - **Grupos**: Indica a qué grupos se encuentra asociado el usuario
   - **Terminal**: Señala la terminal que el usuario está empleando.
   - **Permisos**: Lista los permisos específicos que tiene el usuario.
   - **Contraseña**: Información relacionada con la administración de la contraseña del usuario (sin embargo no se visualizar la contraseña en si, debido a medidas de seguridad.
* ![Captura de pantalla 2025-01-09 211113](https://github.com/user-attachments/assets/9adb9d69-5e2a-4d25-b95c-4ddb39041216)
* ![Captura de pantalla 2025-01-09 211134](https://github.com/user-attachments/assets/42ce47a4-292e-4458-a6ff-85e5ff31cc3d)
* ![Captura de pantalla 2025-01-09 211353](https://github.com/user-attachments/assets/53a555f6-042e-4b65-991a-825cb5626c35)

7. **Salir**: Presionamos la Opción 7 para salir del script en el que nos encontramos actualmente.
* ![Captura de pantalla 2025-01-09 211210](https://github.com/user-attachments/assets/1f3aff45-1b06-428f-aca6-caafa1ffb081)

Estas funciones son importantes para la gestión y mantenimiento de usuarios y grupos en el sistema, garantizando que podamos supervisar y regular el acceso de forma eficaz.


# "Procesamiento y Filtrado de Logs de Usuarios en CentOS"



# Conclusiones
* El script es una herramienta muy útil que simplifica el trabajo al organizar las tareas de manera más clara y comprensible, lo que ayuda a evitar diversos errores. Además, proporciona información valiosa para entender mejor el funcionamiento del sistema y detectar posibles problemas, siendo de gran ayuda para los usuarios.
* El uso de herramientas como MobaXterm para la transferencia de archivos y AWK para filtrar, obtener y organizar datos específicos asegura que la información se gestione de manera precisa y segura en el sistema.

# Recomendaciones
* Familiarizarse con la creación y ejecución de scripts en Bash ya que proporciona un mayor control y comprensión sobre el funcionamiento de nuestro sistema.
* Experimentar con diferentes comandos y scripts en Bash facilita la comprensión del scripting, lo que puede hacer que la realización de trabajos académicos sea mucho más sencilla.

# Referencias
[1] B, G., & B, G. (2024, 26 julio). Bash Script: qué es, cómo escribir uno y ejemplos. Tutoriales Hostinger. https://www.hostinger.es/tutoriales/bash-script-linux

[2] De los Santos, S., & De los Santos, S. (2016, 13 junio). Bash Scripting en la Administración de Servidores Linux. Infranetworking. https://blog.infranetworking.com/bash-scripting-administracion-servidores-linux/

[3] Hosting. (2024, 12 julio). Bash Script para Administradores de Linux: Tutorial y Ejemplos. Hosting Peru. https://www.hosting.com.pe/bash-script-para-administradores-de-linux-tutorial-y-ejemplos.php

[4] Mallón, X. (2024, 23 abril). Gestión de usuarios y grupos en Linux. KeepCoding Bootcamps. https://keepcoding.io/blog/gestion-de-usuarios-y-grupos-en-linux/

[5]Cómo usar MOBAXTERM - programador clic. (s. f.). https://programmerclick.com/article/71152310635/