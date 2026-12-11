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

### [2026-12-11 14:11–14:37] Paso 13 – Exploración de nulos y valores únicos (Mushrooms)
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Revisé nulos con `isnull().sum()`, calculé la tabla de valores únicos (`n_values`) y comprobé los valores de `stalk-root` (`'?'` como nulo encubierto en 2480 filas) y `veil-type` (valor único `'p'`).
- **Por qué:** Identificar datos faltantes ocultos y columnas sin información antes de modelar.
- **Resultado:** Confirmado que no hay `NaN` explícitos, pero sí `'?'` en `stalk-root` y una columna constante (`veil-type`). Descartado convertir a `category` por ser un dataset pequeño (1,4 MB).

### [2026-12-11 19:40–19:50] Paso 14 – Limpieza: imputación con moda y eliminación de columna constante
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Imputé `'?'` en `stalk-root` con la moda calculada excluyendo `'?'` (`'b'`), y eliminé `veil-type` con `drop(columns=...)`.
- **Por qué:** Conservar las 8124 filas (quitar `'?'` suponía perder el 30 %) y eliminar variables de varianza cero.
- **Resultado:** Dataset limpio con 22 columnas (21 predictoras + `class`).

### [2026-12-11 19:52–20:13] Paso 15 – Separación `X`/`y`, codificación *one-hot* y `train_test_split`
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`, `reports/chuleta.md`
- **Qué hice:** Separé `X` (predictoras) e `y` (`class`), apliqué `pd.get_dummies` para pasar variables categóricas nominales a numéricas, y ejecuté `train_test_split(X, y, test_size=0.33, random_state=42)`. Se creó además `reports/chuleta.md` como resumen rápido de estudio.
- **Por qué:** Los algoritmos de sklearn requieren entradas numéricas sin introducir órdenes artificiales entre categorías.
- **Resultado:** Datos divididos en entrenamiento (67 %) y prueba (33 %) listos para PCA y modelado.

### [2026-12-11 20:14–20:27] Paso 16 – Visualización inicial con PCA (2 componentes)
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Ajusté `PCA(n_components=2)` sobre `X_train`, proyecté con `transform` y pinté un scatterplot coloreado por `y_train` (explorando paletas `tab:` y opciones accesibles para daltonismo).
- **Por qué:** Comprobar visualmente en 2D si las clases comestible/venenosa muestran separación.
- **Resultado:** Gráfico 2D generado correctamente.

### [2026-12-11 20:29–20:32] Paso 17 – Línea base supervisada con Random Forest
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Entrené `RandomForestClassifier(n_estimators=100, random_state=42)` sobre `X_train`, `y_train` y evalué la precisión en `X_test`.
- **Por qué:** Tener una referencia supervisada de cuánta información contienen los datos antes de pasar al clustering no supervisado.
- **Resultado:** Línea base calculada.

### [2026-12-11 20:34–20:41] Paso 18 – Creación de `requirements.txt` (hecho por mí)
- **Fichero:** `requirements.txt`
- **Qué hice:** Creé `requirements.txt` en la raíz con las dependencias usadas en los notebooks (`pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`), una por línea.
- **Por qué:** Permitir instalar todas las librerías del proyecto de una vez con `pip install -r requirements.txt`.
- **Resultado:** Archivo listo en la raíz (pendiente de enlazar en el apartado Requisitos de `README.md`).

### [2026-12-11 20:50–21:06] Paso 19 – Curva de precisión vs. número de componentes PCA
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Bucle `for` probando PCA con distinto número de componentes + Random Forest sobre `X_train`/`X_test` (siempre `fit_transform` en train y `transform` en test), graficado con `sns.lineplot`, ajustando eje X (`plt.xticks`) y zoom en Y (`plt.ylim`).
- **Por qué:** Determinar cuántas componentes bastan para conservar casi toda la capacidad predictiva.
- **Resultado:** Hacia ~6–10 componentes la precisión ya roza el 1.00.

### [2026-12-11 21:14–21:20] Paso 20 – Visualización no lineal con t-SNE
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Tomé una muestra de `X_train` (y sus etiquetas `y_train.loc[...]`), calculé `TSNE(n_components=2, perplexity=30, random_state=42)` y pinté el scatterplot en azul y naranja (`palette={"e": "tab:blue", "p": "tab:orange"}`).
- **Por qué:** Explorar la separación no lineal de los grupos en 2D (descartado 3D estático por legibilidad).
- **Resultado:** Embedding 2D visualizado con grupos bien diferenciados.

### [2026-12-11 21:23–22:08] Paso 21 – Inicio de Clustering: `X_red` (PCA 10) y K-Means (Codo + Silhouette)
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Reduje `X` completo a 10 componentes con PCA (`X_red`) y ejecuté un bucle de `KMeans` para `k` de 2 a 10 guardando inercia y `silhouette_score`, graficando ambas curvas lado a lado.
- **Por qué:** Elegir el número de clusters óptimo sin usar las etiquetas.
- **Resultado:** Tanto el método del codo como el pico de Silhouette (> 0.40) apuntan a **`k = 6`** como estructura geométrica óptima (frente a `k = 2` clases reales).

### [2026-12-11 22:10–22:19] Paso 22 – K-Means final (`k=6`), `catplot` y métricas externas
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Entrené `KMeans(n_clusters=6)` sobre `X_red` y pinté el `catplot` de `class` por cluster.
- **Por qué:** Comprobar si los 6 clusters geométricos coinciden con setas comestibles (`e`) y venenosas (`p`).
- **Resultado:** 4 de los 6 clusters son prácticamente puros (`0` y `5` casi 100 % `e`; `1` y `3` casi 100 % `p`), el `4` es mayoritariamente `e` y solo el **`cluster = 2`** mezcla ambas clases (~730 `p` vs ~940 `e`). Esto confirma que `k = 6` separa muy bien subtipos reales de setas sin ver la etiqueta.

### [2026-12-11 22:27–22:31] Paso 23 – Comparativa de algoritmos (K-Means, Aglomerativo, GMM y DBSCAN)
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Ejecuté `evaluar(nombre, labels, X)` para los 4 algoritmos (`k=6` en K-Means, Aglomerativo y GMM; `eps=1.0, min_samples=10` en DBSCAN) sobre `X_red`.
- **Por qué:** Comparar qué algoritmo agrupa mejor los datos con métricas internas y validar con ARI.
- **Resultado:** Empate técnico en cabeza entre K-Means (`silhouette 0.4045`, `CH 3229.16`), GMM (`0.4014`) y Aglomerativo (`ARI 0.2692`, el más alto por milésimas). DBSCAN queda por detrás (`silhouette 0.1850`, `ARI 0.2345`), aunque marca el menor Davies-Bouldin (`1.0871`).

### [2026-12-11 22:36–22:39] Paso 24 – Dendrograma (clustering jerárquico)
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Ejecuté el dendrograma con 200 muestras de `X_red` y `linkage(..., method="ward")`.
- **Por qué:** Visualizar la jerarquía de agrupamiento y las distancias de fusión entre grupos.
- **Resultado:** Al cortar el árbol en la zona más limpia (altura ~10, donde los palos verticales son más largos antes de empezar a subdividirse) salen **exactamente 6 ramas** (4 dentro del bloque naranja + 1 verde + 1 roja), confirmando el `k = 6` del codo y Silhouette. (Cortando a ~17 salen 3 grandes bloques y a ~20 salen 2.)

### [2026-12-11 23:00–23:02] Paso 25 – DBSCAN: euclídea vs. Jaccard
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Ejecuté DBSCAN euclídea (`eps=1.0`, 13 clusters, `ARI 0.2345`) y Jaccard (`eps=0.5`, 2 clusters, `ARI 0.0009`). Con `eps=0.5` Jaccard era demasiado amplio y unió casi todo; propuesto probar `eps=0.35`.
- **Por qué:** Ver la sensibilidad de DBSCAN al radio `eps` y a la métrica de distancia.
- **Resultado:** Euclídea `ARI 0.2345`; Jaccard pendiente de ajustar `eps`.

### [2026-12-11 23:02–23:11] Paso 26 – Visualización final (K-Means vs. etiqueta) e Isolation Forest
- **Fichero:** `trabajo/Clustering-Mushrooms_notebook.ipynb`
- **Qué hice:** Ejecuté el scatter paralelo en PCA(2) (clusters de K-Means `k=6` vs. etiqueta real) y completé la detección de anomalías con `IsolationForest(contamination=0.05)` sobre `X_red`.
- **Por qué:** Cerrar el notebook de Mushrooms verificando visualmente qué grupos recuperó K-Means sin etiquetas y localizando las muestras atípicas.
- **Resultado:** Notebook de Mushrooms completado. Listo para mover a `entrega/` y preparar el push a `Bootcamp-DA-P3`.

### [2026-12-11 23:17] Paso 27 – Actualización de `README.md` y `requirements.txt`
- **Fichero:** `README.md`, `requirements.txt`
- **Qué hice:** Añadí `scipy` a `requirements.txt` (conservando mis comentarios) y actualicé `README.md` en español e inglés (Mushrooms marcado como Entregado, conclusiones de Mushrooms y bloque de Requisitos).
- **Por qué:** Dejar la documentación lista para el commit y la entrega en `Bootcamp-DA-P3`.
- **Resultado:** Documentación lista; pendiente mover el notebook a `entrega/`, hacer commit y push al repositorio de la organización.

---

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
