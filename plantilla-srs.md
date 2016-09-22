> Este es un párrafo de ayuda para guiar en la confección del documento de especificación de requerimientos.
El documento finalizado no debería contener ninguno de los párrafos de ayuda.

# Especificación de requisitos de software
**Proyecto: NOMBRE+DEL+PROYECTO**

# 1. Introducción
> En esta sección se encuentra el texto introductorio sobre el documento de especificación de requisitos de software
En este documento se encuentra la especificación de los requerimientos completos de la aplicación QualiDiab-Gest, la cual será utilizada por el CENEXA (Centro de Endocrinología Experimental y Aplicada) para realizar el seguimiento de mujeres embarazadas que presenten diabetes gestacional. Dejando en claro las características que debe tener el sistema y las restricciones que debe satisfacer para que sea aceptado por el cliente, describiendo las mismas de tal manera que el cliente pueda entender con la finalidad de que la comunicación entre el equipo de desarrollo y el cliente sea clara y constante.

## 1.1. Propósito
> Esta sección define el propósito del documento de especificación de requisitos
El objetivo principal de este documento es plasmar de forma clara y concisa las necesidades del cliente en términos del software que se va a realizar. Dicha documentación será la guía para permitir el seguimiento de los requerimientos, siendo de vital importancia tanto para el cliente como para el equipo de desarrollo.

## 1.2. Alcance
> Esta sección especifica el alcance del documento, es decir, a qué perfil de lector está dirigido y la cobertura temática del mismo
QualiDiab-Gest será una aplicación que permitirá la carga y seguimiento de fichas pertenecientes a pacientes diagnosticados con diabetes gestacional a partir del 6to mes de embarazo hasta a los sumo 6 meses después del parto. Dentro de la misma se cargará la información personal del paciente para permitir su seguimiento a lo largo del ciclo del embarazo, ya que la aplicación estará recolectando datos a lo largo de 3 años aproximádamente, dejará abierta la posibilidad de que un mismo paciente tenga más de un embarazo.
La aplicación contará con tres niveles de usuarios, un administrador general encargado de las altas, bajas  y modificaciones de diferentes unidades de cargas junto con su coordinador; un coordinador por unidad de carga, encargado de gestionar la misma en conjunto con sus data entry, y por último el rol del data entry encargado de dar de alta a los pacientes con sus respectivas fichas a lo largo del estudio.
La aplicación permitirá al administrador general exportar todas las fichas registradas o solo una parte de ellas, mientras que los coordinadores podrán exportar solo las fichas de unidad que gestiona.
## 1.3. Personal involucrado
> Esta sección define el personal involucrado en el desarrollo del documento y el proyecto de software en general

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
> Esa sección contiene definiciones de términos técnicos o específicos del dominio para evitar ambig&uuml;edades
Stakeholders: Todas aquellas personas u organizaciones que afectan o son afectadas por el proyecto QualiDiab-Gest.
Unidad de carga: Lugar físico de ingreso de información al sistema, suele identificar un sanatorio, clínica, hospital o símil donde se obtiene la información de los pacientes.
Fichas Médicas: Colección de resultados de análisis y exploraciones clínicas que describen el estado del paciente en un momento determinado. Suelen referirse como fichas.
Data-Entry: Vocablo inglés que se usa para definir a la persona encargada de ingresar información operativa al sistema. (ingresador de datos). Se utiliza en general en plural data-entries.

## 1.5. Referencias
> Esta sección contiene referencias a otros documentos o bibliografía relacionada. Un ejemplo es la referencia al estándar IEE 830.
Standard IEEE 830-1998.


## 1.6. Resumen
> Esta sección contiene un resumen del contenido del documento
Este documento está organizado en tres secciones importantes, con el objetivo de orientar al lector.
En la primera sección se encuentra la introducción, donde se describe el propósito de la elaboración del documento, el alcance del sistema, la definición de las palabras claves y el vocabulario técnico que se utilizará. Esta sección está dirigida principalmente al cliente y/o usuarios, puesto que les permite orientarse en el documento para comprenderlo rápidamente. Sin embargo es de gran importancia para el equipo desarrollador debido a que es la base para empezar su trabajo y es el mecanismo para verificar si el alcance se cumplió al finalizar la implementación.
En la segunda sección se encuentra la descripción global del sistema, donde se describen los factores generales que afectan al producto y sus requerimientos, sin profundizar en los requerimientos como tal, puesto que sólo contiene información que permite tener una visión completa y general del sistema. Los stakeholders a quienes va dirigida esta sección son el cliente, los usuarios y el equipo de trabajo. El cliente podrá  encontrar las especificaciones de las interfaces externas, los usuarios podrán identificar las funcionalidades de la aplicación y el desarrollador podrá comprender las restricciones de hardware, software y comunicaciones bajo las cuales se hará el desarrollo de la aplicación.
Finalmente en la tercera sección, se localizan los requerimientos específicos del sistema. Se encuentran los requerimientos funcionales y no funcionales a un nivel de detalle tal, que facilita el trabajo del equipo desarrollador utilizando un lenguaje sencillo y natural con el fin de integrar más al cliente dentro del proceso de la construcción del software. En esta sección se especifican los requerimientos y el seguimiento que tendrán durante el desarrollo del proyecto.

# 2. Descripción general

## 2.1. Perspectiva del producto
> Esta sección describe las características generales del producto de software a desarrollar
El sistema QualiDiab-Gest será un producto diseñado para trabajar en entornos web, lo que permitirá su utilización de forma descentralizada, no tendrá interacción con otros sistemas, por lo que operará de manera independiente.

## 2.2. Funcionalidad del producto
> Esta sección describe las funcionalidades en general del producto de software a desarrollar

## 2.3. Características de los usuarios
> Esta sección especifica los perfiles, formación y actividades de los usuarios que utilizarán la aplicación

## 2.4. Restricciones
> Esta sección contiene cualquier restricción o aclaración técnica o relacionada con el proceso de desarrollo que valga la pena aclarar (interacción con otro sistema, tecnología específica a utilizar, etc)

## 2.5. Suposiciones y dependencias
> Esta sección contiene cualquier suposición que sea necesario asumir para asegurar que el desarrollo y la puesta en producción no tenga problemas. Por ejemplo se pueden mencionar los requisitos que debe tener el hardware donde se ejecutará el sistema y el hecho de que la infraestructura de hardware deberá estar disponible al momento de la instalación

## 2.6. Evolución previsible del sistema
> Esta sección contiene información sobre futuras mejoras que quedan por fuera del proyecto actual pero que pueden ser integradas mas adelante

# 3. Requisitos específicos

## 3.1. Requisitos funcionales
> Esta sección contiene el listado de los requisitos funcionales del proyecto. Cada requisito debe estar codificado con el prefijo ```RQF-``` y un valor numérico incremental.

 - **[RQF-001]** - [Descripción del requisito funcional]
 - **[RQF-002]** - [Descripción del requisito funcional]
 - **[RQF-003]** - [Descripción del requisito funcional]

## 3.2. Requisitos no funcionales
> Esta sección contiene el listado de los requisitos no funcionales del proyecto. Cada requisito debe estar codificado con el prefijo ```RQN-``` y un valor numérico incremental.

 - **[RQN-001]** - [Descripción del requisito no funcional]
 - **[RQN-002]** - [Descripción del requisito no funcional]
 - **[RQN-003]** - [Descripción del requisito no funcional]


