# Proceso seguido por Hugo Peña Cantonero
## Preparación del proyecto individual
* Accedemos a la página principal del repositorio en GitHub: 

![image](https://github.com/user-attachments/assets/57c2c663-66c7-457c-9cae-ec5c830ae2ba)

* Pulsamos en la opción `Fork` y se abrirá el siguiente menú:

![image](https://github.com/user-attachments/assets/f2ba7f28-1212-4f4a-95ca-b1ebca3d232f)

* Dejamos los valores por defecto.
* Seleccionamos `Create fork` para crear la copia individual y accedemos a ella:

![image](https://github.com/user-attachments/assets/d9b7044e-d342-4243-abb0-5fc69a2aa941)

## Gestión del progreso del mantenimiento

Para gestionar el progreso del mantenimiento del proyecto, se ha creado una incidencia épica en Jira con el nombre `Source code maintenance`, cuyo objetivo es realizar un análisis del código utilizando SonarCloud, identificar problemas críticos y aplicar correcciones, para mejorar la calidad del software. Además, se han asignado las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/f3f78219-ff2c-49b4-a24b-77ef3e9aad58)

* Añadimos una incidencia secundaria.
* Como título, pondremos **SCM – HUGO PEÑA CANTONERO**.
* Se accede a la nueva incidencia.
* En la descripción, especificamos que se trata de la parte de mantenimiento correspondiente a Hugo Peña Cantonero.
* Se le asigna a Hugo Peña Cantonero.
* Se le asignan las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/88470562-d6a0-4f73-97d0-56dfa5c3dc15)

* Accedemos a SonarCloud a través del siguiente enlace https://www.sonarsource.com/products/sonarcloud/.

![image](https://github.com/user-attachments/assets/8c212150-3d9a-49c8-a7fc-9fcc352a636b)

* Seleccionamos `Log In`.
 
![image](https://github.com/user-attachments/assets/68530112-a7d4-4ad7-a80e-414d1ee84176)

* Seleccionamos la opción inicio de sesión con GitHub.

![image](https://github.com/user-attachments/assets/d3d488c6-e50a-4037-9a0b-ec4fb7446864)

* Se pulsa en `Authorize SonarQubeCloud` y accederemos a la siguiente página:

![image](https://github.com/user-attachments/assets/c921a09d-8285-4d8d-a7a6-888442141e8d)

* Se pulsa en `Import an organization` y se abrirá el siguiente menú:

![image](https://github.com/user-attachments/assets/04b17d5b-9369-46a3-821c-5631d8fec761)

* Se pulsa en hpeacant para seleccionar nuestra copia del repositorio del proyecto:

![image](https://github.com/user-attachments/assets/adb455d4-88e6-45b4-8181-8efd9b4d842c)

* Se marca la opción `Only select repositories`.
* Al pulsar en `Select repositories`, se abrirá un desplegable con todos los repositorios disponibles.
* Seleccionamos nuestro repositorio `hpeacant/proyecto24-gc04`:
* Se pulsa en `Install`

![image](https://github.com/user-attachments/assets/3aed48a1-f026-4ad8-8003-97cb72ca3520)

* Dejamos los campos `Name` y `Key` con sus valores por defecto por defecto.
* En la selección de planes, seleccionamos el plan gratuito:

![image](https://github.com/user-attachments/assets/ab68d935-86b2-4b90-a28a-63519c260a5c)

* Creamos una organización mediante la opción `Create Organization`:

![image](https://github.com/user-attachments/assets/c8c10ebd-9c8a-4413-b785-a700a9a007d7)

* Pulsamos `Analyze a new project` y navegaremos a la siguiente pantalla:

![image](https://github.com/user-attachments/assets/e7acf90a-3037-4bc9-a479-d955c863a0e3)

* Se marca el proyecto `proyecto24-gc04`.
* Seleccionamos `Set Up`

![image](https://github.com/user-attachments/assets/5e46cbe6-aabf-4560-bc89-1e0671b5d162)

* Seleccionamos la opción `Previous version`.
* Se pulsa en `Create project`.

## Configuración del método de análisis del proyecto
* Accedemos a la pagina del proyecto en SonarCloud mediante el siguiente enlace https://sonarcloud.io/project/overview?id=hpeacant_proyecto24-gc04:

![image](https://github.com/user-attachments/assets/1481e021-ad65-4113-9814-d4a0dc1f2f8d)

* Situando el ratón sobre el icono de configuración, se abrirá un menú desplegable, haremos click en `Analysis Method`

![image](https://github.com/user-attachments/assets/64568975-746e-462b-b612-daa72b5d8fe8)

* Seleccionamos la opción `With GitHub Actions` y se abrirá el siguiente menú:

![image](https://github.com/user-attachments/assets/7e5e71dc-db0a-4bc0-8f5d-bbc82fca778f)

* Desmarcamos la opción `Switch off Automatic Analysis`.
* En GitHub, accedemos a Settings > Secrets > Actions y se abrirá el siguiente menú de configuración:

![image](https://github.com/user-attachments/assets/fe713cda-d80a-4b93-9d09-cb2b685628b1)

* Seleccionamos `New repository secret`

![image](https://github.com/user-attachments/assets/d1edf279-2907-476e-a0a6-f083234e3c3f)

* En el campo `Name` el nombre `SONAR_TOKEN`.
* En el campo `Secret` el valor del token que se indica en la página de SonarCloud.
* Se pulsa en `Add secret` para añadir el valor del token como un secreto del repositorio.
* Se vuelve a la página de SonarCloud.
* Se selecciona `Other (for JS, TS, Go, Python, PHP, ...)` y `Windows` y se obtiene el siguiente contenido:

![image](https://github.com/user-attachments/assets/25e392e5-8731-4431-a133-290606576ad5)
![image](https://github.com/user-attachments/assets/ffd056cb-e27c-4827-8464-ab432a6f2909)

## Definición del flujo de trabajo
* Se accede a nuestra copia del repositorio del proyecto a través del siguiente enlace https://github.com/hpeacant/proyecto24-gc04:

![image](https://github.com/user-attachments/assets/8cc0aa78-b388-4754-9fb8-f4e87c7f520d)

* Se pulsa en `Add file` y en `Create new file` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/28f0e18b-767f-4d3b-95b1-e621704777f9)

* Como nombre de archivo, se introduce `.github/workflows/build.yml`.
* Introducimos el siguiente contenido en el archivo:

![image](https://github.com/user-attachments/assets/992c9f91-24b4-4245-ba15-562b48076881)

* Seleccionamos `Commit changes` para acceder a la siguiente ventana:

![image](https://github.com/user-attachments/assets/c9c263fb-0c92-4f8f-a9d4-ead710c0fc19)

* En el campo `Commit message` se introduce `GC04-348 Creation of .github/workflows/build.yml`.
* Marcamos la opción `Commit directly to the main branch`.
* Seleccionamos `Commit changes`.

## Configuración de los detalles del análisis
* Se accede a nuestra copia del repositorio del proyecto a través del siguiente enlace https://github.com/hpeacant/proyecto24-gc04:

![image](https://github.com/user-attachments/assets/c7d663cb-c4af-48d7-aeb1-9920e8195963)

* Se pulsa en `Add file` y en `Create new file` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/05baecb8-0a57-4372-b334-b1cbb69983c7)

* Como nombre de archivo, se introduce `sonar-project.properties`.
* Introducimos el siguiente contenido en el archivo:

![image](https://github.com/user-attachments/assets/b7951606-d884-4afc-af19-4fc57385d661)

* Seleccionamos `Commit changes` para acceder a la siguiente ventana:

![image](https://github.com/user-attachments/assets/5fb92d3e-b61c-4a60-8506-9d1704c552e3)

* En el campo `Commit message` se introduce `GC04-348 Creation of sonar-project.properties`.
* Marcamos la opción `Commit directly to the main branch`.
* Seleccionamos `Commit changes`.

## Realización de la primera ejecución
Tras los pasos seguidos para añadir los archivos `.github/workflows/build.yml` y `sonar-project.properties`, se comprueba que en SonarCloud se ha realizado la primera ejecución del análisis automáticamente.

![image](https://github.com/user-attachments/assets/d5774254-01e2-4c81-b84b-078786d0d407)

Si abrimos la pestaña `Issues`, SonarCloud nos mostrará el listado de incidencias existentes:

![image](https://github.com/user-attachments/assets/7f6459a2-b571-4fab-ab0d-73595bc5356c)

## Resolución de incidencias
Por mi parte, se ha decidido resolver las siguientes 4 incidencias:

![image](https://github.com/user-attachments/assets/4901bd27-12ac-44d4-9132-0326a3c8866a)

![image](https://github.com/user-attachments/assets/880b211b-7fd1-4510-90ee-e4289151563b)

![image](https://github.com/user-attachments/assets/71e3c3b8-f0c9-490b-a746-227a6c9b1de9)

![image](https://github.com/user-attachments/assets/9869fee2-7f6b-4ec6-938b-f7c650c0b493)

Como se puede observar, el esfuerzo estimado para resolver estas incidencias son 30 minutos para la primera, 6 minutos para la segunda, 1 minuto para la tercera y 1 minuto para la cuarta respectivamente. Se establece en la tarea de Jira **SCM – HUGO PEÑA CANTONERO** una estimación original de 38 minutos y se marca como `EN CURSO`.

Para solucionar las incidencias, se clona el repositorio remoto para trabajar en local. Una vez se resuelvan las incidencias en el repositorio local, se registrarán dichos cambios en el repositorio remoto.

### Resolución de la primera incidencia
* En la lista de incidencias, seleccionamos la primera que vamos a solucionar.

![image](https://github.com/user-attachments/assets/9f785895-0e4f-4cfe-bfe7-a6b027f3326d)

* Para conocer la solución del problema, se pulsa en `How` y se muestra lo siguiente:

![image](https://github.com/user-attachments/assets/cce5ee77-5cde-4d43-9e4d-156b57cc3094)

* Se abre el archivo `proyecto24-gc04\Django-api\NetflixRecommendations\netflix_recommendations\settings.py` del repositorio local.
* Se añade la importación de la biblioteca os con `import os`.
* Se sustituye `SECRET_KEY = "django-insecure-z=q_bzn)*5zg%6jt67t#yzwmq*24y(1f*f+aq5oo!_qw2_6n-_"` por `os.environ["SECRET_KEY"]`.

De este modo, se resolvería la incidencia descrita por SonarCloud, en la que estabamos incluyendo el token de Django en el código fuente.
Tras esta modificación, se deberá configurar una variable de entorno `SECRET_KEY` para ejecutar el proyecto con el comando `export SECRET_KEY=" django-insecure-z=q_bzn)*5zg%6jt67t#yzwmq*24y(1f*f+aq5oo!_qw2_6n-_"` o añadiendo `SECRET_KEY= django-insecure-z=q_bzn)*5zg%6jt67t#yzwmq*24y(1f*f+aq5oo!_qw2_6n-_` en el archivo `.env`.

### Resolución de la segunda incidencia
* En la lista de incidencias, seleccionamos la segunda que vamos a solucionar.

![image](https://github.com/user-attachments/assets/55287013-0656-4943-bb53-79c4f0bf75e5)

* Para conocer la solución del problema, se pulsa en `How` y se muestra lo siguiente:

![image](https://github.com/user-attachments/assets/0b54a0ed-e61b-412b-bf29-71f332b46778)

Para resolver esta incidencia, hemos creado una variable que contiene el valor de cadena que está repetido en tres ocasiones, y lo hemos sustituido allí donde estaba repetido. En definitiva, se ha creado la constante `DIRECTORS_DESCRIPTION_HELP_TEXT = 'The name(s) of the director(s) of the content.'` y en los lugares donde aparecía repetido, se ha hecho referencia a esta constante.

### Resolución de la tercera incidencia
* En la lista de incidencias, seleccionamos la tercera que vamos a solucionar.

![image](https://github.com/user-attachments/assets/d36da101-8338-4111-a4a0-897e262b3ddc)

Para resolver esta incidencia, accedemos al archivo `front-react/src/assets/scss/paper-kit/plugins/_plugin-datepicker.scss` en nuestro repositorio local, y se puede visualizar que en la línea 203 se repite el atributo `border-radius`, eliminamos uno de los dos atributos (el que no se esté aplicando).

### Resolución de la cuarta incidencia
* En la lista de incidencias, seleccionamos la cuarta que vamos a solucionar.

![image](https://github.com/user-attachments/assets/fa04945c-0dc0-44ae-8332-a5e43ae5c15f)

Para resolver esta incidencia, accedemos al archivo `front-react/src/views/pages/Registro.js` en nuestro repositorio local y podemos observar que tenemos dos imports en los que se importa la biblioteca `react`. Estas instrucciones son las siguientes: 
`import React, {useEffect } from 'react';` 
`import { useState } from "react";`
La solución a esta incidencia es fusionar los dos imports en uno solo, de la siguiente forma:
`import React, {useEffect, useState } from 'react';`

## Ejecución del análisis del proyecto tras resolver las incidencias 
Una vez resueltas las incidencias en el repositorio local, se registran las correcciones realizadas en el repositorio remoto y se ejecuta automáticamente el análisis en SonarCloud:

![image](https://github.com/user-attachments/assets/7384de72-73dd-4b05-adeb-69d72a4e9374)

Se obtiene la calidad del proyecto tras resolver las 4 incidencias accediendo a la pantalla principal del proyecto en SonarCloud a través del siguiente enlace https://sonarcloud.io/summary/overall?id=hpeacant_proyecto24-gc04&branch=main

![image](https://github.com/user-attachments/assets/c4cc00ff-2007-4a48-9015-b63e97f2d142)

Para finalizar con las tareas de mantenimiento, registramos en nuestra subtarea de Jira **SCM - HUGO PEÑA CANTONERO** el tiempo consumido y la fecha de inicio y la marcamos como `FINALIZADA`.

