¡Bienvenido a la Wiki del Proyecto "Cuatro Ruedas"!

# Descripción del proyecto

El objetivo de este trabajo práctico es desarrollar un sistema de gestión para un taller mecánico. El
sistema permitirá a los propietarios y empleados del taller administrar eficientemente las operaciones
diarias, desde la recepción de vehículos hasta la entrega de los mismos a los clientes.

# Integrantes del Equipo de Desarrollo

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-d710b7dd-7fff-47d4-774a-9010682e43d8">

Responsabilidad | Persona Responsable
-- | --
Product Owner | Juan Vanzetti
Developer 1 | Joaquín Baccifava
Developer 2 | Mauricio F. Flores
Developer 3 | Mateo Ferradans
Developer 4 | Maite Mancini Buteler
Developer 5 | Nicolás Mamani

</div><!--EndFragment-->
</body>
</html>

# Versión 0.1
Entrega Aproximada 11/09/2023, duración en Sprints 1 (15 días).

## Interfaces de Usuario

<a href="https://imgbox.com/gSUApbrw" target="_blank"><img src="https://images2.imgbox.com/ec/b0/gSUApbrw_o.png" alt="image host"/></a>
<a href="https://imgbox.com/BCmM53IV" target="_blank"><img src="https://images2.imgbox.com/73/6e/BCmM53IV_o.png" alt="image host"/></a>
<a href="https://imgbox.com/W8FdiJnn" target="_blank"><img src="https://images2.imgbox.com/5f/56/W8FdiJnn_o.png" alt="image host"/></a>
<a href="https://imgbox.com/D5B1HO6p" target="_blank"><img src="https://images2.imgbox.com/a3/57/D5B1HO6p_o.png" alt="image host"/></a>
<a href="https://imgbox.com/Qs02UX4f" target="_blank"><img src="https://images2.imgbox.com/79/0b/Qs02UX4f_o.png" alt="image host"/></a>

## User Stories

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-c5106114-7fff-d653-7b3a-445199f37345">

Número | Nombre | Descripción | Criterios de Aceptación
-- | -- | -- | --
1 | Registrar Marca | Como encargado del taller mecánico, quiero registrar la marca de los vehículos que ingresan al taller para poder diferenciar los vehículos por esta categoría. |  
2 | Modificar Marca | Como encargado del taller mecánico, quiero poder modificar los datos de una marca de un vehículo para corregir errores o actualizar información. |  
3 | Eliminar Marca | Como encargado del taller mecánico, quiero poder eliminar la marca de un vehículo que ya no atendemos o no existe para mantener el sistema en un funcionamiento optimo.  |  
4 | Consultar Marca | Como encargado del taller mecánico, quiero poder consultar las marcas de los vehículos para conocer las marcas que atendemos. |  
5 | Registrar Modelo | Como encargado del taller, quiero poder registrar nuevos modelos de vehículos para mantener un registro de los modelos de vehículos que el taller atiende. |  
6 | Modificar Modelo | Como encargado del taller, quiero poder modificar los detalles de los modelos de vehículos para mantener la información del modelo actualizada o si se cometió un error. |  
7 | Eliminar Modelo | Como encargado del taller, quiero tener la opción de eliminar modelos de la base de datos para quitar un modelo que ya no está en producción o si nuestro taller ha decidido no proporcionar servicios para ese modelo. |  
8 | Consultar Modelo | Como encargado del taller, quiero poder consultar y ver los detalles de los diferentes modelos para verificar la información del modelo al atender a los vehículos. |  
9 | Registrar Vehículo | Como encargado del taller, quiero poder registrar vehículos en el sistema para mantener un registro de los vehículos que el taller atiende. |  
10 | Modificar Vehículo | Como encargado del taller, quiero poder modificar los detalles de los vehículos para actualizar la información del vehículo cuando esta cambie con el tiempo. |  
11 | Eliminar Vehículo | Como encargado del taller, quiero poder eliminar un vehículo para quitar un vehículo que ya no esta en servicio o si nuestro taller ha decidido no proporcionar servicios para ese vehículo en particular. |  
12 | Consultar Vehículo | Como encargado del taller, quiero poder consultar los detalles de un vehículo para tener información detallada de los mismo que entran al taller. |  
13 | Registrar Cliente | Cómo encargado del taller mecánico, quiero poder registrar un cliente, para poder relacionarlo con los vehículos que atiendo en el taller. | Se debe ingresar el DNI, número de teléfono, nombre y apellido de la persona, email y dirección son opcionales. El DNI y número de teléfono solo aceptan números.
14 | Modificar Cliente | Como encargado del taller mecánico, quiero poder dar de baja los datos de un cliente para que ya no aparezca en los resultados de búsqueda y sea más fácil encontrar a otros clientes. | Se debe ingresar el DNI, número de teléfono, nombre y apellido de la persona, email y dirección son opcionales.El DNI y número de teléfono solo aceptan números.
15 | Eliminar Cliente | Como encargado del taller mecánico, quiero poder dar de baja los datos de un cliente para que ya no aparezca en los resultados de búsqueda y sea más fácil encontrar a otros clientes. | Se debe poder seleccionar al cliente que desea eliminar de la lista de clientes. Se debe mostrar una confirmación para asegurarse de que desea eliminar al cliente. Al confirmar la eliminación, el cliente debe cambiar su estado en la base de datos para no ser mostrado en los resultados de búsqueda..
16 | Consultar Cliente | Como encargado del taller mecánico, buscar un cliente y poder ver sus datos personales cuando sea necesario. | Se debe poder buscar al cliente por su nombre o DNI. Al seleccionar al cliente de la lista, se deben mostrar todos sus datos personales.
17 | Registrar Técnico | Como encargado del taller, quiero poder registrar un nuevo técnico para saber cual es mi disponibilidad de especialistas para realizar los servicios a los vehículos. | Se debe ingresar el DNI, número de teléfono, nombre, apellido y legajo del técnico, email y dirección son opcionales. El DNI y número de teléfono solo aceptan números.
18 | Modificar Técnico | Como encargado del taller, quiero poder modificar los detalles de un técnico para poder mantener su información y disponibilidad actualizada. |  IDEM ANTERIOR
19 | Eliminar Técnico | Como encargado del taller, quiero poder eliminar a un técnico del sistema cuando ya no esté trabajando en el taller para mantener el sistema limpio y libre de entradas innecesarias. | Se debe poder seleccionar al técnico que desea eliminar de la lista de técnico. Se debe mostrar una confirmación para asegurarse de que desea eliminar al cliente. Al confirmar la eliminación, el cliente debe cambiar su estado en la base de datos para no ser mostrado en los resultados de búsqueda. 
20 | Consultar Técnico | Como encargado del taller, quiero poder consultar los detalles de un técnico para tener información rápida y precisa sobre los técnicos, poder  asignar trabajos y revisar la disponibilidad. | Se debe poder buscar al técnico por su nombre, DNI o legajo. Al seleccionar al cliente de la lista, se deben mostrar todos sus datos personales. 

</div><!--EndFragment-->
</body>
</html>

## Diagrama Entidad Relación

<a href="https://imgbox.com/A8XVBGZx" target="_blank"><img src="https://images2.imgbox.com/3a/95/A8XVBGZx_o.png" alt="image host"/></a>

# Versión 0.2
Entrega Aproximada 09/10/2023, duración en Sprints 2 (30 días).

## Maquetas de Interfaces de Usuario

<a href="https://imgbox.com/lDYqlhUW" target="_blank"><img src="https://images2.imgbox.com/2d/6d/lDYqlhUW_o.png" alt="image host"/></a>
<a href="https://imgbox.com/pPTlEqkB" target="_blank"><img src="https://images2.imgbox.com/01/f8/pPTlEqkB_o.png" alt="image host"/></a>
<a href="https://imgbox.com/OOEOGnsw" target="_blank"><img src="https://images2.imgbox.com/49/65/OOEOGnsw_o.png" alt="image host"/></a>

## Product Backlog

Número | Nombre | Descripción | Criterios de Aceptación
-- | -- | -- | --
13 | Registrar Cliente | Cómo encargado del taller mecánico, quiero poder registrar un cliente, para poder relacionarlo con los vehículos que atiendo en el taller. | Se debe ingresar el DNI, número de teléfono, nombre y apellido de la persona, email, dirección y _**licencia de conducir**_ son opcionales. El DNI y número de teléfono solo aceptan números.
14 | Modificar Cliente | Como encargado del taller mecánico, quiero poder dar de baja los datos de un cliente para que ya no aparezca en los resultados de búsqueda y sea más fácil encontrar a otros clientes. | Se debe ingresar el DNI, número de teléfono, nombre y apellido de la persona, email, dirección y _**licencia de conducir**_ son opcionales.El DNI y número de teléfono solo aceptan números.
16 | Consultar Cliente | Como encargado del taller mecánico, quiero buscar un cliente y poder ver sus datos personales cuando sea necesario. | Se debe poder buscar al cliente por su nombre, DNI o _**por fecha de ultima visita**_. Al seleccionar al cliente de la lista, se deben mostrar todos sus datos personales.
21 | Registrar Servicio | Como encargado del taller, quiero poder registrar nuevos servicios que ofrece mi taller, para poder ofrecerlos a mis clientes. | Se debe ingresar el nombre, la descripción y el precio del servicio.
22 | Modificar Servicio | Como encargado del taller, quiero poder modificar la información de un servicio que ofrece mi taller, para poder mantenerlo actualizado los servicios que ofrezco | Se debe ingresar el nombre, la descripción y el precio del servicio.
23 | Eliminar Servicio | Como encargado del taller, quiero poder eliminar un servicio que mi taller ya no ofrece |  Se debe poder seleccionar el servicio que desea eliminar. Se debe mostrar una confirmación para asegurarse de que desea eliminar al cliente. Al confirmar la eliminación, el servicio debe cambiar su estado en la base de datos para no ser mostrado en los resultados de búsqueda.
24 | Consultar Servicio | Como encargado del taller, quiero poder consultar la información de un servicio que ofrece mi taller, para poder proporcionar información precisa a mis clientes. | Se debe poder buscar el servicio por descripción o nombre. Al seleccionar el servicio de la lista, se deben mostrar todos sus datos.
25 | Registrar Orden de Trabajo | Como Técnico, quiero poder registrar nuevas órdenes de trabajo para mantener un registro de todas las tareas que realice. | Se debe seleccionar el cliente, vehículo, técnico y al menos un servicio a realizar, el sistema debe calcular la suma de todos los servicios realizados.
26 | Modificar Orden de Trabajo | Como Técnico, quiero poder modificar las órdenes de trabajo existentes para mantener actualizada la información en caso de que haya habido un error o no se hayan cargado todos los servicios realizados. | 
28 | Consultar Orden de Trabajo | Como Técnico, quiero poder consultar las órdenes de trabajo para ver los detalles de los servicios realizados. |

## Diagrama Entidad Relación
![image](https://github.com/JoaquinBacci/programacionAvanzada2023/assets/105308138/67be6876-7dae-476a-bcaa-be83c513b7fe)


## Deuda Técnica
No se considera la siguiente historia de usuario "Como usuario, quiero tener la opción de adjuntar imágenes o archivos relacionados con la orden de trabajo para un mejor seguimiento y referencia visual El sistema debe permitir la creación de órdenes de trabajo, solicitando la información del vehículo, como la marca, modelo, año y patente."

## Forma de trabajar
Para la organización de este segundo trabajo practico hicimos uso de la tabla TO-DO que se encuentra en Projects de Github, donde de esta manera dividimos la tabla en 4 columnas:
* New: son todas las actividades que no se han inicializado.
* InProgress: son todas las actividades donde algun miembro del equipo esta trabajando.
* In Review:son todas las actividades donde algun miembro ha tenido problemas y las ha dejado que lo verifique algún otro miembro
* Done: son todas las actividades completadas.
![image](https://github.com/JoaquinBacci/programacionAvanzada2023/assets/105308138/23c7d10d-d731-42f6-ac97-a3172dc592e8)
