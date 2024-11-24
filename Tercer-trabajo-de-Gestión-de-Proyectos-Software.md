# Configuración inicial

En este proyecto, se ha decidido utilizar _Visual Studio Code_ como entorno de desarrollo integrado (IDE) debido a su ligereza, versatilidad y amplia compatibilidad con herramientas de control de versiones. Siguiendo las pautas indicadas en las sesiones de práctica de la asignatura, se integró la extensión _Jira and Bitbucket (Atlassian Labs)_ para asociar las ramas de _GitHub_ con las tareas previamente definidas en _Jira_, facilitando el seguimiento y la gestión de las tareas del proyecto.

Es importante destacar que _Git_ debía estar instalado previamente en los sistemas de los miembros del equipo, ya que se trata del sistema de gestión de versiones que se integra con GitHub para almacenar y versionar el código de manera remota. Además, es esencial para realizar las operaciones necesarias, tales como la gestión de ramas y la sincronización de cambios en el repositorio.

Para gestionar las ramas de _GitHub_ necesarias para este trabajo, Sergio Molano García, asumiendo el rol de Jefe de Proyecto, comenzó clonando el presente repositorio desde _Visual Studio Code_ y añadiendo las versiones iniciales de los proyectos correspondientes a los microservicios de _Contenidos_, _Usuarios_ y _Recomendaciones_ de la aplicación web.

Una vez realizados estos cambios, los registró localmente y los reflejó en la rama `main` del repositorio remoto:

```
git commit -m "first commit"
git push -u origin main
```

A continuación, continuó con la creación de la rama principal de desarrollo, `develop`, donde se integrarían las nuevas características y los cambios importantes del proyecto:

```
git branch develop
git checkout develop
```

Seguido de esto, creó las ramas correspondientes a cada uno de los casos de uso definidos en _Jira_:

```
git branch CU01
git branch CU02
...
git branch CU16
```

Estas ramas fueron asignadas a las distintas funcionalidades del proyecto, lo que permitió que el equipo trabajara de manera aislada en cada tarea. Esto facilitó la gestión de versiones y minimizó los posibles conflictos al integrar los cambios en la rama `develop`.

# Reparto de tareas

Para garantizar un desarrollo organizado y eficiente, se decidió repartir las tareas entre los miembros del equipo de la siguiente manera:

* Sergio Molano García, informador de los casos de uso `CU01`, `CU02`, `CU03` y `CU04`, se encargaría de reflejar los cambios correspondientes a estos en sus respectivas ramas de _GitHub_.

* Hugo Peña Cantonero, informador de los casos de uso `CU05`, `CU06`, `CU07` y `CU08`, se encargaría de reflejar los cambios correspondientes a estos en sus respectivas ramas de _GitHub_.

* Javier González Béjar, informador de los casos de uso `CU09`, `CU10`, `CU11` y `CU12`, se encargaría de reflejar los cambios correspondientes a estos en sus respectivas ramas de _GitHub_.

* Alberto Fernández Palomo, informador de los casos de uso `CU13`, `CU14`, `CU15` y `CU16`, se encargaría de reflejar los cambios correspondientes a estos en sus respectivas ramas de _GitHub_.

# Proceso de trabajo por casos de uso

## Caso de uso 1

El proceso para cambiar este caso de uso fue el siguiente:

1. Se cambió a la rama correspondiente:
```
git checkout CU01
```
2. Se añadieron los cambios correspondientes al caso de uso `CU01`.
3. Se registraron los cambios localmente:
```
git commit -m "GC04-1 UC01 - User creation commit"
```
4. Se reflejaron los cambios en la rama remota:
```
git push -u origin CU01
```
5. Se cambió a la rama develop para integrar los cambios de la rama `CU01`:
```
git checkout develop
```
6. Se realizó la integración de la rama `CU01` en `develop` sin hacer un avance rápido (`--no-ff`):
```
git merge --no-ff CU01
```
7. Finalmente, los cambios se reflejaron en la rama `develop` del repositorio remoto:
```
git push -u origin develop
```