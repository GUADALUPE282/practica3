<div align="center">
<table style="width:100; border:none;">
    <tr>
    <td align="left" style="border:none; width:20%;">
      <img src="imagenes/logotec.ong.png" width="160" alt="TecNM">
    </td>
    <td align="center" style="border:none; width:60%;">
    </td>
    <td align="right" style="border:none; width:20%;">
      <img src="imagenes/logoit.png" width="90" alt="ITMA II">
    </td>
  </tr>
</table>


# TECNOLOGICO NACIONAL DE MEXICO

## INSTITUTO TECNOLOGICO DE MILPA ALTA ll
<br>

### INGENIERÍA EN SISTEMAS COMPUTACIONALES

<br>
<br>

### FUNDAMENTOS DE INGENIERIA DE SOFTWARE
### DOCENTE. BOLLAS PAREDES DIEGO ALBERTO
<br>


### DOCUMENTACION PRACTICAS1_2
<br>

### 5° SEMESTRE
<br>

### JOSE GONZALEZ GUADALUPE NO. C. 241190024 
<br>

### 30 de noviembre de 2026
 </div>
<br>
<div style="page-break-after: always;"></div>

--- 

## INTRODUCCION

 En este documento se describe el trabajo realizado de las prácticas 1 y 2 en las cuales se utilizaron Git y GitHub para aprender a administrar proyectos y llevar un registro de sus modificaciones.

 Durante las actividades se trabajó desde la terminal y se utilizó `Visual Studio Code` para crear y modificar archivos también se practicaron acciones como preparar cambios, guardar versiones, consultar el historial y trabajar con ramas.

<div style="page-break-after: always;"></div>

---

## DESARROLLO

## Herramientas utilizadas

Para realizar las prácticas se utilizaron los siguientes programas y servicios:

- **`Git`**: herramienta que permite registrar las modificaciones de un proyecto.

- **`GitHub`**: plataforma en línea donde se pueden almacenar y compartir repositorios.

- **`Visual Studio Code`**: editor utilizado para crear y modificar los archivos.

- **`Terminal`**: espacio donde se escribieron los comandos necesarios.

- **`Markdown`**: formato utilizado para elaborar los documentos de la práctica.

## Configuración inicial de Git

Lo primero fue revisar que Git estuviera instalado correctamente en el equipo. 
Para comprobarlo se ejecutó el siguiente comando:

```bash
git --version
```

El comando muestra la versión instalada si aparece un número de versión, significa que Git está disponible para utilizarse.

![Versión de Git](imagenes/cap1.png)

---

# Práctica 1: Tu primer repositorio, de local a GitHub

### Objetivo

Crear un proyecto, guardar varias versiones con commits, revisar el historial y subirlo a GitHub.**Comandos que se usaran**: init, status, add, commit, log, diff, remote, push.

### Requisitos previos:

- Git instalado(**`git --version`** funciona)
- Identidad configurada (**`user.name y user.email`**)
- Cuenta con GitHub con autenticacion lista(token o SSH)

## Paso 1. Creación de la carpeta e iniciar el repositorio

- Se creó una carpeta llamada `practica1_2` que funcionaría como espacio de trabajo para guardar los archivos de las actividades.

```bash
mkdir practica1_2
cd practica1_2
```
![Creación dela carpeta](imagenes/cap2.png)
 
*El primer comando crea la carpeta y el segundo permite entrar en ella desde la terminal.*
  
- Una vez dentro de la carpeta se inició el repositorio local con:
 ```bash
git init
 ```
![Creación del repositorio](imagenes/cap3.png)
*Con esta instrucción Git comienza a controlar los archivos del proyecto se crea una carpeta interna llamada .git donde se almacena la información necesaria para llevar el seguimiento de las versiones.*

## Paso 2. Revisar el estado

- Se ejecutó el siguiente comando:

```bash
git status
```
Este comando permite conocer el estado actual del repositorio identificar la rama.
![Estado inicial](imagenes/cap4.png)

**Resultado:** Se mostró la rama `master` y el mensaje `No commits yet` indicando que todavía no existían commits.

## Paso 3. Creación del primer archivo

- Se generó un archivo llamado `pendientes.md` que contiene una lista de actividades.
Para crearlo desde la terminal se utilizó:
```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```
*`>` permite redireccionar la salida del comando hacia un archivo creándolo si no existe.*

**Resultado:** `pendientes.md` aparece color rojo dentro de la sección `Untracked files` que es archivo sin segumiento.

![Archivo sin seguimiento](imagenes/cap5.png)

## Paso 4. Agregarlo al staging y hacer el primer commit

- Después se preparó el archivo para registrarlo en Git.

```bash
git add pendientes.md
git status
```
*El comando `git add` agrega el archivo al área de preparación esto significa que queda seleccionado para incluirse en el siguiente registro de cambios.*

![Archivo preparado](imagenes/cap6.png)

**Resultado:** El archivo apareció en color verde dentro de la sección `Changes to be committed`.

- se hace el primer `commit`
```bash
git commit -m "Crea lista de pendientes"
```
*El comando `git commit` permite registrar una versión de los cambios preparados.
La opción `-m` permite agregar un mensaje descriptivo.*
 
![Primer commit](imagenes/cap7.png)

## Paso 5. Hacer un segundo cambio

- Añade nuevas líneas de contenido al archivo existente:`pendientes.md`.

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
```
El operador `>>` permite agregar contenido al final de un archivo sin eliminar la información existente.
Posteriormente, se revisaron las modificaciones mediante:

```bash
git diff
```
**Resultado:** Las dos líneas nuevas se muestran precedidas por un signo `+` en color verde.

![Diferencias del archivo](imagenes/cap8.png)

- Para guardar las modificaciones se utilizaron los siguientes comandos:

```bash
git add .
git commit -m "Agrega dos tareas a la lista"
```

**Resultado:** Se registró un segundo commit con las modificaciones realizadas.

![Segundo commit](imagenes/cap9.png)

## Paso 6. Un tercer commit con un archivo nuevo

- Creé el archivo README.md para documentar el proyecto y lo guardé con un nuevo commit:

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```
*El archivo README.md se utiliza comúnmente para presentar información relacionada con un proyecto, como su descripción, objetivos e instrucciones.*

**Resultado:** Se creó un tercer commit que contiene el archivo README.md.

![Tercer commit](imagenes/cap10.png)

## Paso 7. Revisar el historial

- Para consultar los cambios registrados se utilizó:

```bash
git log --oneline
```
El comando `git log` permite consultar el historial de commits.  

**Resultado:**  Me mostró las tres líneas correspondientes a mis tres commits ordenadas del más reciente al más antiguo:
**`5994f79 Agrega README`**
**`fac55d7 Agrega dos tareas a la lista`**
**`c5b80f5 Crea lista de pendientes`**
 
![Historial de commits](imagenes/cap11.png)

## Paso 8. Crear el repositorio en GitHub

1. Entré a mi cuenta en `github.com.`
2. Hice clic en `New` para crear un repositorio nuevo.
3. Le puse el nombre `practica1_2.`
4. Lo dejé completamente vacío (sin README ni .gitignore) para evitar conflictos al subir mi repositorio local.
5. Hice clic en Create repository.

![Creación del repositorio remoto](imagenes/cap12.png)

## Paso 9. Conectar y subir

- Vinculé mi carpeta local con el repositorio remoto usando la URL de mi cuenta y subí los cambios:
```bash
git remote add origin https://github.com/TU-USUARIO/practicas1_2.git
git remote -v
git branch -M master
git push -u origin master
```
`git remote add origin`: establece la dirección del repositorio remoto.
`git remote -v`: muestra los repositorios remotos configurados.
`git branch -M master`: establece el nombre de la rama principal como master.
`git push`: envía los commits locales al repositorio remoto.
`-u`: establece la relación de seguimiento entre la rama local y la remota.

![Conexión con GitHub](imagenes/cap13.png)

![Archivos publicados](imagenes/cap14.png)

- Al recargar mi repositorio en `GitHub` aparecieron mis archivos pendientes.md y README.md junto con el historial completo de mis 3 commits.
![Archivos publicados](imagenes/cap15.png)

## EXTRA. Creación del archivo .gitignore

 - Creé un archivo `.gitignore` para ignorar archivos `*.log` y una carpeta `secretos/.` hice la prueba creando un `prueba.log`, verifiqué con `git status` que Git lo ignorara por completo.  

```bash
echo "*.log" > .gitignore
echo "secretos/" >> .gitignore
touch prueba.log
git status
```
![Funcionamiento de gitignore](imagenes/cap16.png)
![Funcionamiento de gitignore](imagenes/cap17.png)
![Funcionamiento de gitignore](imagenes/cap18.png)
![Funcionamiento de gitignore](imagenes/cap19.png)
**Resultado:** El archivo prueba.log no apareció entre los archivos sin seguimiento, debido a las reglas establecidas.

 - y finalmente subí el `.gitignore` con commit y push.

```bash
git add .gitignore
git commit -m "Agrega archivo gitignore"
git push
```

![Funcionamiento de gitignore](imagenes/cap20.png)
![Funcionamiento de gitignore](imagenes/cap21.png)

---

# Práctica 2: Ramas y Pull Request

## Objetivo

Simular el flujo de trabajo real: crear una rama, hacer cambios, subirla a github, abrir un Pull Request y fusionarlo.
- **Comandos que utilicé**: switch, branch, push, pull, merge, restore, revert.

## Paso 1.Asegurar que este actualizado

- Me aseguré de estar en master y de tener la última versión antes de empezar:
```bash
git switch master
git pull
```
`git switch` permite cambiar entre ramas
`git pull` permite obtener e integrar los cambios del repositorio remoto.

**Resultado:** Already up to date..

![Actualización del repositorio](imagenes/1prac2.png)

## Paso 2. Crear una nueva rama

- Creé y me cambié a una nueva rama para trabajar la rama llamada `agrega-seccion-metas`.

```bash
git switch -c agrega-seccion-metas
git branch
```
**Resultado:**  La lista de ramas mostrando `master y` `* agrega-seccion-metas` confirmando que ya estaba trabajando sobre la nueva rama.

![Creación de la rama](imagenes/2prac2.png)

## Paso 3.  Hacer cambios en la rama

- Agregué una sección de metas dentro de mi archivo README.md:

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
```
![Modificaciones en la rama](imagenes/3prac2.png)

- Revisé mis cambios y los guardé en la rama:

```bash
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
```

**Resultado:** Se registró un commit con las modificaciones realizadas exclusivamente en la rama secundaria.

![Modificaciones en la rama](imagenes/4prac2.png)

## Paso 4. Comprobar que master no cambio

- Regresé temporalmente a `master` para comprobar que mi rama principal seguía intacta:

```bash
git switch master
cat README.md
```
`cat` permite visualizar el contenido de un archivo desde la terminal.

**Resultado:** El archivo README.md en master no tenía la sección de metas.

![Contenido de master](imagenes/5prac2.png)

- Despues volví a mi rama de desarrollo para confirmar que ahí sí estaban los cambios:

```bash
git switch agrega-seccion-metas
cat README.md
```
**Resultado:** Apareció correctamente la sección "Metas".

![Contenido de la rama secundaria](imagenes/6prac2.png)

## Paso 5. Subir la rama a GitHub

- Publiqué mi nueva rama en el repositorio remoto:

```bash
git push -u origin agrega-seccion-metas
```

**Resultado:** La rama secundaria y sus modificaciones fueron enviadas al repositorio remoto.

![Publicación de la rama](imagenes/7prac2.png)

## Paso 6. Abrir el Pull Request
 
 1. Entré a mi repositorio en GitHub y presioné el botón `"Compare & pull request".`
 2. Verifiqué que los cambios fueran de compare: `agrega-seccion-metas` hacia base: `master.`
3. Le puse como título `Agrega sección de metas` y escribí una breve descripción.
4. Hice clic en `Create pull request` y revisé en la pestaña `Files changed` que las líneas agregadas se vieran en verde.

**Resultado:** Se creó una solicitud para incorporar los cambios de la rama secundaria a la rama principal.

![Creación del Pull Request](imagenes/8prac2.png)
![Creación del Pull Request](imagenes/9prac2.png)

## Paso 7. Fusionar (merge)

1. Hice clic en Merge pull request y confirmé con Confirm merge.
2. Presioné Delete branch para limpiar la rama remota en GitHub una vez fusionada.

La operación merge permite integrar los cambios realizados en una rama dentro de otra.

**Resultado:** Las modificaciones de la rama agrega-seccion-metas fueron incorporadas a la rama master.

![Fusión de las ramas](imagenes/10prac2.png)

![Fusión de las ramas](imagenes/11prac2.png)

## Paso 8. Actualizar tu copia local

- Volví a mi rama master local descargué los cambios fusionados y borré la rama local que ya no necesitaba:

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```
`git branch -d` permite eliminar una rama local cuando sus modificaciones ya fueron integradas.

**Resultado:** Mi historial en master ya mostraba el commit con la sección de metas y la rama local quedó eliminada.

![Actualización y eliminación de la rama](imagenes/12prac2.png)

## Paso 9. Practicar como deshacer errores

- Para probar cómo recuperar el proyecto ante equivocaciones agregué una línea errónea a propósito en pendientes.md:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
```
![Restauración del archivo](imagenes/13prac2.png)

- Posteriormente, se utilizó:
Probé descartar la modificación directamente del directorio de trabajo

```bash
git restore pendientes.md
git status
```
`git restore` permite descartar modificaciones locales de un archivo que todavía no han sido preparadas.

**Resultado:** Se eliminó el texto equivocado y se recuperó el contenido anterior del archivo y salio `nothing to commit, working tree clean` indica que no existen cambios pendientes de registrar.

![Restauración del archivo](imagenes/14prac2.png)

- Reversión de cambios mediante git revert

Volví a introducir el error, pero esta vez lo guardé con un commit para practicar cómo revertirlo sin borrar el historial:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
git log --oneline
git revert HEAD
```
`HEAD` hace referencia a la posición actual dentro del historial de Git.
`git revert` genera un nuevo commit que revierte las modificaciones realizadas en un commit anterior, sin eliminarlo del historial.
![Restauración del archivo](imagenes/15prac2.png)

- Verifiqué cómo quedó el historial, revisé el archivo  

```bash
git log --oneline
cat pendientes.md
```

**Resultado:**  Se creó un nuevo commit `"Revert ..."` que anuló el error y `pendientes.md` quedó limpio nuevamente.

![Reversión del commit](imagenes/16prac2.png)

Finalmente subí todo a GitHub:

```bash
git push
```

![Publicación de los cambios finales](imagenes/17prac2.png)

## Punto de control

Para verificar que todo el flujo de ramas, fusión y corrección de errores quedó bien aplicado, revisé lo siguiente:

- **Pull Request cerrado y fusionado:** Entré a la sección de solicitudes de extracción cerradas en GitHub y comprobé que el PR `#1` (*Agrega sección de metas al README*) quedó marcado como fusionado.
- **Archivo `README.md` actualizado en la rama principal:** Revisé la vista del repositorio en la rama principal (`maestro` / `master`) y verifiqué que el `README.md` ya muestra la sección **Metas** con los puntos agregados.
- **Historial con el error y su `revert`:** Revisé el detalle del commit de reversión (`eda684c`, *Revertir "Agrega texto por error"*) para confirmar que el cambio equivocado quedó revertido sin perder el registro en el historial.

![Resultado final en GitHub](imagenes/18prac2.png)
![Resultado final en GitHub](imagenes/19prac2.png)
---

# Conclusión

en conclusion creo que  aprendí a utilizar `Git` y `GitHub` para llevar un control de las modificaciones realizadas dentro de un proyecto, la diferencia práctica entre trabajar de forma local con Git y colaborar o revisar cambios en la nube con GitHub, así como a ganar seguridad al documentar y verificar cada paso del proceso .

tambienfue conocer la diferencia entre git restore y git revert ya que ambos permiten corregir errores, pero funcionan de manera diferente dependiendo de si los cambios ya fueron registrados mediante un commit.

 

---

 
