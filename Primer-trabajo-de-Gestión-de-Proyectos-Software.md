# Definición de la empresa de desarrollo software

La definición de la empresa de desarrollo software cuya labor se describe en el presente repositorio viene dada ante la necesidad de conformar equipos de trabajo compuestos por 4 integrantes para poder optar a la evaluación continua de las asignaturas Arquitectura Software para Entornos Empresariales y Gestión de Proyectos Software del Grado en Ingeniería Informática en la Ingeniería de Software de la Universidad de Extremadura.

El objetivo de la empresa es el de cumplir con las tareas indicadas en ambas asignaturas a lo largo del presente cuatrimestre para poder optar a superar sus correspondientes evaluaciones continuas, siendo las tareas de Arquitectura Software para Entornos Empresariales relacionadas con el desarrollo de una aplicación basada en Netflix y las de Gestión de Proyectos Software relacionadas con la planificación de dicho desarrollo.

# Definición del equipo de trabajo

Con el fin de cumplir con la condición de ambas asignaturas de contar con 3 integrantes que cursen ambas asignaturas y un integrante que curse únicamente su asignatura, el equipo de trabajo está conformado por 3 integrantes que cursan ambas asignaturas, un integrante que cursa exclusivamente Arquitectura Software para Entornos Empresariales y otro integrante que cursa exclusivamente Gestión de Proyectos Software:

* [Jorge Carmona Leo](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=135738) - alumno de Arquitectura Software para Entornos Empresariales.

* [Alberto Fernández Palomo](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=140371) - alumno de Arquitectura Software para Entornos Empresariales y de Gestión de Proyectos Software.

* [Javier González Béjar](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=120556) - alumno de Arquitectura Software para Entornos Empresariales y de Gestión de Proyectos Software.

* [Sergio Molano García](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=135714) - alumno de Arquitectura Software para Entornos Empresariales y de Gestión de Proyectos Software.

* [Hugo Peña Cantonero](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=136784) - alumno de Gestión de Proyectos Software.

# Definición de la aplicación a desarrollar

En Arquitectura Software para Entornos Empresariales, se ha indicado que la aplicación a desarrollar debe estar relacionada con Netflix, servicio de streaming estadounidense que ofrece una amplia variedad de series, películas, títulos de anime, documentales y otros contenidos premiados en miles de dispositivos conectados a internet. Además, esta debe contar con un componente encargado de la gestión de los usuarios, otro encargado de la gestión de los contenidos ofrecidos (películas, episodios de serie y series), otro encargado del algoritmo de recomendaciones personalizadas al usuario (películas y series destacadas de sus géneros favoritos) y otro encargado de la interfaz de usuario.

Si bien la temática de la aplicación está determinada, corresponde a los equipos de trabajo definir las funcionalidades ofrecidas por su aplicación. Conocedores de que en Gestión de Proyectos Software se pide planificar un proyecto que conste de 16 casos de uso y de las funcionalidades principales ofrecidas en Netflix, se ha decidido desarrollar una aplicación que permita a sus usuarios crearse una cuenta vinculada a su correo electrónico con la que iniciar sesión para así poder buscar películas, series o episodios de serie, para consultar información acerca de estas, o conocer las películas y series más destacadas de un determinado género. Además, el usuario podrá indicar sus 3 géneros favoritos para obtener recomendaciones personalizadas de películas o series que pueden ser de su interés.

Por otro lado, existirán perfiles de usuario con permisos de administración que tendrán la posibilidad de añadir o eliminar películas, series o episodios de serie y de modificar la información asociada a estos si lo estiman oportuno.

# Definición de los casos de uso

A continuación se definen los casos de uso que conforman la aplicación a desarrollar especificando cuales son estructurales y cuales no.

## Casos de uso estructurales

* Creación de cuenta de usuario. Permite a los usuarios crear una cuenta personal para posteriormente poder ingresar su correo electrónico y su contraseña en la pantalla de autenticación para acceder al resto de funcionalidades ofrecidas por la aplicación.

* Inicio o cierre de la sesión de cuentas de usuario. Permite a los usuarios iniciar sesión con su cuenta de usuario al ingresar su correo electrónico y su contraseña en la pantalla de autenticación para acceder al resto de funcionalidades ofrecidas por la aplicación o cerrarla para regresar a la pantalla de autenticación.

* Creación de series. Permite a los usuarios con permiso de administración añadir nuevas series a la aplicación.

* Creación de películas o episodios de serie. Permite a los usuarios con permiso de administración añadir nuevas películas o episodios de serie a la aplicación.

* Búsqueda de películas, episodios de serie, series o géneros. Permite a los usuarios buscar películas, episodios de serie, series o géneros en función de una cadena de texto.

* Consulta de películas y series recomendadas a los usuarios. Permite a los usuarios consultar películas y series recomendadas por la aplicación de forma personalizada en función de sus géneros favoritos.

## Casos de uso no estructurales

* Consulta de los datos de cuentas de usuario. Permite a los usuarios consultar los datos de sus cuentas de usuario. 

* Modificación de los datos de cuentas de usuarios. Permite a los usuarios modificar los datos de sus cuentas de usuario.

* Borrado de cuentas de usuario. Permite a los usuarios borrar sus cuentas de usuario.

* Consulta de los datos de series. Permite a los usuarios consultar los datos de series.

* Modificación de los datos de series. Permite a los usuarios con permisos de administración modificar los datos de series.

* Borrado de series. Permite a los usuarios con permisos de administración borrar series.

* Consulta de los datos de películas o episodios de series. Permite a los usuarios consultar los datos de películas o episodios de series.

* Modificación de los datos de películas o episodios de series. Permite a los usuarios con permisos de administración modificar los datos de películas o episodios de series.

* Borrado de películas o episodios de series. Permite a los usuarios con permisos de administración borrar películas o episodios de series.

* Consulta de películas y series por género. Permite a los usuarios consultar películas o episodios de series de un determinado género.

# Identificación del modelo del proceso de desarrollo a seguir

Dada la experiencia previa con el modelo elegido de algunos integrantes del equipo de trabajo que han cursado la asignatura con anterioridad y considerando la ventaja de poder concentrar esfuerzos en la planificación de la aplicación al inicio del curso cuando la carga de trabajo en otras asignaturas aún no es elevada, se ha decidido optar por el Proceso Unificado como modelo de proceso de desarrollo a seguir. Esto permitirá una mayor dedicación en los siguientes trabajos de Arquitectura Software para Entornos Empresariales y Gestión de Proyectos Software y en el desarrollo de la aplicación posteriormente.

El Proceso Unificado se caracteriza por su enfoque en ciclos iterativos e incrementales, distribuidos a lo largo de 4 fases: Inicio, Elaboración, Construcción y Transición. En cada iteración se busca aumentar el producto a través de la implementación progresiva de mejoras y nuevas funcionalidades.

Además, está estructurado en torno a casos de uso, que dirigen la carga de trabajo en cada iteración. Estas iteraciones siguen un proceso basado en 5 disciplinas principales: Requisitos, Análisis y Diseño, Implementación, Pruebas e Integración, y Despliegue.

Por último, este enfoque también prioriza la evolución iterativa de la arquitectura del sistema, permitiendo que esta se desarrolle y se ajuste conforme se avanza en la aplicación y se agregan nuevas funcionalidades.

# Definición del proceso de desarrollo

Tras estudiar la disponibilidad de cada uno de los integrantes del equipo de trabajo, se ha realizado la siguiente distribución de los roles dentro del marco del Proceso Unificado:

* [Sergio Molano García](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=135714) asumirá el rol de Jefe de Proyecto, con una disponibilidad del 50% y un coste estimado de 50€ por hora.

* [Hugo Peña Cantonero](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=136784) asumirá el rol de Arquitecto Software, con una disponibilidad del 70% y un coste estimado de 35€ por hora.

* [Javier González Béjar](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=120556) asumirá el rol de Desarrollador Senior, con una disponibilidad del 100% y un coste estimado de 29€ por hora.

* [Alberto Fernández Palomo](https://campusvirtual.unex.es/zonauex/avuex/user/view.php?id=140371) asumirá el rol de Desarrollador Junior, con una disponibilidad del 50% y un coste estimado de 22€ por hora.

En cuanto al desarrollo de los casos de uso, se ha adoptado el supuesto de que todos presentan un nivel de complejidad equivalente, por lo que el tiempo asignado a cada uno es el mismo. El proyecto se desarrollará a lo largo de 7 semanas, lo que implica 7 iteraciones de una semana de duración cada una.

Cabe destacar que, en la planificación de las iteraciones, más de un rol puede participar en una misma disciplina de un caso de uso. No obstante, cada disciplina asociada a un caso de uso debe completarse dentro de una sola iteración, ya que estas no se dividen entre varias iteraciones. Estas directrices se seguirán estrictamente a lo largo de la planificación detallada en los apartados posteriores.

# Cálculo del esfuerzo del equipo

# Priorización de los requisitos

# Estimación de los requisitos

# Estimación del proyecto

# Definición de la planificación

# Cálculo del coste del proyecto