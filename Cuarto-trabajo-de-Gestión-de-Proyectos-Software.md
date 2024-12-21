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

## Primera ejecución mediante GitHub Actions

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

*  Se accede a la página [https://github.com/jgonzalerj/proyecto24-gc04](https://github.com/jgonzalerj/proyecto24-gc04):

![image](https://github.com/user-attachments/assets/d98c82b4-d534-4526-81dd-4a1b931cd251)






