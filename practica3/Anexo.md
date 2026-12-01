# 📚 Anexo de términos y herramientas

## 1. `git stash push` y `git stash pop`

Usé `git stash push` para guardar por un rato la tarea que estaba editando en `pendientes.md`. Así pude cambiar de rama y corregir el README. Cuando regresé, `git stash pop` aplicó el borrador y quitó esa entrada del stash porque pudo recuperarla sin conflicto. Por eso la tarea volvió a aparecer en el archivo y `git stash list` quedó vacío.

## 2. `HEAD` y las marcas de conflicto

Cuando Git marcó el conflicto, me costó ubicar de qué rama venía cada línea. En `pendientes.md`, lo que estaba entre `<<<<<<< HEAD` y `=======` era el cambio de la rama donde yo estaba. Lo que seguía después de `=======` venía de la rama que intentaba fusionar. En el conflicto de los títulos dejé un solo encabezado. En el de las tareas mantuve las dos líneas. En ambos casos quité las marcas y usé `git add` para indicar que el archivo ya estaba resuelto.

## 3. Fusión `fast-forward` y commit de fusión

Al integrar `corrige-readme`, Git mostró `Fast-forward`. `master` podía avanzar directamente al commit que agregaba el autor, porque desde que creé la rama no había hecho otro commit en `master`. Con `version-a` y `version-b` pasó algo distinto. Cada rama tenía su propio cambio de título y, después de resolver el conflicto, Git guardó un commit de fusión. Con `git log --oneline --graph` pude ver dónde se juntaron las dos líneas de trabajo.

## 4. `fetch first` y ramas divergentes

Git rechazó mi `push` porque en GitHub ya estaba el segundo commit de la compañera y mi copia local tenía otro commit con mi tarea. Las dos copias habían avanzado desde el mismo punto, cada una con un cambio distinto. Usé `git pull --no-rebase` para iniciar la fusión, conservé las dos tareas en `pendientes.md` y guardé el resultado. Después pude subirlo porque la fusión ya incluía el commit que estaba en GitHub.

## 5. `origin`, `upstream` y el pull request

En mi copia local de Spoon-Knife, `origin` apuntaba a mi fork y `upstream` al repositorio original. Publiqué mi rama en `origin` y desde ahí abrí el pull request hacia `octocat:main`. GitHub me dejó proponer el cambio, pero la fusión quedó bloqueada porque mi cuenta no tenía permiso de escritura en el repositorio original. También usé `git fetch upstream` para traer las referencias del original y comprobar si mi `main` necesitaba actualizarse.

## 6. Etiqueta anotada y `git pull --ff-only`

Una etiqueta anotada marca un commit y guarda datos como el autor de la etiqueta, la fecha y un mensaje. Para publicar `v1.1`, primero actualicé `master` con `git pull --ff-only`. Esa opción permite avanzar la rama directamente y se detiene si hace falta una fusión local. Después comprobé que el último commit fuera `49d377a`, el de la fusión del pull request. Sobre ese commit creé `v1.1` y la publiqué con `git push origin v1.1`.

