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


### DOCUMENTACION PRACTICA 3
<br>

### 5° SEMESTRE
<br>

### JOSE GONZALEZ GUADALUPE NO. C. 241190024 
<br>

### 1 de diciembre de 2026
 </div>
<br>
<div style="page-break-after: always;"></div>

---

## Introducción

En esta práctica trabajé con escenarios reales de control de versiones y colaboración utilizando Git en terminal (Git Bash) y GitHub. 
A diferencia de las prácticas anteriores donde solo hice operaciones básicas en un flujo lineal, aquí aprendí a guardar avances incompletos mediante `git stash` para atender cambios urgentes en otra rama, a provocar y resolver conflictos de fusión cuando dos ramas editan la misma línea de un archivo, a simular el trabajo simultáneo entre dos copias locales de un repositorio manejando rechazos de `push`, a contribuir a un repositorio externo mediante un *fork* y un *Pull Request*, y finalmente a versionar entregas estables con etiquetas (`tag`).

---

## Desarrollo

### Parte A. Guardar cambios a medias con `stash`

 #### Paso 1. Partir de un estado limpio
- Me aseguré de estar en `master`, traer lo último del remoto y verificar que no hubiera cambios pendientes antes de empezar.

```bash
cd practica-git
git switch master
git pull
git status
```
`Resultado obtenido:` git status mostró nothing to commit, working tree clean en la rama master.
![img](img/1..png)
![img](img/2.png)
![img](img/3.png)

 #### Paso 2. Empezar un cambio sin terminarlo

- Agregué una línea de borrador en pendientes.md sin hacer commit para simular un avance incompleto.
```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```
`Resultado obtenido`: pendientes.md apareció marcado como modificado (modified) en el árbol de trabajo

![img](img/4.png)
![img](img/5.png)

 ####  Paso 3. Guardar el trabajo en el stash

 - Guardé mi borrador en el stash con un mensaje descriptivo para limpiar el espacio de trabajo y consulté la lista
 ```bash
git stash push -m "borrador de tareas"
git status
git stash list
 ```
`Resultado obtenido`: El árbol de trabajo volvió a quedar limpio y `git stash list` mostró `stash@{0}: On master: borrador de tareas`.

![img](img/6.png)

#### Paso 4. Atender la urgencia

- Creé la rama `corrige-readme`, agregué mi nombre en `README.md`, confirmé el commit y fusioné el cambio en `master`.
```bash
git switch -c corrige-readme
echo "Autor: GUADALUPE" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

`Resultado obtenido`: La corrección urgente quedó aplicada en `README.md` y fusionada en `master`.

![img](img/7.png)

#### Paso 5. Recuperar tu borrador

- Recuperé mi borrador con `git stash pop`, revisé `pendientes.md`, confirmé el commit y subí los cambios al remoto.
```bash
git stash pop
git status
cat pendientes.md
git add .
git commit -m "Agrega tarea pendiente"
git push
```

`Resultado obtenido`: Regresó la línea pendiente en `pendientes.md`, `git stash list` quedó vacío y ambos commits se subieron a GitHub.

![img](img/8.png)
![img](img/8.1.png)

---

### Parte B. Provocar y resolver un conflicto de fusión

#### Paso 1. Crear dos ramas que parten del mismo punto

- Creé las ramas `version-a` y `version-b` desde `master` y modifiqué la primera línea de `pendientes.md` con títulos distintos en cada una.
```bash
git switch master
git switch -c version-a
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"

git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```

`Resultado obtenido`: Ambas ramas quedaron con su propio commit editando la primera línea de `pendientes.md`.

![img](img/9.png)
![img](img/9.1.png)

#### Paso 2. Fusionar la primera rama (sin problema)

- Regresé a `master` y fusioné `version-a` sin conflictos.
```bash
git switch master
git merge version-a
```

`Resultado obtenido`: Git realizó una fusión limpia de avance rápido (*Fast-forward*).

![img](img/10.png)

#### Paso 3. Fusionar la segunda rama (aquí aparece el conflicto)

- Intenté fusionar `version-b` en `master`, lo que provocó un conflicto de contenido en la misma línea de `pendientes.md`.
```bash
git merge version-b
```

`Resultado obtenido`: Git detuvo la fusión mostrando `CONFLICT (content): Merge conflict in pendientes.md`.

![img](img/11.png)

#### Paso 4. Entender las marcas del conflicto

- Revisé el estado y el contenido de `pendientes.md` para identificar las marcas de conflicto insertadas por Git.
```bash
git status
cat pendientes.md
```

`Resultado obtenido`: Aparecieron los delimitadores `<<<<<<< HEAD`, `=======` y `>>>>>>> version-b` separando ambas versiones del título.

![img](img/12.png)

#### Paso 5. Resolver el conflicto

- Edité `pendientes.md` dejando un único título definitivo (`# Lista de pendientes del proyecto`) y eliminé las marcas `<<<<<<<`, `=======` y `>>>>>>>`.

`Resultado obtenido`: El archivo quedó limpio sin marcas de conflicto pendientes.

![img](img/13.png)

#### Paso 6. Finalizar la fusión

- Agregué `pendientes.md`, confirmé el commit de fusión, revisé el historial gráfico, eliminé las ramas auxiliares y subí los cambios.
```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
git branch -d version-a version-b
git push
```

`Resultado obtenido`: El gráfico de commits mostró la unión de `version-a` y `version-b` en el commit de fusión y el repositorio quedó limpio.

![img](img/14.png)
![img](img/14.1.png)

---

### Parte C. Simular colaboración: dos copias del mismo repositorio

#### Paso 1. Clonar una segunda copia

- Cloné el repositorio en una segunda carpeta local (`practica-git-companera`) para simular el trabajo de otra persona.
```bash
cd ..
git clone https://github.com/GUADALUPE282/practica3.git practica-git-companera
cd practica-git-companera
```

`Resultado obtenido`: Se creó la segunda copia local en la carpeta `practica-git-companera`.

![img](img/15.png)
![img](img/15.1.png)
![img](img/15.2.png)

#### Paso 2. La "compañera" hace un cambio y lo sube

- Desde `practica-git-companera` agregué una tarea a `pendientes.md`, confirmé el commit y lo subí a GitHub.
```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```

`Resultado obtenido`: El cambio de la compañera quedó subido en el repositorio remoto.

![img](img/16.png)

#### Paso 3. Tú todavía no tienes ese cambio

- Regresé a mi carpeta original y revisé los últimos tres commits locales.
```bash
cd ../practica3
git log --oneline -3
```

`Resultado obtenido`: Mi historial local todavía no mostraba el commit nuevo subido por la compañera.

![img](img/17.png)

#### Paso 4. Ver qué hay en el remoto antes de traerlo

- Ejecuté `git fetch` y comparé `master` con `origin/master` para revisar qué había nuevo en el remoto sin tocar mis archivos.
```bash
git fetch
git log --oneline master..origin/master
```

`Resultado obtenido`: Se mostró el commit `Compañera: agrega tarea de documentación` pendiente por integrar.

![img](img/18.png)

#### Paso 5. Traer los cambios

- Descargué e integré los cambios con `git pull` y revisé el contenido de `pendientes.md`.
```bash
git pull
cat pendientes.md
```

`Resultado obtenido`: La tarea agregada por la compañera ya apareció dentro de mi archivo `pendientes.md`.

![img](img/19.png)

#### Paso 6. Un `push` rechazado (muy común)

- Hice commits en ambas carpetas sin actualizar antes la mía, recibí el rechazo `rejected ... fetch first` al hacer `push` y lo resolví con `git pull --no-rebase`.
```bash
# Desde practica-git-companera
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push
```

![img](img/20.png)
```bash
# Desde practica3 (sin pull previo)
cd ../practica3
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```
`Resultado obtenido`: un error rejected..

![img](img/20.1.png)
```bash
# Integración y resolución
git pull --no-rebase
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

`Resultado obtenido`: Tras resolver el conflicto en `pendientes.md`, se conservaron las tareas de ambas copias y el `push` se completó correctamente.

![img](img/20.2.png)

---

### Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

#### Paso 1. Hacer el fork

- Creé un *fork* del repositorio de práctica `octocat/Spoon-Knife` hacia mi cuenta en GitHub (`GUADALUPE282/Spoon-Knife`).

`Resultado obtenido`: El repositorio bifurcado quedó creado bajo mi perfil de GitHub.

![img](img/21.png)

#### Paso 2. Clonar *tu* fork

- Cloné mi *fork* en mi computadora y entré a la carpeta `Spoon-Knife`.
```bash
cd ..
git clone https://github.com/GUADALUPE282/Spoon-Knife.git
cd Spoon-Knife
```

`Resultado obtenido`: Se descargó localmente mi copia de `Spoon-Knife`.

![img](img/22.png)

#### Paso 3. Conectar el repositorio original como `upstream`

- Vinculé el repositorio original de `octocat/Spoon-Knife` bajo el remoto `upstream` y verifiqué los remotos configurados.
```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

`Resultado obtenido`: `git remote -v` mostró tanto `origin` (mi *fork*) como `upstream` (el repositorio original).

![img](img/23.png)

#### Paso 4. Crear una rama y hacer tu aporte

- Creé la rama `mi-primera-contribucion`, generé el archivo `saludo.txt`, confirmé el commit y subí la rama a mi *fork*.
```bash
git switch -c mi-primera-contribucion
echo "Hola, soy GUADALUPE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

`Resultado obtenido`: La rama `mi-primera-contribucion` con el archivo `saludo.txt` quedó publicada en GitHub.

![img](img/24.png)

#### Paso 5. Abrir el Pull Request

- Desde mi *fork* en GitHub abrí la solicitud de extracción (*Pull Request*) apuntando al repositorio original `octocat/Spoon-Knife`.

`Resultado obtenido`: El *Pull Request* quedó abierto con título y descripción en la pestaña correspondiente.

![img](img/25.png)

#### Paso 6. Mantener tu fork actualizado

- Cambié a la rama principal del *fork*, traje las actualizaciones de `upstream`, las fusioné y actualicé mi repositorio en GitHub.
```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

`Resultado obtenido`: Mi copia local y mi *fork* quedaron sincronizados con `upstream`.

![img](img/26.png)

---

### Parte E. Etiquetas (tags) para marcar versiones

- Regresé a mi repositorio `~/practica3`, creé la etiqueta anotada `v1.0` y la publiqué en GitHub.
```bash
cd ~/practica3
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```

`Resultado obtenido`: La etiqueta `v1.0` quedó registrada localmente y visible en GitHub dentro de *Tags / Releases*.

![img](img/27.png)

---

### Sección Final

- Integré todo lo visto en la práctica: creé la rama `final` con tres commits en archivos distintos (`README.md`, `pendientes.md` y `notas.md`), provoqué y resolví un conflicto con `conflicto-final`, usé `git stash` para atender un cambio urgente en `master`, abrí y fusioné el *Pull Request #1* resolviendo el conflicto en `README.md`, y etiqueté el cierre como `v1.1`.
```bash
git switch master
git switch -c final

# 1. Tres commits en archivos distintos
echo "Practica final de git y github" >> README.md
git add README.md && git commit -m "Actualiza descripcion del proyecto"
echo "- Completar práctica final" >> pendientes.md
git add pendientes.md && git commit -m "Agrega pendiente final"
echo "# Notas finales de Git" > notas.md
git add notas.md && git commit -m "Agrega notas finales"

# 2. Conflicto con otra rama y resolución
git switch -c conflicto-final
echo "# Notas finales - rama conflicto" > notas.md
git add notas.md && git commit -m "Cambia titulo en conflicto-final"
git switch final
echo "# Notas finales - rama final" > notas.md
git add notas.md && git commit -m "Cambia titulo en final"
git merge conflicto-final
echo "# Notas finales de Git" > notas.md
git add notas.md && git commit -m "Resuelve conflicto en notas.md"
git branch -d conflicto-final

# 3. Stash para atender cambio urgente en master
echo "Borrador a medias antes del stash" >> notas.md
git stash push -m "borrador notas"
git switch master
echo "Cambio urgente en master" >> README.md
git add README.md && git commit -m "Urgente: actualiza README en master"
git push

git switch final
git stash pop
echo "Terminado." >> notas.md
git add notas.md && git commit -m "Completa notas.md tras stash"

# 4. Pull Request y etiqueta v1.1
git push -u origin final
git switch master
git pull
git branch -d final
git tag -a v1.1 -m "Versión 1.1 final"
git tag
git push origin v1.1
git log --oneline --graph -10
```

`Resultado obtenido`: El *Pull Request #1* quedó combinado en `master`, el historial gráfico mostró todas las ramas y fusiones realizadas, y se publicaron las etiquetas `v1.0` y `v1.1` en GitHub.

![img](img/28.png)
![img](img/28.1.png)
![img](img/28.2.png)
![img](img/28.3.png)
![img](img/28.4.png)
![img](img/28.5.png)
![img](img/28.6.png)

---

## Conclusiones

Con esta práctica comprendí cómo manejar situaciones reales de colaboración en Git y GitHub sin perder trabajo: utilizar `git stash` para pausar cambios incompletos ante urgencias, resolver conflictos de fusión revisando cuidadosamente las líneas en disputa, coordinar cambios entre copias locales con `git fetch` y `git pull`, colaborar en proyectos externos mediante *fork* y *Pull Request*, y versionar entregas estables mediante etiquetas (`v1.0` y `v1.1`).