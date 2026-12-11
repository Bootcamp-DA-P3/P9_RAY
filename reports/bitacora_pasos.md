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
