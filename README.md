# Proyecto Git
Repositorio de práctica para aprender Git y GitHub.

<!--
4.3 Estados de los archivos:
- README.md: no rastreado (untracked)
- notas.txt: no rastreado (untracked)
- Ningún archivo está preparado ni confirmado porque aún no se ha hecho git add ni git commit.
-->

## Autor
Adrián Fernández Scott

## Fecha
13/12/2026

## Descripción
Proyecto de práctica para aprender los fundamentos de Git y GitHub: repositorio local, commits, repositorio remoto, ramas y fusiones.

## Flujo de trabajo con rama protegida
1. Crear una rama nueva desde main: `git checkout -b nombre-rama`
2. Hacer cambios y commits en esa rama.
3. Subir la rama: `git push -u origin nombre-rama`
4. Crear un Pull Request en GitHub de la rama hacia main.
5. Revisarlo (si aplica) y pulsar "Merge pull request".
6. Comprobar en GitHub que main contiene los cambios y actualizar el local con `git checkout main` y `git pull`.