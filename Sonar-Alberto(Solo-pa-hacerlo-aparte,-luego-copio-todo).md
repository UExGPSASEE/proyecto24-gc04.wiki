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
