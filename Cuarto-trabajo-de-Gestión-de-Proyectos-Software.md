# Proceso seguido por Javier González Béjar

## Preparación del proyecto individual

*  Se accede a la página principal este repositorio:

![image](https://github.com/user-attachments/assets/775c9a01-4ad4-4c6b-ae09-5ae90fefc940)

*  Se pulsa en `Fork` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/f3dcc42d-a0f1-4525-bfce-17ed1e2ffbd6)

*  Se dejan los valores como vienen establecidos por defecto.

*  Se pulsa en `Create fork` para crear la copia individual y acceder a ella:

![image](https://github.com/user-attachments/assets/75eb440d-8676-48a1-abd6-c48bdd1266eb)

## Gestión del progreso del mantenimiento

Para gestionar el progreso del mantenimiento del código fuente, se ha creado una incidencia épica en Jira con el nombre "Source code maintenance", a la cual se le ha añadido una descripción indicando que su objetivo es el de realizar un análisis del código existente utilizando SonarCloud, identificar problemas críticos y aplicar correcciones para mejorar la calidad del software. Además, se le han asignado las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/68525f76-5e54-47fc-9c21-b0225f4ffc30)

*  Se añade una incidencia secundaria dentro de esta.

*  Se la titula como "SCM - JAVIER GONZÁLEZ BÉJAR".

*  Se accede a la nueva incidencia.

*  Se le añade una descripción, especificando que se trata de la parte correspondiente a Javier González Béjar.

*  Se le asigna a Javier González Béjar.

*  Se le asignan las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/d9494f5a-cfe1-4677-b25a-774e764b931d)

## Importación del proyecto en SonarCloud

*  Se accede a [https://www.sonarsource.com/products/sonarcloud/](https://www.sonarsource.com/products/sonarcloud/).

![image](https://github.com/user-attachments/assets/d746bf0d-47eb-4635-8ae4-46b819c87879)

*  Se pulsa en `Log in` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/90d7203a-7572-4d97-8e55-9cbf04bf5cea)

*  Se pulsa en `GITHUB` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/b850f50c-7eca-47b5-8fd9-b33065dc0b2d)

*  Se pulsa en `Authorize SonarQubeCloud` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/f957b0c7-2c91-41f3-91b0-0a9da3fd70b8)

*  Se pulsa en `Import an organization` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/6b0d355c-e7bc-4785-89e1-936d447bd1ac)

*  Se pulsa en `jgonzalerj` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/92c0dc67-8e89-4d1c-a81f-186db9449ffd)

*  Se marca la opción `Only select repositories`.

*  Se pulsa en `Select repositories`.

*  Se selecciona `jgonzalerj/proyecto24-gc04`:

![image](https://github.com/user-attachments/assets/171985e5-fe9d-4e38-8825-a16eec99dfb1)

*  Se pulsa en `Install` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/043ac4fd-e7f2-4ed5-90c0-387df24638cd)

*  Se introduce la contraseña en `Password`.

*  Se pulsa en `Confirm` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/7e13b763-b2fb-4b7d-a635-a0249f3f174e)

*  Se dejan los campos `Name` y `Key` como vienen por defecto.

*  En `Choose a plan`, se pulsa en `Select Free`:

![image](https://github.com/user-attachments/assets/f59b135f-2036-4c13-82c3-751b55ceb8a9)
![image](https://github.com/user-attachments/assets/0804b242-652c-41e8-95c2-5d48958b243a)

*  Se pulsa en `Create Organization` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/4e9186c9-4687-4ed1-a5da-27077d8fa1fa)

*  Se pulsa en `Analyze a new project` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/6cd3df29-6b0a-42df-8df3-d1fd8232feb7)

*  Se marca el proyecto `proyecto24-gc04`.

*  Se pulsa en `Set Up` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/be9042bf-da87-4582-972d-4ccfebc4d09e)

*  Se marca la opción `Previous version`.

*  Se pulsa en `Create project`.

## Configuración del método de análisis del proyecto

*  Se accede a la página [https://sonarcloud.io/project/overview?id=jgonzalerj_proyecto24-gc04](https://sonarcloud.io/project/overview?id=jgonzalerj_proyecto24-gc04):

![image](https://github.com/user-attachments/assets/29901ea7-06ae-4d92-8f16-cba018a10561)

*  Se deja el cursor sobre `⚙️`, se pulsa en `Analysis Method` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/bf6cb27a-dd60-4ba4-9771-4b1ee0a6c652)

*  Se pulsa en `With GitHub Actions` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/cf751ee5-4f9b-4386-9bd6-98f0096ad2ea)

*  Se desmarca la opción `Switch off Automatic Analysis`.

*  Se pulsa sobre `Settings > Secrets > Actions` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/dedffd00-d678-408c-b760-2a906c46e407)

*  Se pulsa en `New repository secret` para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/6027ea4f-2d9d-429f-b484-da8057ad614d)

*  Se introduce en `Name` el nombre `SONAR_TOKEN`.

*  Se introduce en `Secret` el valor del token que se indica en la página de SonarCloud.

*  Se pulsa en `Add secret` para añadir el valor del token como un secreto del repositorio.

*  Se vuelve a la página de SonarCloud.

*  Se selecciona `Other (for JS, TS, Go, Python, PHP, ...)` y `Windows` y se obtiene el siguiente contenido:

![image](https://github.com/user-attachments/assets/8a6dff09-c05c-4018-9074-52ca863e9557)
![image](https://github.com/user-attachments/assets/1683e6c2-3232-4f52-b58d-4465d34848df)

## Definición del flujo de trabajo

*  Se accede a la página [https://github.com/jgonzalerj/proyecto24-gc04](https://github.com/jgonzalerj/proyecto24-gc04):

![image](https://github.com/user-attachments/assets/d98c82b4-d534-4526-81dd-4a1b931cd251)

*  Se pulsa en `Add file` y en `Create new file` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/35f5fc96-99f0-414b-a5b9-f2d214ac381c)

*  En `Name your file...` se introduce ".github/workflows/build.yml".

*  Se introduce el siguiente contenido en este archivo:

```
name: Build
on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  sonarqube:
    name: SonarQube
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v4
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Needed to get PR information, if any
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
``` 

*  Se pulsa en `Commit changes...` para acceder a la siguiente ventana:

![image](https://github.com/user-attachments/assets/4a5ff4b6-c922-4695-863c-ebd23ae936bc)

*  En `Commit message` se introduce "GC04-348 Creation of .github/workflows/build.yml".

*  Se marca la opción `Commit directly to the main branch`.

*  Se pulsa en `Commit changes`.

## Configuración de los detalles del análisis

*  Se accede a la página [https://github.com/jgonzalerj/proyecto24-gc04](https://github.com/jgonzalerj/proyecto24-gc04):

![image](https://github.com/user-attachments/assets/d98c82b4-d534-4526-81dd-4a1b931cd251)

*  Se pulsa en `Add file` y en `Create new file` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/35f5fc96-99f0-414b-a5b9-f2d214ac381c)

*  En `Name your file...` se introduce "sonar-project.properties".

*  Se introduce el siguiente contenido en este archivo:

```
sonar.projectKey=jgonzalerj_proyecto24-gc04
sonar.organization=jgonzalerj

# This is the name and version displayed in the SonarCloud UI.
#sonar.projectName=proyecto24-gc04
#sonar.projectVersion=1.0


# Path is relative to the sonar-project.properties file. Replace "\" by "/" on Windows.
#sonar.sources=.

# Encoding of the source code. Default is default system encoding
#sonar.sourceEncoding=UTF-8
``` 

*  Se pulsa en `Commit changes...` y se accede a la siguiente ventana:

![image](https://github.com/user-attachments/assets/db40ac95-3191-4459-8d41-eab86e94ad0d)

*  En `Commit message` se introduce "GC04-348 Creation of sonar-project.properties".

*  Se marca la opción `Commit directly to the main branch`.

*  Se pulsa en `Commit changes`.

## Ejecución del primer análisis del proyecto

Al añadir los archivos `.github/workflows/build.yml` y `sonar-project.properties`, se comprueba que en SonarCloud se ejecuta automáticamente el primer análisis. Al finalizar, se obtiene la calidad del proyecto antes de realizar ningún cambio al acceder a [https://sonarcloud.io/summary/overall?id=jgonzalerj_proyecto24-gc04&branch=main](https://sonarcloud.io/summary/overall?id=jgonzalerj_proyecto24-gc04&branch=main):

![image](https://github.com/user-attachments/assets/546dc3d1-290f-4129-b552-17e5592a2cf9)

Si se pulsa en `Issues`, se accede a una página en la que se muestra el listado de incidencias existentes:

![image](https://github.com/user-attachments/assets/f435fde9-846b-4a65-b18b-9481e57a68a4)

## Resolución de incidencias

De entre todas las incidencias, se decide resolver las siguientes 4:

![image](https://github.com/user-attachments/assets/d31bdc59-76e1-4613-9f0d-61d915b4a136)

![image](https://github.com/user-attachments/assets/6bcaa62d-a999-4d21-a078-ddcca48a5e6d)

![image](https://github.com/user-attachments/assets/27f8a0c1-46ae-4b20-9ee7-b8ff502056a0)

![image](https://github.com/user-attachments/assets/b3ca1acb-b98b-4cee-b8ea-169bccc1b0be)

Se puede observar que el esfuerzo estimado para resolver estas incidencias son 30 minutos, 6 minutos, 5 minutos y 5 minutos respectivamente. Por lo tanto, se establece en la tarea de Jira "SCM - JAVIER GONZÁLEZ BÉJAR" una estimación original de 46 minutos y se marca como `EN CURSO`.

Para poder realizar los cambios oportunos en el código y reflejarlos en GitHub, se clona el repositorio remoto para trabajar en local. Una vez se resuelvan las incidencias en el repositorio local, se registrarán dichos cambios en el repositorio remoto.

### Resolución de la primera incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  Para conocer dónde se encuentra el error, se pulsa en `Make sure this Django key gets revoked, changed, and removed from the code.` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/7b4d377d-4880-41f5-b7ec-ff363c5858a4)

*  Para conocer cómo se resuelve el error, se pulsa en `How` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/3ed4be02-fe52-4eea-8599-c4c1136bd966)

*  Se abre el archivo `proyecto24-gc04\Django-api\NetflixContent\netflix_content\settings.py` del repositorio local.

*  Se añade la importación de la biblioteca `os` con `import os`.

*  Se sustituye `SECRET_KEY = "django-insecure-0lm3&9_ae724ct_q4513(!aj3csm&f8+9cz_369q6i6a@@zp_&"` por `os.environ["SECRET_KEY"]`.

La corrección se refleja en el siguiente bloque de código:

```
from pathlib import Path
import os

# Build paths inside the project like this: BASE_DIR / "subdir".
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/5.1/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get("SECRET_KEY")
```

De este modo, se resuelve la incidencia que se daba porque se divulgaba la clave secreta de Django.

A partir de ahora, se deberá configurar la variable de entorno `SECRET_KEY` antes de ejecutar el proyecto mediante el comando `export SECRET_KEY="django-insecure-0lm3&9_ae724ct_q4513(!aj3csm&f8+9cz_369q6i6a@@zp_&"` o añadiendo la línea `SECRET_KEY=django-insecure-0lm3&9_ae724ct_q4513(!aj3csm&f8+9cz_369q6i6a@@zp_&` en el archivo `.env`.

### Resolución de la segunda incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  Para conocer dónde se encuentra el error, se pulsa en `Define a constant instead of duplicating this literal 'The brief summary or synopsis of the content.' 3 times.` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/5f7224a2-d54f-4777-aa54-91287be82531)

*  Para conocer cómo se resuelve el error, se pulsa en `How` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/fe24a833-4d14-4eaf-ba40-b21220d5b239)

*  Se abre el archivo `Django-api/NetflixContent/content/migrations/0001_initial.py` del repositorio local.

*  Se define la constante `CONTENT_DESCRIPTION_HELP_TEXT = 'The brief summary or synopsis of the content.'`.

*  Se reemplaza la cadena `'The brief summary or synopsis of the content.'` por la constante `CONTENT_DESCRIPTION_HELP_TEXT` en el resto del código.

La corrección se refleja en el siguiente bloque de código:

```
# Generated by Django 5.1.3 on 2024-11-23 12:20

import django.core.validators
import django.db.models.deletion
from decimal import Decimal
from django.db import migrations, models

CONTENT_DESCRIPTION_HELP_TEXT = 'The brief summary or synopsis of the content.'

class Migration(migrations.Migration):
    ...
    operations = [
        ...
        migrations.CreateModel(
            name='Movie',
            fields=[
                ('description', models.TextField(help_text=CONTENT_DESCRIPTION_HELP_TEXT)),
                ...
            ]
            ...
        ),
        migrations.CreateModel(
            name='Series',
            fields=[
                ('description', models.TextField(help_text=CONTENT_DESCRIPTION_HELP_TEXT)),
                ...
            ]
            ...
        ),
        migrations.CreateModel(
            name='Episode',
            fields=[
                ('description', models.TextField(help_text=CONTENT_DESCRIPTION_HELP_TEXT)),
                ...
            ]
            ...
        ),
    ]
```

De este modo, se resuelve la incidencia que se daba porque se duplicaba la cadena `'The brief summary or synopsis of the content.'` a lo largo del código autogenerado por Django.

### Resolución de la tercera incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  Para conocer dónde se encuentra el error, se pulsa en `Remove this "null=True" flag.` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/a42946d2-19d1-46eb-ace4-b3a11ccf7b88)

*  Para conocer cómo se resuelve el error, se pulsa en `How` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/6d4489ff-95aa-4e5e-8041-d455f53c081f)

*  Se abre el archivo `Django-api/NetflixUsers/users/models.py` del repositorio local.

*  En el atributo `favorite_genre_ids` del modelo `User` se elimina `null=True`.

La corrección se refleja en el siguiente bloque de código:

```
class User(models.Model):
    ...
    favorite_genre_ids = models.TextField(
        blank=True,
        help_text=(
            "The ids for the user's favorite genres; "
            "may be null if no genres are defined."
        )
    )
```

De este modo, se resuelve la incidencia que se daba porque se usaba `null=True` en un `TextField` de la clase `Model` de Django.

### Resolución de la cuarta incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  Para conocer dónde se encuentra el error, se pulsa en `Rename this variable; it shadows a builtin.` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/645aabc6-58d4-42bf-b04f-0153ff6af27f)

*  Para conocer por qué se da el error, se pulsa en `Why` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/429337d6-d10e-4a09-9a1e-f59be66c5951)

*  Se abre el archivo `Django-api/NetflixUsers/users/views.py` del repositorio local.

*  En la función `destroy` de la clase `UserViewSet` se renombra la variable `id` para que pase a llamarse `user_id`:

La corrección se refleja en el siguiente bloque de código:

```
    def destroy(self, request, *args, **kwargs):
        user_id = self.get_object().id
        url = f"{WATCHED_EPISODES_URL}?user_id={user_id}"
        destroy_related_watched_contents(
            "Episode", "Episodes", "episode_id", url
        )
        url = f"{WATCHED_MOVIES_URL}?user_id={user_id}"
        destroy_related_watched_contents("Movie", "Movies", "movie_id", url)
        url = f"{WATCHED_SERIES_URL}?user_id={user_id}"
        destroy_related_watched_contents("Series", "Series", "series_id", url)
        return super().destroy(request, *args, **kwargs)
```

De este modo, se resuelve la incidencia que se daba porque la variable integrada `id` era ocultada por una variable local con el mismo nombre.

## Ejecución del análisis del proyecto con las incidencias resueltas

Una vez resueltas las incidencias en el repositorio local, se registran las correcciones realizadas en el repositorio remoto y entonces tiene lugar la ejecución automática del análisis en SonarCloud:

![image](https://github.com/user-attachments/assets/e7352f7d-124a-4eb8-9644-f9d0583bf033)

Al finalizar, se obtiene la calidad del proyecto tras resolver las 4 incidencias al acceder a [https://sonarcloud.io/summary/overall?id=jgonzalerj_proyecto24-gc04&branch=main](https://sonarcloud.io/summary/overall?id=jgonzalerj_proyecto24-gc04&branch=main):

![image](https://github.com/user-attachments/assets/a07e84e5-089d-42d8-bbc6-5f668743a061)

El análisis muestra un estado "fallido" debido a que el umbral de cobertura de pruebas para las nuevas líneas de código no alcanza el 80%. Esta situación se da porque las nuevas líneas de código no están cubiertas por pruebas unitarias. Sin embargo, como se puede observar al comparar las incidencias actuales con las incidencias que existían anteriormente, esta falta de cobertura no afecta directamente a la funcionalidad básica del código y se ha producido una mejora debido a la resolución de una incidencia de seguridad y 3 incidencias de mantenibilidad.

Si se pulsa en `Activity`, se puede observar la siguiente gráfica reflejando un descenso de las incidencias de 199 a 195:

![image](https://github.com/user-attachments/assets/21c4cef2-9675-4b1e-a072-446296ed2f02)

Finalmente, se registra en la tarea de Jira "SCM - JAVIER GONZÁLEZ BÉJAR" el tiempo empleado y la fecha de inicio de esta y se marca como `FINALIZADA`.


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

El análisis muestra un resultado "fallido" debido a que las nuevas líneas de código no alcanzan el umbral mínimo de cobertura en las pruebas. Sin embargo, al comparar las incidencias actuales con las anteriores, se observa que esta deficiencia no afecta de manera directa la funcionalidad mínima del sistema. Además, se destaca una mejora importante gracias a la resolución de una incidencia de seguridad y dos incidencias de mantenibilidad y una de fiabilidad. 

Se puede obtener la calidad del proyecto tras las 4 incidencias resueltas anteriormente accediendo a la pantalla principal del proyecto en SonarCloud a través del siguiente enlace https://sonarcloud.io/summary/overall?id=hpeacant_proyecto24-gc04&branch=main

![image](https://github.com/user-attachments/assets/c4cc00ff-2007-4a48-9015-b63e97f2d142)

Para finalizar con las tareas de mantenimiento, registramos en nuestra subtarea de Jira **SCM - HUGO PEÑA CANTONERO** el tiempo consumido y la fecha de inicio y la marcamos como `FINALIZADA`.


# Proceso seguido por Alberto Fernandez Palomo

## Preparación del proyecto individual

*  Accedemos al repositorio:

![Captura de pantalla 2024-12-22 122824](https://github.com/user-attachments/assets/0caa2249-45d2-466c-a30d-fe5f245ba7e3)

*  Se pulsa en `Fork` para crear la copia individual y se deja todo por defecto:

![Captura de pantalla 2024-12-22 122926](https://github.com/user-attachments/assets/f7fb7fa5-3db2-45e7-a84e-aa1b5e505b03)

## Gestión del progreso del mantenimiento

Para gestionar el progreso del mantenimiento del código fuente, se ha creado una incidencia épica en Jira con el nombre "Source code maintenance", a la cual se le ha añadido una descripción indicando que su objetivo es el de realizar un análisis del código existente utilizando SonarCloud, identificar problemas críticos y aplicar correcciones para mejorar la calidad del software. Además, se le han asignado las etiquetas `MAINTENANCE` y `SONARCLOUD`.

Posteriormente, se añade una incidencia secundaria dentro de esta y se nombra "SCM - ALBERTO FERNÁNDEZ PALOMO".
Se añade la descripcion y se asigna a Alberto Fernández Palomo, ademas de añadir las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![Captura de pantalla 2024-12-22 124826](https://github.com/user-attachments/assets/9446c617-18a2-4a5e-ab39-4c7aa74c4e74)

## Importación del proyecto en SonarCloud

*  Se accede a [https://www.sonarsource.com/products/sonarcloud/](https://www.sonarsource.com/products/sonarcloud/) y se hace Log in con GITHUB:

![Captura de pantalla 2024-12-22 124929](https://github.com/user-attachments/assets/8ae6479c-f54f-4a5b-99fc-b8158268dd23)

*  Se pulsa en `Import an organization` para acceder a la siguiente página:

![Captura de pantalla 2024-12-22 124949](https://github.com/user-attachments/assets/857e850e-4d0b-468c-971e-50a8f40d7e30)

*  Se pulsa en `alberfdez1523` para acceder a la siguiente página:

![Captura de pantalla 2024-12-22 124959](https://github.com/user-attachments/assets/30d53442-9a40-4456-b94f-efb4216e49da)

*  Se marca la opción `Only select repositories`.

*  Se pulsa en `Select repositories`.

*  Se selecciona `alberfdez1523/proyecto24-gc04` y se pulsa `Install`:

![Captura de pantalla 2024-12-22 125025](https://github.com/user-attachments/assets/79451cdf-08e3-4cbd-b7b4-148fc00d61b5)

*  Se dejan los campos `Name` y `Key` como vienen por defecto y en `Choose a plan`, se pulsa en `Select Free`:

![Captura de pantalla 2024-12-22 125112](https://github.com/user-attachments/assets/16ec174b-8bd6-4f2c-9fd1-d9081c5bca0a)

*  Al darle, se abre la siguiente pagina y se marca el proyecto `proyecto24-gc04`.

![Captura de pantalla 2024-12-22 125146](https://github.com/user-attachments/assets/67af642a-e99e-4aed-905a-42745fd4c26e)

*  Se pulsa en `Set Up` y se accede a la siguiente página:

![Captura de pantalla 2024-12-22 125211](https://github.com/user-attachments/assets/80425d2c-80e4-442e-b174-5afc0e583679)

*  Se marca la opción `Previous version`.

*  Se pulsa en `Create project`.

## Configuracion SonarCloud en Github Actions:
*  Para usar Github Actions se procede a la configuracion de el Analyse Method en SonarCloud y se seleccion Github Actions.

*  Posteriormente se siguen los siguientes pasos:

![Captura de pantalla 2024-12-22 174427](https://github.com/user-attachments/assets/d5c717c8-6fbc-4fdc-877a-f2becc90d08f)

![image](https://github.com/user-attachments/assets/f066f11a-a842-408d-8df0-b40b06e8c86a)

*  Se accede a la página [https://github.com/alberfdez1523/proyecto24-gc04](https://github.com/alberfdez1523/proyecto24-gc04):

![Captura de pantalla 2024-12-22 125411](https://github.com/user-attachments/assets/5ed9e21e-f200-4b82-a9ea-f448bd9b8c8c)

*  Se pulsa en `Add file` y en `Create new file` y se crean los siguientes archivos:

*  sonar-project.properties:

*  En `Name your file...` se introduce "sonar-project.properties".

*  Se introduce el siguiente contenido en este archivo:

```
sonar.projectKey=alberfdez1523_proyecto24-gc04
sonar.organization=alberfdez1523

# This is the name and version displayed in the SonarCloud UI.
#sonar.projectName=proyecto24-gc04
#sonar.projectVersion=1.0


# Path is relative to the sonar-project.properties file. Replace "\" by "/" on Windows.
#sonar.sources=.

# Encoding of the source code. Default is default system encoding
#sonar.sourceEncoding=UTF-8
``` 

*  Se pulsa en `Commit changes...` para acceder a la siguiente ventana y se colocan los siguientes valores:

![Captura de pantalla 2024-12-22 125845](https://github.com/user-attachments/assets/8e2584a3-0494-48f0-9fcd-852108ba9c8a)

*  Se pulsa en `Commit changes`.

*  build.yml:

*  En `Name your file...` se introduce ".github/workflows/build.yml".

*  Se introduce el siguiente contenido en este archivo:

```
name: Build
on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  sonarqube:
    name: SonarQube
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v4
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Needed to get PR information, if any
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
``` 

*  Se pulsa en `Commit changes...` para acceder a la siguiente ventana y se colocan los siguientes valores:

![Captura de pantalla 2024-12-22 125537](https://github.com/user-attachments/assets/4e13b2c4-fc00-4899-b3d0-72ce8fec969a)

*  Se pulsa en `Commit changes`.

## Ejecución del primer análisis del proyecto

Al añadir los archivos `.github/workflows/build.yml` y `sonar-project.properties`, se comprueba que en SonarCloud se ejecuta automáticamente el primer análisis. Al finalizar, se obtiene la calidad del proyecto antes de realizar ningún cambio:

![Captura de pantalla 2024-12-22 130105](https://github.com/user-attachments/assets/74a00644-6d57-47ca-9ef3-11abdb228031)

## Resolución de incidencias

De entre todas las incidencias, se decide resolver las siguientes 4:
![Captura de pantalla 2024-12-22 132203](https://github.com/user-attachments/assets/1e84c80e-e965-4751-94a2-9f72c280d41f)

![Captura de pantalla 2024-12-22 132951](https://github.com/user-attachments/assets/e6c4bf4c-3538-4f22-bd8e-b631af03250d)

![Captura de pantalla 2024-12-22 133222](https://github.com/user-attachments/assets/1db25ffb-b66c-4f5f-b2c3-118d00940719)

![Captura de pantalla 2024-12-22 133630](https://github.com/user-attachments/assets/f80bfa07-202d-4193-9bca-687b6f7f5381)


Se puede observar que el esfuerzo estimado para resolver estas incidencias son 20 minutos en total. Por lo tanto, se establece en la tarea de Jira "SCM - ALBERTO FERNANDEZ PALOMO" una estimación original de 20 minutos y se marca como `EN CURSO`.

Para poder realizar los cambios oportunos en el código y reflejarlos en GitHub, se clona el repositorio remoto para trabajar en local. Una vez se resuelvan las incidencias en el repositorio local, se registrarán dichos cambios en el repositorio remoto.

### Resolución de la primera incidencia

![Captura de pantalla 2024-12-22 132203](https://github.com/user-attachments/assets/f9ea6229-aefe-4cd2-87aa-170167336032)

*  Se accede a la página de la incidencia y comprobar donde se encuentra el error:

![Captura de pantalla 2024-12-22 132226](https://github.com/user-attachments/assets/e1e0df13-41e5-4697-85d1-0cb55ee93e1b)

*  Para conocer cómo se resuelve el error, se pulsa en `How` y se accede a la siguiente página:

![Captura de pantalla 2024-12-22 132234](https://github.com/user-attachments/assets/b29e28d1-d426-4351-a607-860c6207a02c)

*  Se abre el archivo del repositorio local.

*  Se elimina el fragmento con un solo hijo.

La corrección se refleja en el siguiente bloque de código:

```
  return (
      <div
        className="section section-image section-login"
        style={{
          backgroundImage: "url(https://media.glamour.es/photos/658ad05932ce8ba0a777a79b/4:3/w_3304,h_2478,c_limit/SERIES%20ANIMADAS%20A.jg)",
          width: "100vw",
          height: "100vh",
        }}
      >
        <Container>
          <Row>
            <Col className="mx-auto" lg="4" md="6">
              <Card className="card-register">
                <h3 className="title mx-auto" style={{ fontWeight: "bold" }} >Bienvenido a Netflix</h3>
                <Form className="register-form" onSubmit={handleSubmit}>
                  <label style={{ fontWeight: "bold" }} >Email
                  <InputGroup className="form-group-no-border">
                    <InputGroupAddon addonType="prepend">
                      <InputGroupText>
                        <i className="nc-icon nc-email-85" />
                      </InputGroupText>
                    </InputGroupAddon>
                    <Input
                      placeholder="Email"
                      type="email"
                      name="email"
                      value={formData.email}
                      onChange={handleChange}
                    />
                  </InputGroup>
                  </label>
                  <label style={{ fontWeight: "bold" }} >Password</label>
                  <InputGroup className="form-group-no-border">
                    <InputGroupAddon addonType="prepend">
                      <InputGroupText>
                        <i className="nc-icon nc-key-25" />
                      </InputGroupText>
                    </InputGroupAddon>
                    <Input
                      placeholder="Password"
                      type="password"
                      name="password"
                      value={formData.password}
                      onChange={handleChange}
                    />
                  </InputGroup>
                  {error && <p style={{ color: 'red' }}>{error}</p>}
                  <Button
                    block
                    className="btn-round"
                    color="danger"
                    type="submit"
                  >
                    Login
                  </Button>
                  <Button
                    block
                    className="btn-round"
                    color="info"
                    onClick={() => navigate("/registro")}
                  >
                    Register
                  </Button>
                </Form>
              </Card>
            </Col>
          </Row>
        </Container>
      </div>
  );
```

De este modo, se resuelve la incidencia.

### Resolución de la segunda incidencia

![Captura de pantalla 2024-12-22 132951](https://github.com/user-attachments/assets/13195eb8-1cf5-4c43-bab2-c7cfb6528dc0)

*  Se accede a la página de la incidencia y comprobar donde se encuentra el error:

![Captura de pantalla 2024-12-22 133003](https://github.com/user-attachments/assets/7f8c198a-b8c8-4764-856c-044b2b4ed723)

*  Se abre el archivo del repositorio local.

*  Se elimina el comentario en el codigo css.

La corrección se refleja en el siguiente bloque de código:

```
    .stats{
        display: inline-block;
        color: $dark-gray;
        font-size: $font-size-small;
        margin-top: 6px;

        i{
            font-size: 16px;
            position: relative;
            text-align: center;
            top: 1px;
            margin-left: 5px;
            margin-top: -1px;
            opacity: .6;
        }
    }
```

De este modo, se resuelve la incidencia.

### Resolución de la tercera incidencia

![Captura de pantalla 2024-12-22 133222](https://github.com/user-attachments/assets/17aa8d68-ac77-4515-a4e2-c5f590fcc79d)

*  Se accede a la página de la incidencia y comprobar donde se encuentra el error:

![Captura de pantalla 2024-12-22 133240](https://github.com/user-attachments/assets/282b815c-2182-470f-9b24-01f54d8ed5f0)

*  Para conocer cómo se resuelve el error, se pulsa en `How` y se accede a la siguiente página:

![Captura de pantalla 2024-12-22 133248](https://github.com/user-attachments/assets/30426ad3-034f-47db-8339-0da394bf20d7)

*  Se abre el archivo del repositorio local.

*  Se procede a incluir el `inputGroup` dentro del `label`.

La corrección se refleja en el siguiente bloque de código:

```
                   <label style={{ fontWeight: "bold" }} >Email
                  <InputGroup className="form-group-no-border">
                    <InputGroupAddon addonType="prepend">
                      <InputGroupText>
                        <i className="nc-icon nc-email-85" />
                      </InputGroupText>
                    </InputGroupAddon>
                    <Input
                      placeholder="Email"
                      type="email"
                      name="email"
                      value={formData.email}
                      onChange={handleChange}
                    />
                  </InputGroup>
                  </label>
```

De este modo, se resuelve la incidencia.

### Resolución de la cuarta incidencia

![Captura de pantalla 2024-12-22 133630](https://github.com/user-attachments/assets/4633e169-a3d5-4783-8ece-dd7c60da9ed7)

*  Se accede a la página de la incidencia y comprobar donde se encuentra el error:

![Captura de pantalla 2024-12-22 133643](https://github.com/user-attachments/assets/ec330fe5-c6aa-4e2d-acb7-accd9e199096)

*  Para conocer cómo se resuelve el error, se pulsa en `How` y se accede a la siguiente página:

![Captura de pantalla 2024-12-22 133652](https://github.com/user-attachments/assets/03bb1ebd-75a8-438f-bf01-eb039a4c87d8)

*  Se abre el archivo del repositorio local.

*  Se modifica el codigo en el objeto user con un ? para la comprobación del if.

La corrección se refleja en el siguiente bloque de código:

```
    if (user?.admin) {
      setIsAdmin(true);
    } else {
      console.log("User is not admin or user data is not available");
    }
```

De este modo, se resuelve la incidencia.


## Ejecución del análisis del proyecto con las incidencias resueltas

Una vez resueltas las incidencias en el repositorio local, se registran las correcciones realizadas en el repositorio remoto y entonces tiene lugar la ejecución automática del análisis en SonarCloud:

![Captura de pantalla 2024-12-22 133949](https://github.com/user-attachments/assets/2dd0c1ba-e579-4b0c-9e61-d80f2844af85)

Al finalizar, se obtiene la calidad del proyecto tras resolver las 4 incidencias al acceder a [https://sonarcloud.io/summary/overall?id=alberfdez1523_proyecto24-gc04&branch=main](https://sonarcloud.io/summary/overall?id=alberfdez1523_proyecto24-gc04&branch=main):

![Captura de pantalla 2024-12-22 132848](https://github.com/user-attachments/assets/a8dc682b-4f9e-4404-99cf-a5c791a1eab3)
![Captura de pantalla 2024-12-22 133504](https://github.com/user-attachments/assets/06463175-4c65-4ec6-acc0-76ace091a1d2)
![Captura de pantalla 2024-12-22 133511](https://github.com/user-attachments/assets/f0a5abe8-2f32-46bb-b152-870d3e3cab0c)
![Captura de pantalla 2024-12-22 133908](https://github.com/user-attachments/assets/6c7fc4a5-7b19-4bed-9a1d-2b91a51eb066)

Como se puede observar al comparar las incidencias actuales con las incidencias que existían anteriormente, se ha producido una mejora debido a la resolución de las 3 incidencias de Maintainability y 1 de Reliability.

El análisis muestra un estado "fallido" debido a que el umbral de cobertura de pruebas para las nuevas líneas de código no alcanza el 80%. Esta situación se da porque las nuevas líneas de código no están cubiertas por pruebas unitarias. Sin embargo, como se puede observar al comparar las incidencias actuales con las incidencias que existían anteriormente, esta falta de cobertura no afecta directamente a la funcionalidad básica del código y se ha producido una mejora debido a la resolución de las 4 incidencias.

Finalmente, se registra en la tarea de Jira "SCM - ALBERTO FERNÁNDEZ PALOMO" el tiempo empleado y la fecha de inicio de esta y se marca como `FINALIZADA`.

# Proceso seguido por Sergio Molano García

## Preparación del proyecto individual

*  En primer lugar, se accede a la página principal este repositorio:

![image](https://github.com/user-attachments/assets/a4316d0f-d602-43b0-a7c4-c91615d16d6b)

*  Se pulsa en `Fork` para hacer una copia del proyecto.

![image](https://github.com/user-attachments/assets/aeac5a59-e06c-4693-9130-a0a3f1da7ae4)

*  Se dejan los valores como vienen establecidos por defecto y se pulsa en `Create fork`


## Gestión del progreso del mantenimiento

Se ha creado una incidencia épica en Jira con el título "Source code maintenance". El objetivo principal de esta tarea es llevar a cabo un análisis exhaustivo del código actual utilizando SonarCloud, identificar los problemas críticos existentes y aplicar las correcciones necesarias para optimizar la calidad del software. A la incidencia se le han añadido las etiquetas MAINTENANCE y SONARCLOUD para facilitar su categorización y seguimiento.

![image](https://github.com/user-attachments/assets/9fd64a42-60ad-474f-8e90-75ffe959ea9e)

*  Se añade una incidencia secundaria dentro de esta.

*  Se la titula como "SCM - Sergio Molano García".

*  Se le añade una descripción, especificando que se trata de la parte correspondiente a Sergio Molano García.

*  Se le asigna a Sergio Molano García

*  Se le asignan las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/b03257c5-b47f-4211-8425-b5634f2c43a2)

## Importación del proyecto en SonarCloud

*  Se accede a [https://www.sonarsource.com/products/sonarcloud/](https://www.sonarsource.com/products/sonarcloud/).

![image](https://github.com/user-attachments/assets/f20a052b-6597-4240-9d70-4f4749ecf2a6)

*  Se pulsa en `Log in` 

![image](https://github.com/user-attachments/assets/2097f9ae-f15e-46cd-90e6-0f1e9e019036)

*  Se pulsa en `GITHUB` y en Authorize SonarQubeCloud

![image](https://github.com/user-attachments/assets/2d725dae-250a-4ca7-918d-fc07ba7024c0)

*  Se pulsa en `Import an organization` y Se pulsa en Semolanog

*  Se marca la opción `Only select repositories`.

*  Se pulsa en `Select repositories`.

*  Se selecciona `semolanog/proyecto24-gc04-sonarcloud`:

![image](https://github.com/user-attachments/assets/8a801c90-9c1b-4063-85c1-670b466cd419)

*  Se dejan los campos `Name` y `Key` como vienen por defecto y se selecciona el plan gratuito, finalmente se pulsa en `Create Organization`

*  En `Choose a plan`, se pulsa en `Select Free`:

Posteriormente en la página principal de SonarQube se pulsa en `Analyze a new project`

![image](https://github.com/user-attachments/assets/4d322dab-3f5e-41bc-bbc2-8c1ef7daad20)

*  Se marca el proyecto `proyecto24-gc04-sonarcloud`y se crea el proyecto, por último se pulsa en Set Up

![image](https://github.com/user-attachments/assets/ccd50853-050b-4c61-ad0f-286334498648)

*  Se marca la opción `Previous version`.

![image](https://github.com/user-attachments/assets/8a9eea6c-8ca4-44c5-964e-679a8f86536b)

*  Se pulsa en `Create project`.

## Configuración del método de análisis del proyecto

*  Se accede a la página [https://sonarcloud.io/project/overview?id=semolanog_proyecto24-gc04-sonarcloud](https://sonarcloud.io/project/overview?id=semolanog_proyecto24-gc04-sonarcloud):

![image](https://github.com/user-attachments/assets/6a03f239-9039-4bb5-be1e-deae78e5c5c6)

*  Se deja el cursor sobre `⚙️`, se pulsa en `Analysis Method`:

![image](https://github.com/user-attachments/assets/bab6c87d-cb30-4a38-94e7-aa33a56c2910)

*  Se pulsa en `With GitHub Actions` y se accede a la siguiente página:

![image](https://github.com/user-attachments/assets/a7d88f24-e6a6-4166-8a97-4364e5bee2cd)

*  Se desmarca la opción `Switch off Automatic Analysis`.

![image](https://github.com/user-attachments/assets/dbb6ec9a-ca01-4a5c-80e0-77c5a5d90aad)

*  Posteriormente, en github, se pulsa sobre `Settings > Secrets > Actions`

![image](https://github.com/user-attachments/assets/0c54bce9-11e4-40f7-b499-97346d1013bf)

*  Se pulsa en `New repository secret`

![image](https://github.com/user-attachments/assets/38855db2-6fc2-4ca0-9d85-560c59b68bb0)

*  Se introduce en `Name` el nombre `SONAR_TOKEN`, en `Secret` el valor del token que se indica en la página de SonarCloud.
 y se pulsa en `Add secret` para añadir el valor del token como un secreto del repositorio.

![image](https://github.com/user-attachments/assets/05bfa736-b3c2-43f8-a07d-6e96e2a621ca)

*  Se vuelve a la página de SonarCloud.

*  Se selecciona `Other (for JS, TS, Go, Python, PHP, ...)` y `Windows`

![image](https://github.com/user-attachments/assets/ef628eec-7559-403c-8e7f-160c966a2b09)
![image](https://github.com/user-attachments/assets/5fb86b1a-13d4-48de-bf3e-061cee96d583)
![image](https://github.com/user-attachments/assets/5cfb9af1-10f9-44d8-9c6f-85c388fa4c87)


## Definición del flujo de trabajo

*  Se accede a la página [https://github.com/semolanog/proyecto24-gc04-sonarcloud](https://github.com/semolanog/proyecto24-gc04-sonarcloud):

*  Se pulsa en `Add file` y en `Create new file`

*  En `Name your file...` se introduce ".github/workflows/build.yml".

*  Se introduce el siguiente contenido en este archivo:

![image](https://github.com/user-attachments/assets/f6fa90d9-579c-4a27-9a71-2273b5bea897)

*  Se pulsa en `Commit changes...` y se introduce "GC04-344 Creation of .github/workflows/build.yml".

![image](https://github.com/user-attachments/assets/056b61e2-8586-40f9-a5f8-fce219b94e9c)

*  Se marca la opción `Commit directly to the main branch` y se pulsa en `Commit changes`

## Configuración de los detalles del análisis

*  Se accede a la página [https://github.com/semolanog/proyecto24-gc04-sonarcloud](https://github.com/semolanog/proyecto24-gc04-sonarcloud):

*  Se pulsa en `Add file` y en `Create new file`, en `Name your file...` se introduce "sonar-project.properties" y posteriormente se introduce este contenido al archivo:

![image](https://github.com/user-attachments/assets/c80fe2a4-404c-4c9b-b560-f9cd0f487284)

*  Se pulsa en `Commit changes...`, en `Commit message` se introduce "GC04-344 Creation of sonar-project.properties" y se marca la opción `Commit directly to the main branch`.

![image](https://github.com/user-attachments/assets/0739d5c1-7899-459d-896c-8494c6564db8)

*  Se pulsa en `Commit changes`.

## Ejecución del primer análisis del proyecto

Al agregar los archivos .github/workflows/build.yml y sonar-project.properties, se verifica que SonarCloud ejecuta automáticamente un análisis inicial. Una vez finalizado, se puede consultar la calidad del proyecto antes de realizar modificaciones accediendo a la siguiente URL:
https://sonarcloud.io/summary/overall?id=semolanog_proyecto24-gc04-sonarcloud&branch=main

![image](https://github.com/user-attachments/assets/50766090-0626-4f61-b51b-9510bdee12f4)

En Issues, se accede a una página en la que se muestra el listado de incidencias existentes:

![image](https://github.com/user-attachments/assets/25dbc051-5e81-44ff-a6d3-e22323b4fe04)

## Resolución de incidencias

De entre todas las incidencias, se decide resolver las siguientes 4:

![image](https://github.com/user-attachments/assets/08c7aeab-698a-4524-b9c5-1583096ba44d)

![image](https://github.com/user-attachments/assets/ed6af5f5-b9b3-4954-bbbd-7cd857ec1672)

![image](https://github.com/user-attachments/assets/fc61bed1-1044-4776-abf5-425ef0699f65)

![image](https://github.com/user-attachments/assets/19a52f43-ae60-4dd6-913b-21bbbda2aa8f)

Se puede observar que el esfuerzo estimado para resolver estas incidencias son 30 minutos, 6 minutos, 1 minutos y 1 minutos respectivamente. Por lo tanto, se establece en la tarea de Jira "SCM – Sergio Molano García" una estimación original de 38 minutos y se marca como EN CURSO.

Para poder realizar los cambios oportunos en el código y reflejarlos en GitHub, se clona el repositorio remoto en Visual Studio Code para trabajar en local. Una vez se resuelvan las incidencias en el repositorio local, se registrarán dichos cambios en el repositorio remoto mediante push.

### Resolución de la primera incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

![image](https://github.com/user-attachments/assets/36b8de43-f74f-4d49-ae89-1a79aaf6185d)

*  Se abre el archivo `proyecto24-gc04-sonarcloud\Django-api\NetflixContent\netflix_content\settings.py` del repositorio local en Visual Studio Code.

*  Se añade la importación de la biblioteca `os` con `import os`.

*  Se sustituye `SECRET_KEY = "django-insecure-0lm3&9_ae724ct_q4513(!aj3csm&f8+9cz_369q6i6a@@zp_&"` por `os.environ["SECRET_KEY"]`.

La corrección se refleja en el siguiente bloque de código:

![image](https://github.com/user-attachments/assets/f6ef2337-42b5-4f55-af34-1204802a6bdc)

De este modo, se resuelve la incidencia ya que esta se producia porque se divulgaba la clave secreta de Django.

En adelante, será necesario configurar la variable de entorno SECRET_KEY antes de iniciar el proyecto. Esto puede hacerse ejecutando el comando:
`export SECRET_KEY="django-insecure-0lm3&9_ae724ct_q4513(!aj3csm&f8+9cz_369q6i6a@@zp_&"`
o agregando la siguiente línea al archivo .env: `SECRET_KEY=django-insecure-0lm3&9_ae724ct_q4513(!aj3csm&f8+9cz_369q6i6a@@zp_&`

### Resolución de la segunda incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  Define a constant instead of duplicating this literal 'The brief summary or synopsis of the content.' 3 times.

![image](https://github.com/user-attachments/assets/39561b05-3ba8-424f-9ee0-7a8a218121f3)

*  Se abre el archivo `Django-api/NetflixContent/content/migrations/0001_initial.py` del repositorio local.

*  Se define la constante `CONTENT_DESCRIPTION_HELP_TEXT = 'The brief summary or synopsis of the content.'`.

![image](https://github.com/user-attachments/assets/9d389e04-7f42-400b-a171-37df74df4e8d)

*  Se reemplaza la cadena `'The brief summary or synopsis of the content.'` por la constante `CONTENT_DESCRIPTION_HELP_TEXT` en el resto del código.

![image](https://github.com/user-attachments/assets/c858c958-1ddc-4ea5-af61-1d5ce30a2cdf)

De este modo, se resuelve la incidencia que se daba porque se duplicaba la cadena `'The brief summary or synopsis of the content.'` a lo largo del código autogenerado por Django.

### Resolución de la tercera incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  `Unexpected duplicate selector ".btn-group.select", first used at line 160`

![image](https://github.com/user-attachments/assets/22b3b69d-ac37-4d9f-ad3d-247422a12868)

*  Se abre el archivo `front.react/src/assets/scss/paper-kit/_buttons.scss` del repositorio local en visual.

*  Había el siguiente código

![image](https://github.com/user-attachments/assets/ca5789cf-7f9c-4a8a-b223-2bb68f817a4f)

![image](https://github.com/user-attachments/assets/d269c43a-3b7c-4dfd-9861-59e82efd3a44)

*  Se debe unir el código y quedaría:

![image](https://github.com/user-attachments/assets/5eb91c34-f975-4ae4-8e0a-3d202bed3c41)

De este modo, se resuelve la incidencia que se daba .btn-group.select estaba repetido.

### Resolución de la cuarta incidencia

*  Se accede a la página en la que se muestra el listado de incidencias existentes.

*  'react' imported multiple times.`

![image](https://github.com/user-attachments/assets/15cbac44-747a-427e-ba14-45844d21078d)

*  Se abre el archivo `front-react/src/views/pages/Registro.js` en el repositorio local en Visual Studio Code.

El problema se encuentra aquí:

![image](https://github.com/user-attachments/assets/ec648e62-c182-415f-98e1-bfcdd8d09645)

ocurre porque se esta importando useEffect y useState desde 'react' en dos líneas diferentes, lo que es innecesario.

Para solucionarlo se va a fusionar en una sola línea para cumplir con las mejores prácticas de código.

![image](https://github.com/user-attachments/assets/793d62ba-070a-46cc-b1c5-211c29e62eab)

Tras realizar estas 4 mejoras del proyecto, se procede a realizar un commit y un push al repositorio remoto.

`git add .`

`git commit -m "GC04-343 - SCM - SERGIO MOLANO GARCÍA commit"`

`git push -u`


## Ejecución del análisis del proyecto con las incidencias resueltas

Tras solucionar las incidencias y hacer los correspondientes pasos para llevar los cambios al repositorio remoto, produce automáticamente la ejecución del análisis en SonarCloud.

![image](https://github.com/user-attachments/assets/3725283c-7294-42da-95fd-e93624d214db)

Al finalizar, se obtiene la calidad del proyecto tras resolver las 4 incidencias al acceder a [https://sonarcloud.io/summary/new_code?id=semolanog_proyecto24-gc04-sonarcloud&branch=main](https://sonarcloud.io/summary/new_code?id=semolanog_proyecto24-gc04-sonarcloud&branch=main):

![image](https://github.com/user-attachments/assets/2bc6c005-392b-4b22-adeb-91f1ced784f6)

El análisis refleja un estado "fallido" debido a que el porcentaje de cobertura de pruebas para las nuevas líneas de código no alcanza el umbral del 80%. Esto ocurre porque las líneas añadidas no están respaldadas por pruebas unitarias. No obstante, al comparar las incidencias actuales con las anteriores, se observa que esta falta de cobertura no compromete la funcionalidad principal del código. Además, se ha logrado una mejora significativa al resolver una incidencia de seguridad y tres incidencias relacionadas con la mantenibilidad.

Si se pulsa en `Activity`, se puede observar la siguiente gráfica reflejando un descenso de las incidencias

Finalmente, se registra en la tarea de Jira "SCM - Sergio Molano García" el tiempo empleado y la fecha de inicio de esta y se marca como `FINALIZADA`.
