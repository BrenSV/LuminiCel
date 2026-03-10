# Manual de Configuración del Entorno Backend

**Versión:** 1.0 (Primera versión)  
**Autor:** BrenSV  
**Fecha:** 2026  
**Estado del documento:** version 1.0. 

Este documento puede evolucionar conforme el entorno del proyecto cambie o se incorporen nuevas herramientas.

---


# Manual de Configuración del Entorno Backend

## Objetivo
Establecer un entorno de desarrollo backend estándar para el equipo utilizando:

- Java (JDK)
- PostgreSQL
- DBeaver
- PowerShell / psql
- Intelij IDEA Ultimate
- Bruno

Este manual permite que **nuevos integrantes del proyecto configuren su entorno desde cero**.

---

# 1. Requisitos

Antes de comenzar asegúrate de tener:

- Sistema operativo **Windows 10 / 11**
- Acceso a internet
- Permisos de instalación de software

Herramientas a instalar:

- Java JDK
- PostgreSQL
- DBeaver
- Intelij IDEA
- Bruno

---

# 2. Instalación de Java (JDK)

### Paso 1
Descargar el **JDK LTS** desde:

https://adoptium.net/temurin/releases/

Instalar la versión **que sea compatible con su equipo** usualmente es la x64.

### Paso 2
Durante la instalación activar:

- Set `JAVA_HOME`
- Add to `PATH`

### Paso 3 — Verificar instalación

Abrir PowerShell y ejecutar:

```bash
java -version
javac -version
echo $env:JAVA_HOME
```

Resultado esperado:

```text
openjdk version "25.x"
javac 25.x
```

---

# 3. Instalación de DBeaver

DBeaver es una herramienta gráfica para administrar bases de datos.

Descargar desde:

https://dbeaver.io/download/

Durante la instalación seleccionar:

- DBeaver Community
- Include Java
- Add Defender Exclusion
- Associate SQL files

### Associate SQL files

Se seleccionó esta opción para que los archivos `.sql`
se abran automáticamente con DBeaver. Pero al final es **opcional**.


### Componentes seleccionados
![DBeaver Components](images/dbeaver_components.png)

DBeaver se utilizará para:

- visualizar tablas de base de datos
- ejecutar consultas SQL
- administrar conexiones a bases de datos

---

# 4. Instalación de PostgreSQL

Descargar PostgreSQL desde:

https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Instalar la versión **17.9**.

---

## 4.1 Selección de componentes

![PostgreSQL Components](images/postgres_components.png)

Seleccionar:

- PostgreSQL Server
- Command Line Tools
- Stack Builder (opcional)

### Sobre pgAdmin

Durante esta instalación **no se seleccionó pgAdmin**.

pgAdmin es la interfaz gráfica oficial para administrar PostgreSQL, sin embargo en este proyecto se utilizará **DBeaver** como herramienta principal para gestionar la base de datos.

DBeaver permite:

- visualizar tablas de base de datos
- ejecutar consultas SQL
- administrar múltiples motores de base de datos
- manejar conexiones de forma gráfica

Por esta razón pgAdmin no es necesario para el entorno base del proyecto.

> Nota: La instalación de **pgAdmin es opcional**.  
> Si algún integrante del equipo prefiere usar la herramienta oficial de PostgreSQL, puede instalarla posteriormente o durante sin afectar la configuración del servidor.

---

## 4.2 Configuración del usuario administrador

Durante la instalación se debe configurar el usuario:

```
postgres
```

Este usuario es el **superusuario de la base de datos**.

Guardar la contraseña en un lugar seguro.

---

## 4.3 Puerto del servidor

PostgreSQL utiliza por defecto:

```
5432
```

![PostgreSQL Port](images/postgres_port.png)

Este puerto será utilizado por:

- DBeaver
- Spring Boot
- aplicaciones backend

---

## 4.4 Configuración del Locale

![PostgreSQL Locale](images/postgres_locale.png)

Se seleccionó:

```
Spanish (Mexico)
```

Esto define reglas de:

- ordenamiento de texto
- comparación de caracteres

---

# 5. Configuración del PATH

Para poder ejecutar comandos de PostgreSQL como `psql`, `pg_dump` y `pg_restore` desde cualquier terminal, es necesario agregar la carpeta `bin` de PostgreSQL al `PATH` del sistema.

---

## 5.1 Verificación inicial

Primero se intentó verificar la instalación con el comando:

```bash
psql --version
```
Sin embargo, si PowerShell muestra un error indicando que psql no era reconocido como comando.
Esto significa que PostgreSQL está instalado, pero su carpeta bin aún no está agregada al PATH.

## 5.2 Verificación manual del ejecutable

Para confirmar que PostgreSQL sí estaba instalado, se ejecutó directamente el archivo `psql.exe` usando su ruta completa:

```
& "C:\Program Files\PostgreSQL\17\bin\psql.exe" --version
```

Si PostgreSQL está correctamente instalado, el resultado será algo similar a:

```text
psql (PostgreSQL) 17.9
```

---

## 5.3 Abrir las variables de entorno

Para agregar PostgreSQL al `PATH` se realizaron los siguientes pasos:

1. Presionar la tecla **Windows**.
2. Escribir en la barra de búsqueda:

```
environment variables
```

3. Seleccionar la opción:

```
Edit the system environment variables
```

4. En la ventana **System Properties**, hacer clic en el botón:

```
Environment Variables
```

---

## 5.4 Editar la variable PATH

Dentro de la sección **System variables**:

1. Buscar la variable llamada:

```
Path
```

2. Seleccionarla y hacer clic en **Edit**.
3. En la nueva ventana hacer clic en **New**.
4. Agregar la siguiente ruta:

```
C:\Program Files\PostgreSQL\17\bin
```

5. Presionar **OK** en todas las ventanas para guardar los cambios.

> ⚠️ Importante:
> No se debe eliminar el contenido existente del `PATH`.
> Solo se debe agregar una nueva entrada con la ruta de PostgreSQL.

Esto permite que Windows pueda encontrar herramientas como:

* `psql`
* `pg_dump`
* `pg_restore`

---

## 5.5 Reiniciar la terminal

Después de modificar el `PATH`, es necesario cerrar la terminal actual y abrir una nueva para que los cambios se apliquen correctamente.

Pasos:

1. Cerrar **PowerShell** o **Command Prompt**.
2. Abrir una nueva terminal.

---

## 5.6 Validación final

Para confirmar que PostgreSQL quedó correctamente agregado al `PATH`, ejecutar nuevamente:

```bash
psql --version
```

El resultado esperado será algo similar a:

```text
psql (PostgreSQL) 17.9
```

Esto confirma que las herramientas de línea de comandos de PostgreSQL ya pueden ejecutarse desde cualquier ubicación del sistema.

```

---

Si quieres, también puedo ayudarte a escribir en Markdown la siguiente sección para que quede igual de clara en tu manual:

**`6. Verificación de PostgreSQL`** (con `psql -U postgres`, `Get-Service`, etc.), que normalmente viene justo después del PATH en documentación técnica.
```


---

# 6. Verificación de PostgreSQL

Abrir PowerShell y ejecutar:

```bash
psql --version
```

Resultado esperado:

```
psql (PostgreSQL) 17.x
```

---

# 7. Conexión a la base de datos

Probar conexión:

```bash
psql -U postgres
```

Si todo funciona aparecerá:

```
postgres=# 
```
*Ingresas las contraseña que ingresaste en la instalación.*

Para salir:

```
\q
```

# 8. Instalación de IntelliJ IDEA

IntelliJ IDEA es el entorno de desarrollo (IDE) utilizado para trabajar con proyectos Java y Spring Boot.

En este proyecto se utilizará **IntelliJ IDEA Ultimate**, el cual puede obtenerse gratuitamente mediante el **JetBrains Student Pack**.

---

# 8.1 Activación del paquete de estudiante

Antes de descargar IntelliJ, se debe activar la licencia de estudiante.

## Paso 1 — Acceder al portal educativo

Entrar al siguiente enlace:

https://www.jetbrains.com/es-es/academy/student-pack/

---

## Paso 2 — Solicitar acceso como estudiante

Seleccionar la opción:


`Solicitar ahora`


JetBrains solicitará verificar que eres estudiante.

Las formas más comunes de verificación son:

- correo institucional universitario
- documento de estudiante
- cuenta académica

---

## Paso 3 — Crear o iniciar sesión en JetBrains

Crear una cuenta o iniciar sesión con una cuenta existente.

Después de la verificación, se activará el **JetBrains Student Pack**, que incluye acceso gratuito a herramientas como:

- IntelliJ IDEA Ultimate
- WebStorm
- PyCharm
- DataGrip
- Rider
- GoLand

---

# 8.2 Descargar IntelliJ IDEA

Una vez activada la licencia, descargar IntelliJ desde:

https://www.jetbrains.com/idea/download/

Seleccionar:


IntelliJ IDEA Ultimate


Sistema operativo:


Windows


Descargar el instalador.

---

# 8.3 Instalación del IDE

Ejecutar el instalador descargado.

Durante la instalación se recomienda seleccionar:

- Create Desktop Shortcut
- Add "bin" folder to PATH
- Add "Open Folder as Project"

Estas opciones facilitan el uso del IDE desde el sistema.

---

# 8.4 Primer inicio del IDE

Una vez finalizada la instalación:

1. Abrir IntelliJ IDEA.
2. Iniciar sesión con la cuenta de JetBrains.
3. El IDE detectará automáticamente la licencia educativa.

Si la licencia está activa, aparecerá como:


Licensed to: Student


---

# 8.5 Verificación de instalación

Para confirmar que IntelliJ funciona correctamente:

1. Abrir IntelliJ.
2. Seleccionar **New Project**.
3. Crear un proyecto Java simple.

El IDE debería detectar automáticamente el **JDK 25**.

---

Perfecto. Te dejo una sección lista para **copiar y pegar en tu documentación Markdown**, empezando desde **9**, con estructura tipo **manual para nuevos integrantes**.

---

# 9. Instalación de Bruno (Cliente para pruebas de API)

## 9.1 Objetivo

Instalar **Bruno**, una herramienta para probar y depurar APIs HTTP (GET, POST, PUT, DELETE, etc.).  
Esta herramienta permite verificar el funcionamiento de los **endpoints del backend desarrollados en Spring Boot**.

El equipo de backend utiliza **Bruno** como cliente de API principal para realizar pruebas durante el desarrollo.

---

## 9.2 ¿Qué es Bruno?

Bruno es un **cliente de APIs open source** que permite:

- Enviar solicitudes HTTP a un servidor
- Probar endpoints REST
- Visualizar respuestas del backend
- Organizar colecciones de requests
- Versionar las pruebas de API mediante **Git**

A diferencia de otras herramientas, Bruno guarda las solicitudes como **archivos dentro del proyecto**, lo que facilita el trabajo en equipo.

---

## 9.3 Requisitos

Antes de instalar Bruno se requiere:

- Sistema operativo **Windows 10 o superior**
- Arquitectura **x64**
- Conexión a internet para descargar el instalador

---

## 9.4 Descarga de Bruno

1. Abrir el navegador web.
2. Ir al sitio oficial de Bruno:


https://www.usebruno.com/downloads



3. En la sección **Windows**, descargar la opción:



    -  Windows x64



> Esta es la versión estándar para equipos con procesadores **Intel o AMD de 64 bits**.

---

## 9.5 Instalación de Bruno

1. Una vez descargado el archivo `.exe`, abrir el instalador.
2. Windows puede mostrar una advertencia de seguridad. Seleccionar:


    - Run / Ejecutar


3. Seguir el asistente de instalación.
4. Aceptar los términos de instalación si se solicitan.
5. Seleccionar la carpeta de instalación (se recomienda dejar la ruta por defecto).
6. Presionar:

    -   Install


7. Esperar a que finalice la instalación.
8. Presionar:


    - Finish

---

## 9.6 Verificación de la instalación

1. Abrir **Bruno** desde el menú de inicio de Windows.
2. Al iniciar la aplicación deberá mostrarse la interfaz principal del cliente de API.

Si la aplicación abre correctamente, la instalación fue exitosa.

---

## 9.7 Uso dentro del proyecto

Bruno se utilizará para:

- Probar endpoints desarrollados en **Spring Boot**
- Verificar respuestas JSON del backend
- Realizar pruebas manuales de API durante el desarrollo

Las colecciones de requests pueden guardarse dentro del repositorio del proyecto para que todo el equipo pueda utilizarlas.

---

## 9.8 Notas

- Bruno es una alternativa ligera a herramientas como **Postman** o **Insomnia**.
- Se eligió esta herramienta porque el **equipo backend del proyecto la utiliza como estándar**.

---

# Resultado