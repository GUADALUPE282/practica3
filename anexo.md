- **Repositorio local (.git)**: Es una carpeta oculta que se crea dentro del proyecto al ejecutar git init. Allí es donde Git almacena toda la base de datos del historial de cambios, configuraciones y referencias del proyecto.

- **Archivos sin seguimiento (Untracked files)**: Son archivos nuevos que creé en mi carpeta (pendientes.md o README.md) que Git detecta en el disco, pero que todavía no forman parte del control de versiones hasta que los agrego por primera vez con git add.

- **Área de preparación (Staging Area o Index)**: Es una zona intermedia entre mi carpeta de trabajo y el historial definitivo. Cuando uso git add, coloco los archivos en esta área para elegir exactamente qué cambios quiero incluir en la siguiente "foto" o commit.

- **Commit y Hash SHA-1**: Un commit es una captura del estado de los archivos en un momento dado. Cada commit recibe un identificador único generado mediante un algoritmo criptográfico (como 1f6a2cc), lo que garantiza la integridad del historial.

- **Inspección de diferencias (git diff)**: Herramienta integrada en Git que compara línea por línea el estado actual de mis archivos modificados contra el último commit guardado, mostrando con + en verde lo agregado y con - en rojo lo eliminado.

- **Archivo .gitignore**: Archivo de configuración en texto plano donde defino patrones (como *.log o secretos/) para indicarle a Git qué archivos temporales, sensibles o innecesarios debe ignorar por completo.

- **Repositorio remoto (origin)**: Es la copia del proyecto alojada en un servidor en la nube (GitHub). Por convención, Git asigna el alias origin a la dirección URL del repositorio remoto principal cuando lo vinculo con git remote add.

- **SSH (Secure Shell)**: Protocolo criptográfico que autentica mi equipo ante GitHub mediante un par de llaves (pública y privada) sin pedir contraseña en cada envío.

- **HTTPS con Token Personal (PAT)**: Conexión web cifrada que utiliza un token generado en GitHub como credencial de acceso en lugar de la contraseña tradicional de la cuenta.

 

Anexo 2: Práctica 2

- **Rama (Branch)**: Es una línea de desarrollo independiente que apunta a un commit específico. Al crear la rama agrega-seccion-metas con git switch -c, pude trabajar en cambios nuevos manteniendo completamente aislada e intacta la rama principal (master / maestro).

- **Solicitud de extracción (Pull Request o PR)**: Es una funcionalidad propia de plataformas como GitHub (no forma parte de Git local). Permite proponer que los cambios hechos en una rama secundaria sean revisados y aprobados antes de integrarse a la rama principal.

- **Fusión (Merge)**: Es la operación mediante la cual se combinan los cambios y el historial de una rama secundaria dentro de otra (por ejemplo, integrar agrega-seccion-metas hacia master desde GitHub).

- **git fetch** descarga los cambios nuevos desde GitHub hacia mi repositorio local sin modificar todavía mis archivos de trabajo.

- **git pull** realiza dos pasos en uno: descarga los cambios remotos (fetch) y los fusiona automáticamente (merge) en mi rama actual.

**Puntero HEAD:** Es una referencia interna que le indica a Git en qué commit o rama me encuentro posicionado actualmente. Cuando ejecuté git revert HEAD, Git utilizó este apuntador para saber cuál fue el último commit realizado y revertirlo.

- **Descarte local (git restore)**: Comando moderno de Git diseñado para deshacer cambios en los archivos de trabajo que todavía no han sido confirmados en un commit, devolviéndolos al estado exacto del último commit.

- **Reversión segura (git revert):** A diferencia de git reset (que borra commits del historial), git revert deshace los efectos de un commit anterior creando un nuevo commit con los cambios inversos. Esto es fundamental en repositorios compartidos porque corrige errores sin reescribir ni destruir el historial público.
