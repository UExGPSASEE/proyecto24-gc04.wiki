# Proceso seguido por Javier González Béjar

## Preparación del proyecto individual

1. Se accede a la página principal este repositorio:

![image](https://github.com/user-attachments/assets/775c9a01-4ad4-4c6b-ae09-5ae90fefc940)

2. Se pulsa en "Fork" para acceder a la página "Create a new fork":

![image](https://github.com/user-attachments/assets/f3dcc42d-a0f1-4525-bfce-17ed1e2ffbd6)

3. Se dejan los valores como vienen establecidos por defecto.

4. Se pulsa en "Create fork" para crear la copia individual y acceder a ella:

![image](https://github.com/user-attachments/assets/75eb440d-8676-48a1-abd6-c48bdd1266eb)

## Gestión del progreso del mantenimiento

Para gestionar el progreso del mantenimiento del código fuente, se ha creado una incidencia épica en Jira con el nombre "Source code maintenance", a la cual se le ha añadido una descripción indicando que su objetivo es el de realizar un análisis del código existente utilizando SonarCloud, identificar problemas críticos y aplicar correcciones para mejorar la calidad del software. Además, se le han asignado las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/68525f76-5e54-47fc-9c21-b0225f4ffc30)

1. Se añade una incidencia secundaria dentro de esta.

2. Se la titula como "SCM - JAVIER GONZÁLEZ BÉJAR".

3. Se accede a la nueva incidencia.

4. Se le añade una descripción, especificando que se trata de la parte correspondiente a Javier González Béjar.

5. Se le asigna a Javier González Béjar.

6. Se le asignan las etiquetas `MAINTENANCE` y `SONARCLOUD`.

![image](https://github.com/user-attachments/assets/d9494f5a-cfe1-4677-b25a-774e764b931d)

## Configuración del proyecto en SonarCloud

1. Se accede a [https://www.sonarsource.com/products/sonarcloud/](https://www.sonarsource.com/products/sonarcloud/).

![image](https://github.com/user-attachments/assets/d746bf0d-47eb-4635-8ae4-46b819c87879)

2. Se pulsa en "Log in" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/90d7203a-7572-4d97-8e55-9cbf04bf5cea)

3. Se pulsa en "GITHUB" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/b850f50c-7eca-47b5-8fd9-b33065dc0b2d)

4. Se pulsa en "Authorize SonarQubeCloud" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/f957b0c7-2c91-41f3-91b0-0a9da3fd70b8)

5. Se pulsa en "Import an organization" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/6b0d355c-e7bc-4785-89e1-936d447bd1ac)

6. Se pulsa en "jgonzalerj" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/92c0dc67-8e89-4d1c-a81f-186db9449ffd)

7. Se marca la opción "Only select repositories".

8. Se pulsa en "Select repositories".

9. Se selecciona "jgonzalerj/proyecto24-gc04".

![image](https://github.com/user-attachments/assets/171985e5-fe9d-4e38-8825-a16eec99dfb1)

10. Se pulsa en "Install" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/043ac4fd-e7f2-4ed5-90c0-387df24638cd)

11. Se introduce la contraseña en "Password".

12. Se pulsa en "Confirm" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/7e13b763-b2fb-4b7d-a635-a0249f3f174e)

13. Se dejan los campos "Name" y "Key" como vienen por defecto.

14. En "Choose a plan", se pulsa en "Select Free":

![image](https://github.com/user-attachments/assets/f59b135f-2036-4c13-82c3-751b55ceb8a9)
![image](https://github.com/user-attachments/assets/0804b242-652c-41e8-95c2-5d48958b243a)

15. Se pulsa en "Create Organization".

## Creación del token en SonarCloud

1. Se accede a la organización en SonarCloud mediante [https://sonarcloud.io/organizations/jgonzalerj/projects](https://sonarcloud.io/organizations/jgonzalerj/projects).

![image](https://github.com/user-attachments/assets/4e9186c9-4687-4ed1-a5da-27077d8fa1fa)

2. Se pulsa en "Account" (el icono de arriba a la derecha).

![image](https://github.com/user-attachments/assets/a7d7d931-8445-41fe-8abd-bc6f97a60df7)

3. Se pulsa en "My Account" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/2050f5f6-35ba-4487-8dc1-99b939ff801f)

4. Se pulsa en "Security" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/0e8c3e88-9487-4373-ba9c-66d4123322d0)

5. Se introduce en "Enter Token Name" el nombre "SONAR_TOKEN".

6. Se pulsa en "Generate Token" para generar el token, mostrándose un mensaje de confirmación, el valor del token y el nuevo token en "Existing Tokens".

![image](https://github.com/user-attachments/assets/cca37295-1af4-43a8-941d-675f1b77471c)

7. Se guarda el valor del token para más adelante.

## Configuración del token en GitHub

1. Se accede al repositorio en GitHub mediante [https://github.com/jgonzalerj/proyecto24-gc04](https://github.com/jgonzalerj/proyecto24-gc04).

![image](https://github.com/user-attachments/assets/b7527cbb-9653-4d1c-bb74-1ba3fffa3fde)

2. Se pulsa en "Settings" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/1050861e-80e6-48a2-9e05-d1294a47177d)

3. Se pulsa en "Secrets and variables" y en "Actions" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/dedffd00-d678-408c-b760-2a906c46e407)

4. Se pulsa en "New repository secret" para acceder a la siguiente página:

![image](https://github.com/user-attachments/assets/6027ea4f-2d9d-429f-b484-da8057ad614d)

5. Se introduce en "Name" el nombre "SONAR_TOKEN".

6. Se introduce en "Secret" el valor del token generado anteriormente en SonarCloud.

7. Se pulsa en "Add secret" para añadir el valor del token como un secreto del repositorio.

