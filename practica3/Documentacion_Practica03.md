# 💻 PRÁCTICA 3. GIT Y GITHUB

## TECNOLÓGICO NACIONAL DE MÉXICO

### INSTITUTO TECNOLÓGICO DE MILPA ALTA II

**Ingeniería en Sistemas Computacionales**

---

**Alumno:** Rodriguez Ramirez Adrian

**Materia:** Fundamentos de Ingeniería de Software

**Docente:** Diego Alberto Bollas Paredes

**Unidad:** 4

**Fecha:** 1 de diciembre de 2026


**Repositorio del ejercicio:** [Chinitopaka/practica-git](https://github.com/Chinitopaka/practica-git)

---

## 1. Introducción 📚

En esta práctica seguí trabajando con `practica-git`, el repositorio que usé en las dos prácticas anteriores. Primero guardé un cambio incompleto con `git stash` para poder atender otro cambio en una rama distinta. Después provoqué un conflicto para ver cómo muestra Git las dos versiones de un archivo y cómo se guarda la resolución.

También cloné mi repositorio en otra carpeta para simular el trabajo de dos personas. Desde esa segunda copia subí cambios y luego los integré en la primera. Por último, hice un fork de Spoon-Knife, abrí un pull request desde mi copia y usé etiquetas para marcar dos versiones de `practica-git`.

## 2. Desarrollo 🛠️

### 2.1. Guardar y recuperar un cambio con `stash` 📦

Entré a `practica-git`, cambié a `master` y revisé su estado. Al principio aparecía `README.md~` como archivo sin seguimiento. Lo moví fuera del repositorio y volví a ejecutar `git status`. La rama estaba al día con GitHub y el árbol de trabajo quedó limpio.

```bash
git switch master
git pull
git status
```

![Estado inicial del repositorio](capturas/01_estado_inicial.png)

*Figura 1. Rama `master` actualizada y árbol de trabajo limpio.*

Agregué una tarea de prueba a `pendientes.md`. Git mostró el archivo como modificado.

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```

![Borrador sin commit](capturas/02_borrador_sin_commit.png)

*Figura 2. Cambio local en `pendientes.md` antes de guardarlo en el stash.*

Guardé el cambio con `git stash push`. Volví a revisar el estado y el archivo dejó de aparecer como modificado. En `git stash list` salió la entrada `borrador de tareas`.

```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

![Borrador guardado en el stash](capturas/03_borrador_en_stash.png)

*Figura 3. Borrador guardado temporalmente en `stash@{0}`.*

Creé la rama `corrige-readme` para agregar mi nombre al README. Guardé el cambio, regresé a `master` y fusioné la rama. Git hizo un *fast-forward* y `master` avanzó al commit `226b31d`.

```bash
git switch -c corrige-readme
printf '\nAutor: Adrián Rodríguez Ramírez\n' >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

![Corrección del README fusionada](capturas/04_correccion_readme_fusionada.png)

*Figura 4. La corrección del README quedó integrada en `master`.*

Usé `git stash pop` para recuperar el borrador. La tarea volvió a aparecer en el archivo y la lista del stash quedó vacía.

```bash
git stash pop
git status
cat pendientes.md
git stash list
```

![Borrador recuperado](capturas/05_borrador_recuperado.png)

*Figura 5. La tarea volvió a `pendientes.md` después de recuperar el stash.*

Guardé el cambio de la lista en el commit `b3def27` y subí los dos commits a GitHub.

```bash
git add pendientes.md
git commit -m "Agrega tarea pendiente"
git push
git log --oneline -2
```

![Historial después de publicar los cambios](capturas/06_parte_a_publicada.png)

*Figura 6. El historial muestra la tarea y la corrección del README.*

### 2.2. Resolver un conflicto de fusión 🌿

Creé `version-a` y `version-b` desde el mismo punto de `master`. En cada rama cambié la primera línea de `pendientes.md` por un título diferente.

```bash
git switch -c version-a
sed -i '1s/.*/# Lista de pendientes (versión A)/' pendientes.md
git add pendientes.md
git commit -m "Cambia título a versión A"
head -n 1 pendientes.md
```

![Título de la versión A](capturas/07_titulo_version_a.png)

*Figura 7. Commit `b60dd3a` y título guardado en `version-a`.*

```bash
git switch master
git switch -c version-b
sed -i '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md
git add pendientes.md
git commit -m "Cambia título a versión B"
head -n 1 pendientes.md
```

![Título de la versión B](capturas/08_titulo_version_b.png)

*Figura 8. Commit `147bc16` y título guardado en `version-b`.*

Volví a `master` y fusioné la versión A. Al intentar integrar la versión B, Git marcó un conflicto porque ambas ramas habían editado la misma línea.

```bash
git switch master
git merge version-a
git merge version-b
git status
cat pendientes.md
```

![Conflicto entre los dos títulos](capturas/09_conflicto_de_fusion.png)

*Figura 9. Git muestra los dos títulos dentro del bloque en conflicto.*

Abrí el archivo en Nano. Reemplacé el bloque del conflicto por `# Lista de pendientes del proyecto` y conservé las tareas de abajo. Después preparé el archivo y guardé la fusión.

```bash
nano pendientes.md
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph -6
```

![Gráfico del conflicto resuelto](capturas/10_conflicto_resuelto.png)

*Figura 10. El commit `56c7703` une las dos versiones en el historial.*

Eliminé las ramas locales que ya había fusionado y publiqué el resultado. Al final, `git status` mostró que `master` estaba al día con `origin/master`.

```bash
git branch -d version-a version-b
git push
git status
```

![Resolución publicada](capturas/11_resolucion_publicada.png)

*Figura 11. Fusión publicada y árbol de trabajo limpio.*

### 2.3. Simular el trabajo con dos copias 🔄

Cloné el repositorio en `practica-git-companera`. La copia nueva empezó en el mismo commit que tenía publicado en GitHub.

```bash
cd ~
git clone https://github.com/Chinitopaka/practica-git.git practica-git-companera
cd practica-git-companera
git log --oneline -1
```

![Segunda copia clonada](capturas/12_segunda_copia_clonada.png)

*Figura 12. La segunda copia quedó en el commit `56c7703`.*

Desde esa carpeta agregué una tarea y la publiqué en el commit `6bd1c1d`. Después regresé a mi copia original para revisar cómo se veía el cambio desde ahí.

```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add pendientes.md
git commit -m "Compañera: agrega tarea de documentación"
git push
```

![Cambio publicado desde la segunda copia](capturas/13_cambio_companera_publicado.png)

*Figura 13. Envío del primer cambio de la segunda copia a GitHub.*

En la carpeta original todavía tenía `56c7703` como último commit. Con `git fetch` actualicé `origin/master` y con `git log --oneline master..origin/master` pude ver cuál era el commit que me faltaba integrar.

```bash
cd ~/practica-git
git log --oneline -1
git fetch
git log --oneline master..origin/master
```

![Cambio remoto detectado](capturas/14_cambio_remoto_detectado.png)

*Figura 14. El commit de la segunda copia aparece en `origin/master` después del fetch.*

Luego hice `git pull`. Mi rama avanzó a `6bd1c1d` y la tarea apareció en el archivo local.

```bash
git pull
cat pendientes.md
```

![Tarea integrada en la copia original](capturas/15_cambio_companera_integrado.png)

*Figura 15. La tarea de documentación ya aparece en mi lista local.*

Para la segunda prueba, agregué **Tarea de la compañera 2** desde la otra copia y la publiqué. En mi copia original agregué **Tarea mía 2** y traté de subirla antes de actualizar. Git rechazó el envío con `fetch first`, porque las dos copias tenían commits distintos.

```bash
git add pendientes.md
git commit -m "Agrega mi tarea 2"
git push
```

![Push rechazado](capturas/16_push_rechazado.png)

*Figura 16. Git rechazó el envío de mi commit `aa7e537` porque había un cambio pendiente de integrar.*

Ejecuté `git pull --no-rebase` para unir los dos historiales. Las dos tareas se habían agregado al final del mismo archivo y Git las marcó como conflicto.

```bash
git pull --no-rebase
git status
cat pendientes.md
```

![Conflicto entre las dos copias](capturas/17_conflicto_entre_copias.png)

*Figura 17. El archivo muestra mi tarea y la de la segunda copia dentro del conflicto.*

Quité las marcas en Nano, dejé las dos tareas y guardé la fusión. El siguiente `push` sí se completó y publicó `d15b1b4`.

```bash
nano pendientes.md
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
cat pendientes.md
```

![Tareas fusionadas y publicadas](capturas/18_tareas_fusionadas_y_publicadas.png)

*Figura 18. La lista conserva ambas tareas y la fusión quedó publicada.*

### 2.4. Trabajar con un fork y abrir un pull request 🍴

Hice un fork de `octocat/Spoon-Knife` en mi cuenta. En ese repositorio la rama principal era `main`.

![Fork de Spoon-Knife](capturas/19_fork_creado.png)

*Figura 19. Mi copia de Spoon-Knife en GitHub.*

Cloné mi fork y agregué el repositorio original como `upstream`. Con `git remote -v` comprobé las dos direcciones.

```bash
cd ~
git clone https://github.com/Chinitopaka/Spoon-Knife.git
cd ~/Spoon-Knife
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

![Remotos del fork](capturas/20_remotos_del_fork.png)

*Figura 20. `origin` apunta a mi fork y `upstream` apunta al repositorio original.*

Creé la rama `mi-primera-contribucion`, agregué `saludo.txt` y publiqué la rama en mi fork.

```bash
git switch -c mi-primera-contribucion
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

![Contribución publicada](capturas/21_contribucion_publicada.png)

*Figura 21. El commit `65fd852` se publicó en la rama de contribución.*

En GitHub abrí el [pull request #42538](https://github.com/octocat/Spoon-Knife/pull/42538) con `octocat:main` como destino. Pude proponer el cambio desde mi fork. GitHub mostró que la fusión requería permisos de escritura en el repositorio original.

![Pull request al repositorio original](capturas/22_pull_request_al_original.png)

*Figura 22. Pull request abierto desde mi fork hacia `octocat/Spoon-Knife`.*

Para revisar si mi fork tenía cambios pendientes, descargué las referencias de `upstream` e intenté incorporar `upstream/main`. Git indicó que mi rama ya estaba actualizada.

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

![Fork sincronizado](capturas/23_fork_sincronizado.png)

*Figura 23. La rama `main` de mi fork ya estaba al día con el original.*

### 2.5. Publicar la etiqueta `v1.0` 🏷️

Regresé a `practica-git` y marqué el commit `d15b1b4` con la etiqueta anotada `v1.0`. Después la subí directamente a `origin`.

```bash
cd ~/practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag -n
git push origin v1.0
```

![Etiqueta v1.0 publicada](capturas/24_etiqueta_v1_0_publicada.png)

*Figura 24. GitHub recibió la etiqueta `v1.0`.*

### 2.6. Ejercicio final 🚀

Creé la rama `final`. En `README.md` agregué una sección del ejercicio, en `pendientes.md` agregué una tarea para verificar la etiqueta y en `notas.md` dejé apuntes de la práctica. Guardé cada archivo en su propio commit.

```bash
git switch -c final
git add README.md
git commit -m "Documenta el ejercicio final en el README"
git add pendientes.md
git commit -m "Agrega tarea de verificación final"
git add notas.md
git commit -m "Agrega notas de la práctica"
git log --oneline --name-only -3
```

![Tres commits de la rama final](capturas/25_tres_commits_rama_final.png)

*Figura 25. Cada uno de los tres commits muestra el archivo que se modificó.*

Mientras revisaba `notas.md`, agregué un borrador para la publicación de `v1.1` y lo guardé en el stash antes de cambiar de rama.

```bash
git stash push -m "Borrador del ejercicio final"
git stash list
```

![Stash en la rama final](capturas/26_stash_rama_final.png)

*Figura 26. Borrador guardado desde la rama `final`.*

En `master` agregué una tarea urgente a `pendientes.md` y la guardé en el commit `7d5ea44`.

```bash
git switch master
echo "- Revisar pendientes urgentes antes de publicar" >> pendientes.md
git add pendientes.md
git commit -m "Agrega tarea urgente en master"
```

![Cambio urgente en master](capturas/27_cambio_urgente_en_master.png)

*Figura 27. La tarea urgente quedó registrada en `master`.*

Regresé a `final`, recuperé el borrador y comprobé que volvió a aparecer en `notas.md`.

```bash
git switch final
git stash pop
cat notas.md
```

![Borrador final recuperado](capturas/28_borrador_final_recuperado.png)

*Figura 28. La nota sobre `v1.1` volvió al archivo después del `stash pop`.*

Al fusionar `master` dentro de `final`, Git marcó un conflicto porque las ramas habían agregado tareas diferentes al final de `pendientes.md`.

```bash
git merge master
cat pendientes.md
```

![Conflicto en la rama final](capturas/29_conflicto_rama_final.png)

*Figura 29. Git muestra la tarea de verificación y la tarea urgente en el bloque del conflicto.*

Quité las marcas, conservé las dos tareas y guardé la resolución en el commit `42f9200`. En el gráfico pude ver el commit urgente de `master` integrado al historial de `final`.

```bash
nano pendientes.md
git add pendientes.md
git commit -m "Resuelve conflicto del ejercicio final"
git log --oneline --graph -7
```

![Conflicto final resuelto](capturas/30_conflicto_final_resuelto.png)

*Figura 30. La resolución une el trabajo de `final` con el cambio urgente de `master`.*

Terminé de redactar la nota sobre `v1.1`, la guardé en otro commit y subí las dos ramas. Luego abrí el [pull request #2](https://github.com/Chinitopaka/practica-git/pull/2) de `final` hacia `master`.

```bash
git add notas.md
git commit -m "Completa la nota sobre la etiqueta v1.1"
git push origin master
git push -u origin final
```

![Pull request del ejercicio final](capturas/31_pull_request_ejercicio_final.png)

*Figura 31. Pull request abierto para integrar la rama `final`.*

Fusioné el pull request en GitHub. El resultado quedó registrado en `master` con el commit `49d377a`.

![Ejercicio final fusionado](capturas/32_ejercicio_final_fusionado.png)

*Figura 32. El pull request #2 quedó en estado Merged.*

Volví a `master` en Ubuntu y actualicé la rama. Revisé que el último commit fuera `49d377a` antes de crear y publicar la etiqueta `v1.1`.

```bash
git switch master
git pull --ff-only
git log --oneline -1
git tag -a v1.1 -m "Ejercicio final de la práctica 3"
git push origin v1.1
```

![Etiqueta v1.1 publicada](capturas/33_etiqueta_v1_1_publicada.png)

*Figura 33. La etiqueta `v1.1` se publicó después de actualizar `master` al commit de fusión.*

## 3. Conclusiones 📝

Lo que más me ayudó fue ver el conflicto dentro de `pendientes.md`. En el primer caso dejé un solo título. En el segundo tenía que conservar las dos tareas. Con las marcas pude ubicar el bloque que necesitaba editar y después usé `git add` y `git commit` para terminar la fusión.

Al trabajar con las dos copias entendí mejor por qué un `push` puede ser rechazado aunque mi commit esté bien. Ya había otro cambio en GitHub. Con `fetch` pude ver qué faltaba en mi copia y con `pull` pude incorporarlo. También aproveché el `stash` para cambiar de rama y recuperar después la nota que había dejado pendiente.

En Spoon-Knife practiqué cómo proponer un cambio desde mi fork. Para cerrar el ejercicio en `practica-git`, comprobé primero cuál era el último commit de `master` y después publiqué `v1.1` sobre ese resultado.

