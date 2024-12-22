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

## Definición del flujo de trabajo

*  Se accede a la página [https://github.com/alberfdez1523/proyecto24-gc04](https://github.com/alberfdez1523/proyecto24-gc04):

![Captura de pantalla 2024-12-22 125411](https://github.com/user-attachments/assets/5ed9e21e-f200-4b82-a9ea-f448bd9b8c8c)

*  Se pulsa en `Add file` y en `Create new file` y se crean los siguientes archivos:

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

![Captura de pantalla 2024-12-22 125537](https://github.com/user-attachments/assets/210a5a83-51d1-4b6c-9898-c13dd9476370)

*  Se pulsa en `Commit changes`.

*  build.yml:

*  En `Name your file...` se introduce ".github/workflows/build.yml".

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

![Captura de pantalla 2024-12-22 125845](https://github.com/user-attachments/assets/d453833d-b9cb-422f-96c9-c083278a86c9)

*  Se pulsa en `Commit changes`.

## Ejecución del primer análisis del proyecto

Al añadir los archivos `.github/workflows/build.yml` y `sonar-project.properties`, se comprueba que en SonarCloud se ejecuta automáticamente el primer análisis. Al finalizar, se obtiene la calidad del proyecto antes de realizar ningún cambio:

![Captura de pantalla 2024-12-22 130105](https://github.com/user-attachments/assets/9a931460-e479-44ac-95d7-2855cdbf376a)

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

Como se puede observar al comparar las incidencias actuales con las incidencias que existían anteriormente, se ha producido una mejora debido a la resolución de una incidencia de seguridad y 3 incidencias de mantenibilidad.

Si se pulsa en `Activity`, se puede observar la siguiente gráfica reflejando un descenso de las incidencias de 199 a 195:

![image](https://github.com/user-attachments/assets/21c4cef2-9675-4b1e-a072-446296ed2f02)

Finalmente, se registra en la tarea de Jira "SCM - JAVIER GONZÁLEZ BÉJAR" el tiempo empleado y la fecha de inicio de esta y se marca como `FINALIZADA`.
