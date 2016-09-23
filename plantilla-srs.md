> Este es un párrafo de ayuda para guiar en la confección del documento de especificación de requerimientos.
El documento finalizado no debería contener ninguno de los párrafos de ayuda.

# Especificación de requisitos de software
**Sistema de registro QualiDiab-Gest - CENEXA**

# 1. Introducción
> En este documento se encuentra la especificación de los requerimientos completos de la aplicación QualiDiab-Gest, la cual será utilizada por el CENEXA (Centro de Endocrinología Experimental y Aplicada) para realizar el seguimiento de mujeres embarazadas que presenten diabetes gestacional. Dejando en claro las características que debe tener el sistema y las restricciones que debe satisfacer para que sea aceptado por el cliente, describiendo las mismas de tal manera que el cliente pueda entender con la finalidad de que la comunicación entre el equipo de desarrollo y el cliente sea clara y constante.

## 1.1. Propósito
>El objetivo principal de este documento es plasmar de forma clara y concisa las necesidades del cliente en términos del software que se va a realizar. Dicha documentación será la guía para permitir el seguimiento de los requerimientos, siendo de vital importancia tanto para el cliente como para el equipo de desarrollo.

## 1.2. Alcance
>QualiDiab-Gest será una aplicación que permitirá la carga y seguimiento de fichas pertenecientes a pacientes diagnosticados con diabetes gestacional a partir del 6to mes de embarazo hasta a los sumo 6 meses después del parto. Dentro de la misma se cargará la información personal del paciente para permitir su seguimiento a lo largo del ciclo del embarazo, ya que la aplicación estará recolectando datos a lo largo de 3 años aproximádamente, dejará abierta la posibilidad de que un mismo paciente tenga más de un embarazo.
La aplicación contará con tres niveles de usuarios, un administrador general encargado de las altas, bajas  y modificaciones de diferentes unidades de cargas junto con su coordinador; un coordinador por unidad de carga, encargado de gestionar la misma en conjunto con sus data entry, y por último el rol del data entry encargado de dar de alta a los pacientes con sus respectivas fichas a lo largo del estudio.
La aplicación permitirá al administrador general exportar todas las fichas registradas o solo una parte de ellas, mientras que los coordinadores podrán exportar solo las fichas de unidad que gestiona.
## 1.3. Personal involucrado
>
Nombre
Enzo Rucci
Rol
Cliente y seguimiento
Responsabilidades
Representante del cliente

Nombre
Jorge Elgar
Rol
Cliente y seguimiento
Responsabilidades
Representante del cliente

Nombre
Maximiliano Mohamed
Rol
Programador y análisis de requerimientos
Categoría profesional 
Estudiante APU - UNLP
Responsabilidades
Desarrollo del sistema y contacto con el cliente

Nombre
Damian Tapia
Rol
Programador y análisis de requerimientos
Categoría profesional 
Estudiante APU - UNLP
Responsabilidades
Desarrollo del sistema y especificación de requerimientos

Nombre
Enrique Roman
Rol
Programador y análisis de requerimientos
Categoría profesional 
Estudiante APU - UNLP
Responsabilidades
Desarrollo del sistema y contacto con el cliente

Nombre
Romano Carolina
Rol
Programador y análisis de requerimientos
Categoría profesional 
Estudiante APU - UNLP
Responsabilidades
Desarrollo del sistema y contacto con el cliente


## 1.4. Definiciones acrónimos y abreviaturas
>
Stakeholders: Todas aquellas personas u organizaciones que afectan o son afectadas por el proyecto QualiDiab-Gest.
Unidad de carga: Lugar físico de ingreso de información al sistema, suele identificar un sanatorio, clínica, hospital o símil donde se obtiene la información de los pacientes.
Fichas Médicas: Colección de resultados de análisis y exploraciones clínicas que describen el estado del paciente en un momento determinado. Suelen referirse como fichas.
Data-Entry: Vocablo inglés que se usa para definir a la persona encargada de ingresar información operativa al sistema. (ingresador de datos). Se utiliza en general en plural data-entries.

## 1.5. Referencias
> Esta sección contiene referencias a otros documentos o bibliografía relacionada. Un ejemplo es la referencia al estándar IEE 830.
Standard IEEE 830-1998.


## 1.6. Resumen
>Este documento está organizado en tres secciones importantes, con el objetivo de orientar al lector.
En la primera sección se encuentra la introducción, donde se describe el propósito de la elaboración del documento, el alcance del sistema, la definición de las palabras claves y el vocabulario técnico que se utilizará. Esta sección está dirigida principalmente al cliente y/o usuarios, puesto que les permite orientarse en el documento para comprenderlo rápidamente. Sin embargo es de gran importancia para el equipo desarrollador debido a que es la base para empezar su trabajo y es el mecanismo para verificar si el alcance se cumplió al finalizar la implementación.
En la segunda sección se encuentra la descripción global del sistema, donde se describen los factores generales que afectan al producto y sus requerimientos, sin profundizar en los requerimientos como tal, puesto que sólo contiene información que permite tener una visión completa y general del sistema. Los stakeholders a quienes va dirigida esta sección son el cliente, los usuarios y el equipo de trabajo. El cliente podrá  encontrar las especificaciones de las interfaces externas, los usuarios podrán identificar las funcionalidades de la aplicación y el desarrollador podrá comprender las restricciones de hardware, software y comunicaciones bajo las cuales se hará el desarrollo de la aplicación.
Finalmente en la tercera sección, se localizan los requerimientos específicos del sistema. Se encuentran los requerimientos funcionales y no funcionales a un nivel de detalle tal, que facilita el trabajo del equipo desarrollador utilizando un lenguaje sencillo y natural con el fin de integrar más al cliente dentro del proceso de la construcción del software. En esta sección se especifican los requerimientos y el seguimiento que tendrán durante el desarrollo del proyecto.

# 2. Descripción general

## 2.1. Perspectiva del producto
>El sistema QualiDiab-Gest será un producto diseñado para trabajar en entornos web, lo que permitirá su utilización de forma descentralizada, no tendrá interacción con otros sistemas, por lo que operará de manera independiente.

## 2.2. Funcionalidad del producto
> El sistema QualiDiab-Gest permitirá realizar las siguientes funciones:
Administración de Usuarios.
Administración de Unidades de Carga.
Administración de Pacientes.
Exportación de Información.


## 2.3. Características de los usuarios
> El sistema QualiDiab-Gest tendrá tres (3) tipos de usuarios que definen su nivel de operación y visualización:
Administrador:
	Será único en el sistema y sus posibilidades incluyen:
Visualización, alta, borrado y modificación de unidades de carga.
Visualización, alta y modificación de coordinadores.
Visualización y exportación irrestricta de la información contenida en la totalidad del sistema - excepto la confidencial que será aclarada oportunamente en el presente documento. (ver 3.2. Requisitos No Funcionales) -.
Coordinador:
Estará asociado a una unidad de carga por parte del administrador y sus posibilidades incluyen:
Visualización, alta, deshabilitación y modificación de data-etries.
Visualización y exportación de toda la información disponible en su unidad asociada. (Sujeto también a la restricción mencionada sobre confidencialidad).
Data-entry:
Estará a cargo del ingreso de información operativa al sistema mediante la asociación a la misma por parte del coordinador, sus posibilidades incluyen:
Alta, baja y modificación de información de pacientes.
Alta, baja y modificación de información de fichas de pacientes.
Visualización de las fichas correspondientes a su unidad de carga asignada por el coordinador.
Ningún usuario requiere formación profesional en el área de sistemas pero sería prudente capacitarlos sobre el uso de la herramienta a desarrollar.
Puede pretenderse que el administrador tenga determinada experticia en la operación de un sistema informático.

## 2.4. Restricciones
> Serán protegidos los datos personales de los pacientes que formen parte del estudio, la herramienta a desarrollar QualiDiab-Gest no permitirá exportarlos.
El sistema QualiDiab-Gest no permitirá el borrado de usuarios.


## 2.5. Suposiciones y dependencias
> Las unidades de carga serán lugares físicos con al menos un ordenador que cuente con acceso a internet.
La instalación se realizará sobre un sistema de cómputo que oficie de servidor y sus prestaciones serán acordadas con el cliente.
Los usuarios finales tendrán conocimiento básico sobre el uso de un ordenador.
El equipo anfitrión o host deberá contar con las siguientes herramientas:
PHP 5.3
Mysql
Apache
La política de backup será acordada con el cliente.
El sistema desarrollado no supondrá exigencias excesivas al hardware y software del sistema anfitrión donde se instale.
Nota: en general el sistema anfitrión es provisto por un tercero y de él dependen las políticas de backup a menos que el cliente decida otra cosa.


## 2.6. Evolución previsible del sistema
> Eventualmente el sistema requerirá labores de mantenimiento si fuere necesario para adaptarlo a las restricciones emergentes de las empresas proveedoras de los servicios básicos que el sistema a desarrollar requiere p/e modificaciones en el sistema operativo, modificaciones en servicio de internet, modificaciones en las polìticas de acceso, actualizaciones en general, modificaciones legales que afecten los requisitos del sistema o su operación.

# 3. Requisitos específicos

## 3.1. Requisitos funcionales
>  Servicios que el sistema debe proporcionar
[RQF-001] - [El sistema permitirá al Administrador General iniciar sesión (login) al sistema]
[RQF-002] - [El sistema permitirá al Administrador General dar de alta nuevas unidades de carga junto con su correspondiente Coordinador]
[RQF-003] - [El sistema permitirá al Coordinador iniciar sesión (login) al sistema]
[RQF-004] - [El sistema permitirá al Coordinador dar el alta de nuevos Data-entries para su unidad de carga]
[RQF-005] - [El sistema permitirá a un Data-entry iniciar sesión (login) al sistema]
[RQF-006] - [El sistema permitirá a los Data-entries ingresar nuevos pacientes]
[RQF-007] - [El sistema permitirá a los Data-entries buscar pacientes en el sistema]
[RQF-008] - [El sistema permitirá a los Data-entries ingresar nuevas fichas de los pacientes]
[RQF-009] - [El sistema permitirá a los Data-entries modificar fichas ingresadas anteriormente]
[RQF-010] - [El sistema permitirá al Administrador General la exportación del total o parte de las fichas cargadas]
[RQF-011] - [El sistema permitirá al Coordinador la exportación de las fichas correspondientes a su unidad de carga]
[RQF-012] - [El sistema permitirá al Administrador General cerrar sesión (logout) del sistema]
[RQF-013] - [El sistema permitirá al Coordinador cerrar sesión (logout) del sistema]
[RQF-014] - [El sistema permitirá al Data-entry cerrar sesión (logout) del sistema]
[RQF-015] - [El sistema permitirá a cada usuario modificar su propia contraseña]
[RQF-016] - [El sistema permitirá al administrador modificar la contraseña propia y del resto de los usuarios]


## 3.2. Requisitos no funcionales
> Restricciones que afectarán al sistema
[RQN-001] - [Los cambios realizados en [RQF-009] quedarán reflejados junto a los Data-entries que los realizó]
[RQN-002] - [Los datos personales de las pacientes deberán resguardarse en [RQF-010] y [RQF-010] ]
[RQN-003] - [El sistema no debe exportar datos personales de los pacientes ingresados]
[RQN-004] - [Los usuarios no podrán eliminarse]



