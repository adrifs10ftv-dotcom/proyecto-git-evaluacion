# Proyecto Git
Repositorio de práctica para aprender Git y GitHub.

## Autor
Adrián Fernández Scott

## Fecha
13/12/2026

## Descripción
Proyecto de práctica para aprender los fundamentos de Git y GitHub: repositorio local, commits, repositorio remoto, ramas, fusiones y protección de ramas.

**Repositorio:** https://github.com/adrifs10ftv-dotcom/proyecto-git-evaluacion

---

## 3. Control de versiones y fundamentos

### 3.1 Cuestionario teórico
**¿Qué problema resuelve un sistema de control de versiones?**
Registra los cambios de los archivos a lo largo del tiempo. Así se puede volver a versiones anteriores, ver quién cambió qué y cuándo, y trabajar en equipo sin perder trabajo.

**Local, centralizado y distribuido:**
- *Local:* las versiones se guardan en una base de datos en el propio ordenador.
- *Centralizado* (CVS, SVN): un único servidor guarda todo el historial y los usuarios descargan solo la última versión. Si el servidor falla, nadie puede trabajar.
- *Distribuido* (Git): cada usuario tiene una copia completa del repositorio con todo el historial.

**¿Por qué Git es distribuido?** Al clonar un repositorio se descarga el historial completo. Se puede trabajar sin conexión, y cualquier copia sirve para restaurar el servidor.

**Instantáneas vs. diferencias:** en cada commit, Git guarda una "foto" del estado de todos los archivos, en vez de solo los cambios respecto a la versión anterior. Si un archivo no cambia, guarda un enlace al anterior.

**Ventajas de Git:** casi todas las operaciones son locales y rápidas, garantiza la integridad con hashes SHA-1, las ramas son muy ligeras y es difícil perder información.

### 3.2 Configuración inicial
Comandos ejecutados: `git --version`, `git config --global user.name`, `git config --global user.email` y `git config --list` (ver captura en la entrega).

---

## 4. Repositorio local y ciclo de vida

### 4.1 Creación del proyecto
Al ejecutar `git init` aparece la carpeta oculta **`.git`**. En ella Git guarda todo lo necesario para el control de versiones: historial de commits, ramas, configuración y área de preparación. Sin ella, la carpeta no sería un repositorio.

### 4.3 Estados de los archivos
<!--
4.3 Estados de los archivos:
- README.md: no rastreado (untracked)
- notas.txt: no rastreado (untracked)
- Ningún archivo está preparado ni confirmado porque aún no se ha hecho git add ni git commit.
-->
(Respuesta en comentario dentro del código del README.)

### 4.4 Área de preparación
Tras `git add README.md`, en staging solo está **README.md**. **notas.txt** no está, porque sigue sin rastrear.

### 4.5 Primer commit
**¿Qué guarda un commit?** Una instantánea de los archivos que había en el área de preparación, junto con el autor, el email, la fecha, el mensaje y una referencia al commit anterior. Todo queda identificado por un hash único.

**¿Por qué es importante el mensaje?** Explica qué cambio se hizo y por qué, de modo que el historial se entienda sin revisar el código.

### 4.7 Historial de cambios
**¿Qué muestra cada commit?** El hash, el autor y su email, la fecha y el mensaje. `git log --oneline` lo resume en el hash abreviado y el mensaje.

**¿Qué es el hash?** Un identificador SHA-1 de 40 caracteres calculado a partir del contenido del commit. Es único y garantiza la integridad de los datos.

**¿Por qué el historial es inmutable?** Cada commit incluye el hash de su commit padre. Si se modificara uno antiguo, cambiarían su hash y el de todos los posteriores, así que cualquier alteración se detecta.

---

## 5. Repositorio remoto con GitHub

### 5.2 Conexión local–remoto
**¿Qué es origin?** Es el nombre por defecto del repositorio remoto, un alias de la URL de GitHub.

**¿Qué significa -u?** Establece `origin/main` como rama de seguimiento (*upstream*) de `main`. Después basta con `git push` o `git pull`, sin indicar remoto ni rama.

---

## 6. Ramas y fusiones

### 6.1 Creación de ramas
**¿Qué representa una rama?** Es un puntero móvil a un commit que permite desarrollar una línea de trabajo independiente sin afectar a la rama principal.

**¿Por qué Git las crea tan rápido?** Porque crear una rama solo implica crear un pequeño archivo con el hash del commit al que apunta. No se copian los archivos del proyecto.

### 6.3 Fusión de ramas
**Tipo de merge:** *fast-forward*. Como `main` no tenía commits nuevos desde que se creó `desarrollo`, Git solo avanzó el puntero de `main` hasta el último commit de `desarrollo`, sin crear un commit de fusión.

**¿Por qué no hubo conflictos?** Porque solo se modificó una de las dos ramas. Los conflictos aparecen cuando ambas cambian las mismas líneas de forma distinta.

---

## 7. Protección de la rama main

### 7.1 Configuración
Regla aplicada a `main`: **Require a pull request before merging** (sin aprobaciones obligatorias) y **Do not allow bypassing the above settings** (ver captura en la entrega).

### 7.2 Análisis de las opciones de protección
- **Obligación de usar Pull Requests:** impide subir cambios directamente a la rama. Todo cambio debe llegar desde otra rama mediante un PR.
- **Requerimiento de revisiones:** exige un número mínimo de aprobaciones antes de poder fusionar.
- **Restricción de quién puede aprobar:** solo cuentan las aprobaciones de ciertas personas, como los *Code Owners* o usuarios con permisos concretos.
- **Descartar aprobaciones obsoletas:** si se suben nuevos commits a un PR ya aprobado, las aprobaciones se anulan y hay que revisarlo de nuevo.

### 7.3 Selección de revisores
**Opción elegida:** exigir Pull Request **sin requerir revisiones**.

**Justificación:** es un proyecto académico individual y GitHub no permite aprobar tu propio PR. Si se exigiera revisión, nunca se podría fusionar. Aun así, obligar a usar PR protege `main` y sigue un flujo profesional.

- **Requerir revisiones:** el PR no puede fusionarse hasta que otra persona lo apruebe. Es lo habitual en equipos.
- **No requerir revisiones:** el autor puede fusionar el PR él mismo. Queda registro del cambio, pero sin control de una segunda persona.

### 7.4 Verificación de la protección
Al hacer `git push` directo a `main`, GitHub devuelve:
`GH006: Protected branch update failed for refs/heads/main. Changes must be made through a pull request.`

GitHub bloquea la operación porque la regla obliga a que los cambios entren mediante un Pull Request. Con *Do not allow bypassing* activado, ni el administrador puede saltársela.

### 7.5 Flujo de trabajo con rama protegida
1. Crear una rama nueva desde main: `git checkout -b nombre-rama`
2. Hacer cambios y commits en esa rama.
3. Subir la rama: `git push -u origin nombre-rama`
4. Crear un Pull Request en GitHub de la rama hacia main.
5. Revisarlo (si aplica) y pulsar *Merge pull request*.
6. Comprobar en GitHub que main contiene los cambios y actualizar el local con `git checkout main` y `git pull`.