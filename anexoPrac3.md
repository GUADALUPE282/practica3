- **Git Stash (`git stash`)**: Almacenamiento temporal interno de Git donde guardo cambios sin terminar del directorio de trabajo y del área de preparación (`staging area`) sin necesidad de crear un commit incompleto. Me permite dejar limpio mi espacio de trabajo para cambiar de rama o atender un pendiente urgente, y después recuperar esos cambios con `git stash pop`.

- **Conflicto de fusión (`Merge Conflict`)**: Situación que ocurre cuando intento unir dos ramas (`git merge` o `git pull`) que modificaron exactamente las mismas líneas de un mismo archivo. Git detiene la fusión e inserta los delimitadores `<<<<<<<`, `=======` y `>>>>>>>` dentro del archivo para que decida manualmente qué líneas conservar antes de confirmar el commit.

- **Fusión Fast-Forward (`Avance rápido`)**: Tipo de fusión directa que Git ejecuta cuando la rama destino no ha recibido ningún commit nuevo desde que creé la rama que voy a integrar; en lugar de generar un commit extra de unión, Git simplemente avanza el puntero de la rama destino.

- **`git fetch` vs. `git pull`**: `git fetch` descarga los commits, ramas y etiquetas nuevas desde el repositorio remoto hacia mis referencias remotas (`origin/master`) sin alterar mis archivos locales, mientras que `git pull` descarga e integra directamente esos cambios en mi rama activa.

- **Fork (`Bifurcación`)**: Copia completa e independiente de un repositorio de GitHub dentro de mi propia cuenta, utilizada para trabajar o proponer cambios en proyectos externos donde no tengo permisos directos de escritura.

- **Remoto `upstream`**: Alias que se asigna por convención al repositorio original desde el cual hice un *fork* (mientras `origin` apunta a mi copia), permitiendo traer actualizaciones del proyecto base con `git fetch upstream`.

- **Pull Request (`Solicitud de extracción`)**: Petición formal en GitHub para que los cambios realizados en una rama o en un *fork* sean revisados y fusionados dentro de otra rama o repositorio destino, verificando antes que no existan conflictos.

- **Etiquetas anotadas (`git tag -a`)**: Referencias fijas que apuntan a un commit específico para marcar versiones estables (como `v1.0` y `v1.1`), almacenando el nombre de quien las creó, la fecha y un mensaje descriptivo.

- **Git Bash (`UCRT64 / MINGW64`)**: Aplicación para Windows que ofrece una terminal estilo Unix junto con las herramientas de línea de comandos de Git, permitiendo ejecutar comandos como `ls`, `cat`, `sed`, `grep` y `git` desde consola o dentro de Visual Studio Code.