# 🛠️ Bitácora de pasos – Clustering de Mushrooms (P9)

> El estado de cada notebook está en la tabla del [README](../README.md).

## Flujo de trabajo

`originales/` (solo lectura) → copia en `trabajo/` (mismo nombre) → al terminar se **mueve** a `entrega/`.

## Plantilla de entrada

```
### [AAAA-MM-DD HH:MM] Paso N – Título
- **Fichero:**
- **Qué hice:**
- **Por qué:**
- **Resultado / observaciones:**
```

---

## Registro

### [2026-12-11 12:26] Paso 1 – Estructura inicial
- **Fichero:** `reports/`, `trabajo/`
- **Qué hice:** Creadas las dos bitácoras y copiado el notebook de Mushrooms a `trabajo/`.
- **Por qué:** Conservar los originales y documentar el proceso.
- **Resultado:** Estructura base lista.

### [2026-12-11 12:46] Paso 2 – Originales en solo lectura
- **Fichero:** `originales/*`
- **Qué hice:** Activé el atributo de solo lectura con `attrib +R "originales\*" /S` (lo ejecutó el asistente sin pedir permiso previo; a partir de ahí se acordó pedirlo siempre).
- **Por qué:** Evitar modificar los originales por error.
- **Resultado:** 5 ficheros protegidos. Revertir: `attrib -R "originales\*" /S`.

### [2026-12-11 12:50] Paso 3 – Carpetas y renombrado (hecho por mí)
- **Fichero:** `entrega/`, `trabajo/.gitkeep`, notebook de Mushrooms
- **Qué hice:** Creé `entrega/` y los `.gitkeep`, quité "copy" del nombre del notebook y moví el README del curso a `originales/`.
- **Por qué:** Mismo nombre en todo el flujo y que Git conserve las carpetas vacías.
- **Resultado:** Flujo definido.

### [2026-12-11 12:55] Paso 4 – Git, `.gitignore` y README
- **Fichero:** `.gitignore`, `README.md`
- **Qué hice:** Creados `.gitignore` (ignora `teoria/` y checkpoints) y `README.md` bilingüe. Comprobado `git status`: remoto `origin` configurado, **sin commits ni push**.
- **Pendiente:** `teoria/` ya está en el área de preparación (staging); hay que sacarla con `git rm --cached -r teoria` antes del primer commit.

### [2026-12-11 12:58] Paso 5 – Revisión de tamaños de CSV
- **Fichero:** `data/*.csv`
- **Qué hice:** Comprobé el tamaño de los CSV frente al límite de 100 MB de GitHub.
- **Resultado:** `credit_card.csv` 0,86 MB y `mushrooms.csv` 0,36 MB; no hace falta ignorarlos.

### [2026-12-11 13:00] Paso 6 – Vaciar el índice de Git
- **Fichero:** índice de Git
- **Qué hice:** Ejecuté `git reset` para deshacer el `git add .` previo (`teoria/` y rutas antiguas estaban preparadas).
- **Por qué:** Partir de un índice limpio antes del primer commit.
- **Resultado:** Todo aparece como `untracked`; `teoria/` queda ignorada. Sin commits ni push.

### [2026-12-11 13:04] Paso 7 – Permisos de trabajo
- **Qué hice:** Acordado que el asistente puede editar libremente los ficheros de esta carpeta y actualizar las bitácoras sin pedir permiso. Los comandos Git que escriben historial o suben datos (`commit`, `push`) se consultan antes.

### [2026-12-11 13:09] Paso 8 – Rama principal `main`
- **Fichero:** configuración de Git
- **Qué hice:** `git branch -M main` para renombrar la rama local de `master` a `main`.
- **Por qué:** GitHub usa `main` por defecto; así coinciden local y remoto.
- **Resultado:** `git status` muestra `No commits yet on main`. El remoto está vacío (`git ls-remote origin` sin salida). Sin commits ni push.

### [2026-12-11 13:12] Paso 9 – `git add .` (hecho por mí)
- **Fichero:** todo el proyecto salvo `teoria/`
- **Qué hice:** Ejecuté `git add .` en el terminal de VS Code. Hubo avisos de saltos de línea (LF/CRLF) sin importancia.
- **Resultado:** Todo preparado para el primer commit.

### [2026-12-11 13:17] Paso 10 – Decisión sobre la bitácora
- **Qué hice:** Acordado que todas las preguntas y explicaciones se registran en la bitácora de aprendizaje, y que las depuraré yo más tarde.

### [2026-12-11 13:21] Paso 11 – Repositorio público: decisiones
- **Qué hice:** Revisamos las implicaciones de un repositorio público (correo, material del curso, datasets, rutas personales, bitácoras).
- **Decisión:** Se publica todo, incluido el correo y las bitácoras.
- **Pendiente:** primer `git commit` (a la espera de tu salida) y `git push -u origin main` con tu permiso.

### [2026-12-11 13:22] Paso 12 – Primer commit y push (hecho por mí)
- **Fichero:** repositorio completo (15 ficheros)
- **Qué hice:** `git commit -m "Actualizar documentación del proyecto y estructura del repositorio"` → `d9e77c7`; después `git push -u origin main`, que respondió `Everything up-to-date`.
- **Resultado:** `main` y `origin/main` sincronizadas. `teoria/` no está en el commit. Queda por confirmar en el navegador que GitHub muestra el commit.
- **Pendiente:** las bitácoras tienen cambios posteriores sin commitear.

### Lista de comprobación de la entrega (Aula Virtual · Proyecto IX)
- **Briefing:** `github.com/Factoria-F5-madrid/DA-Project-Unsupervised-ML` (revisar qué entregables pide).
- **Formulario:** equipo + nombre del repositorio; el prefijo `https://github.com/Bootcamp-DA-P3/` es fijo.
- **Problema:** mi repositorio está en `ramongomz-wq`, y el formulario solo acepta repositorios de la organización `Bootcamp-DA-P3`.

**Pasos para entregar**
1. [ ] Dejar un margen de al menos una hora antes del límite.
2. [ ] Revisar qué pide el briefing y comprobar que los notebooks necesarios están terminados y en `entrega/`.
3. [ ] Decidir si las bitácoras (`reports/`) entran en la entrega y hacer su commit.
4. [ ] `git status` y `git log --oneline`: comprobar que no queda nada sin commitear y que `teoria/` sigue ignorada.
5. [ ] Fusionar en `main` las ramas que se vayan a entregar (o subirlas aparte, porque `git push -u origin main` solo sube `main`).
6. [ ] Crear el repositorio **vacío** en `Bootcamp-DA-P3` (Public; sin README, `.gitignore` ni licencia).
7. [ ] `git remote set-url origin https://github.com/Bootcamp-DA-P3/NOMBRE.git` y `git remote -v` para confirmar.
8. [ ] `git push -u origin main` (y las ramas necesarias).
9. [ ] Abrir el repositorio en el navegador y comprobar ficheros, README y commits.
10. [ ] En el Aula Virtual: elegir equipo, escribir solo el nombre del repositorio y pulsar *Enviar entrega*.
11. [ ] Opcional: etiquetar la versión entregada con `git tag entrega-v1` y `git push origin entrega-v1`.

**Notas**
- Las fechas de los commits quedan registradas; las modificaciones posteriores al plazo serán visibles. Consultar al profe si se aceptan cambios posteriores.
- El repositorio antiguo sigue existiendo con el mismo historial.
