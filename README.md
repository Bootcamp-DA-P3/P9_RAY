# Clustering y aprendizaje no supervisado (P9)

🇪🇸 [Español](#español) · 🇬🇧 [English](#english)

---

## Español

### Descripción
Proyecto del curso de Data Analyst sobre aprendizaje no supervisado: clustering y reducción de dimensionalidad (PCA) con los datasets *Mushrooms* y *Credit Card*.

### Estructura de carpetas

| Carpeta | Contenido |
|---|---|
| `originales/` | Ficheros de partida del curso. Solo lectura, no se modifican. Incluye el README original del curso. |
| `trabajo/` | Copia en la que se trabaja. Queda vacía cuando todo está terminado. |
| `entrega/` | Versión final de cada notebook. |
| `data/` | Datasets (`mushrooms.csv`, `credit_card.csv`). |
| `reports/` | Bitácoras: [aprendizaje](reports/bitacora_aprendizaje.md), [pasos](reports/bitacora_pasos.md) y [chuleta](reports/chuleta.md). |
| `teoria/` | Material teórico. Solo en local (ignorada por Git). |

### Flujo de trabajo
`originales/` → copia en `trabajo/` (mismo nombre) → al terminar, se **mueve** a `entrega/`.

### Estado de los notebooks

| Notebook | Estado |
|---|---|
| [Clustering-Mushrooms_notebook](entrega/Clustering-Mushrooms_notebook.ipynb) | Entregado |
| Clustering-creditcard_notebook | Pendiente |
| Clustering-creditcard_extendido | Pendiente |
| Clustering-PCA_notebook | Pendiente |
| Clustering-PCA_extendido | Pendiente |

### Conclusiones por dataset
- **Mushrooms:** Se imputó el valor `'?'` de `stalk-root` con la moda y se eliminó `veil-type` (constante). Con PCA a 10 componentes se conservó la información clave; tanto el método del codo como Silhouette (> 0.40) y el dendrograma apuntaron a **6 clusters** (subgrupos naturales de las 2 clases reales). Con K-Means (`k=6`), 4 clusters salieron prácticamente puros (`0`, `1`, `3`, `5`) y solo el cluster `2` mezcló comestibles y venenosas. En la comparativa de algoritmos, K-Means, GMM y Aglomerativo empataron arriba por delante de DBSCAN (muy sensible a `eps` y a la distancia). Isolation Forest localizó el 5 % de muestras más atípicas en los bordes dispersos, mientras que grupos compactos como el cluster `3` no presentaron anomalías.
- **Credit Card:** _Completar tras el análisis._
- **PCA:** _Completar tras el análisis._

### Requisitos
Dependencias listadas en [requirements.txt](requirements.txt) (`pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`, `scipy`):
```bash
pip install -r requirements.txt
```

### Referencias
- README original del curso: [originales/README_proyecto IX.md](originales/README_proyecto%20IX.md)

---

## English

### Description
Data Analyst course project on unsupervised learning: clustering and dimensionality reduction (PCA) using the *Mushrooms* and *Credit Card* datasets.

### Folder structure

| Folder | Content |
|---|---|
| `originales/` | Course starting files. Read-only, never modified. Includes the original course README. |
| `trabajo/` | Working copy. Left empty once everything is finished. |
| `entrega/` | Final version of each notebook. |
| `data/` | Datasets (`mushrooms.csv`, `credit_card.csv`). |
| `reports/` | Logs: [learning](reports/bitacora_aprendizaje.md), [steps](reports/bitacora_pasos.md) and [cheat sheet](reports/chuleta.md) (written in Spanish). |
| `teoria/` | Theory material. Local only (ignored by Git). |

### Workflow
`originales/` → copy in `trabajo/` (same name) → when finished, **moved** to `entrega/`.

### Notebook status

| Notebook | Status |
|---|---|
| [Clustering-Mushrooms_notebook](entrega/Clustering-Mushrooms_notebook.ipynb) | Delivered |
| Clustering-creditcard_notebook | Pending |
| Clustering-creditcard_extendido | Pending |
| Clustering-PCA_notebook | Pending |
| Clustering-PCA_extendido | Pending |

### Conclusions per dataset
- **Mushrooms:** `'?'` values in `stalk-root` were imputed with the mode and the constant feature `veil-type` was dropped. PCA with 10 components retained the main signal; the elbow method, Silhouette (> 0.40) and the dendrogram all pointed to **6 clusters** (natural subgroups within the 2 real classes). With K-Means (`k=6`), 4 clusters were nearly pure (`0`, `1`, `3`, `5`) and only cluster `2` mixed edible and poisonous mushrooms. K-Means, GMM and Agglomerative tied at the top ahead of DBSCAN (highly sensitive to `eps` and distance metric). Isolation Forest flagged the 5% most atypical samples on sparse edges, while compact groups such as cluster `3` showed no anomalies.
- **Credit Card:** _To be completed after the analysis._
- **PCA:** _To be completed after the analysis._

### Requirements
Dependencies listed in [requirements.txt](requirements.txt) (`pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`, `scipy`):
```bash
pip install -r requirements.txt
```

### References
- Original course README: [originales/README_proyecto IX.md](originales/README_proyecto%20IX.md)
