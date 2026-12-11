# 📝 Chuleta rápida (se amplía según avanza el proyecto)

> Versión de una página de lo más repetido. El detalle está en [bitacora_aprendizaje.md](bitacora_aprendizaje.md).

## Nulos y valores raros
```python
nulos = df.isnull().sum()                 # cuenta nulos por columna (True=1, False=0)
nulos = nulos[nulos > 0]                  # solo columnas con nulos
(df == "?").sum()                         # nulos encubiertos
df["col"].unique()                        # valores distintos
df["col"].value_counts()                  # y cuántas veces aparece cada uno
df.nunique()                              # nº de valores distintos por columna
```

## Operadores y filtros
| | |
|---|---|
| `=` | asigna |
| `==` / `!=` | igual / distinto |
| `> < >= <=` | comparaciones |
```python
df[df["col"] != "?"]                          # filtrar filas
df.loc[df["col"] != "?", "col"]               # filas + una columna
df.loc[:, df.nunique() > 1]                   # filtrar columnas
```

## Estadísticos (el código va en inglés)
`mean` media · `median` mediana · **`mode` moda** · `std` desv. típica · `min`/`max` · `count`

## Limpieza
```python
moda = df.loc[df["col"] != "?", "col"].mode()[0]
df["col"] = df["col"].replace("?", moda)      # imputar con la moda
df = df.drop(columns="col")                   # quitar columna (¡sin columns= busca filas!)
constantes = [c for c in df.columns if df[c].nunique() == 1]
```

## X e y
```python
X = df.drop(columns="class")   # X (mayúscula): predictoras, tabla      y = f(x)
y = df["class"]                # y (minúscula): lo que se predice, columna
```
En clustering el modelo **no** ve `y`; se usa después para comparar.

## Texto → números
| Técnica | Cuándo | Código |
|---|---|---|
| *One-hot* | sin orden (olor, color) | `pd.get_dummies(X, dtype=int)` |
| *Label encoding* | con orden (S<M<L) | `.astype("category").cat.codes` |

## Tipos
- **Variable:** cualitativa (nominal, ordinal) · cuantitativa (discreta, continua).
- **Dato en pandas:** `str` · `int64` (enteros) · `float64` (decimales; un `NaN` es float) · `bool` · `category`.

## Git
```
git add <ruta>     → prepara          git commit -m "…" → guarda en local
git push -u origin <rama>  → sube (-u enlaza la rama)    git status → estado
```

## PCA y gráfico
```python
from sklearn.decomposition import PCA
pca = PCA(n_components=2)
pca.fit(X_train)                       # aprende ejes solo con train
X_train_pca = pca.transform(X_train)   # proyecta a 2D
pca.explained_variance_ratio_          # varianza conservada por componente
```
Scatter coloreado: `plt.scatter(X_pca[mascara, 0], X_pca[mascara, 1], c=color)` por cada etiqueta, o `sns.scatterplot(..., hue=y_train)`.

## Separar train/test
`X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=42)`

## Colores en matplotlib
`tab:blue` `tab:orange` `tab:green` `tab:red` `tab:purple` `tab:brown` `tab:pink` `tab:gray` `tab:olive` `tab:cyan` (los 10 de la paleta Tableau).
También: nombres (`"gold"`, `"navy"`…), letras (`"r"`, `"g"`, `"b"`, `"k"`), hex (`"#2E86AB"`). Para daltonismo: `tab:blue` + `tab:orange` mejor que verde + rojo.

## Random Forest (supervisado, línea base)
```python
rf = RandomForestClassifier(n_estimators=100, random_state=42)
rf.fit(X_train, y_train)
accuracy_score(y_test, rf.predict(X_test))     # o rf.score(X_test, y_test)
```

## `requirements.txt`
Archivo en la raíz con una librería por línea (nombre de `pip`, ej. `scikit-learn`, no `sklearn`).
```
pip install -r requirements.txt   # instalar todo de golpe
pip freeze > requirements.txt     # volcar entorno (solo si es un .venv limpio)
```

## Ejes en matplotlib / seaborn
```python
plt.xticks(range(2, 21, 2))   # marcas del eje X (de 2 en 2)
plt.ylim(0.98, 1.001)         # zoom del eje Y (igual con plt.xlim)
```

## t-SNE (solo visualización, no tiene `.transform()`)
```python
from sklearn.manifold import TSNE
X_sample = X_train.sample(n=1500, random_state=42)
y_sample = y_train.loc[X_sample.index]
X_tsne = TSNE(n_components=2, perplexity=30, random_state=42).fit_transform(X_sample)
sns.scatterplot(x=X_tsne[:, 0], y=X_tsne[:, 1], hue=y_sample, alpha=0.6)
```

## K-Means (codo + silhouette)
```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

for k in range(2, 11):   # siempre desde 2 (con k=1 silhouette falla)
    km = KMeans(n_clusters=k, random_state=42, n_init="auto")
    labels = km.fit_predict(X_red)
    inercias.append(km.inertia_)                   # codo: donde se frena la bajada
    silhouettes.append(silhouette_score(X_red, labels))  # cuanto más alto, mejor (-1 a 1)
```

## Evaluar clusters contra etiqueta real (ARI y NMI)
```python
from sklearn.metrics import adjusted_rand_score, normalized_mutual_info_score
y_bin = (y == "p").astype(int)
adjusted_rand_score(y_bin, labels)            # 0 = azar, 1 = perfecto (invariante al orden de etiquetas)
normalized_mutual_info_score(y_bin, labels)   # 0 = sin info mutua, 1 = perfecto
```

## Métricas de clustering
- **Silhouette** (↑ mejor, -1 a 1) · **Calinski-Harabasz** (↑ mejor) · **Davies-Bouldin** (**↓ mejor**, ≥0)
- **ARI** / **NMI** (↑ mejor, externas: comparan con `y_bin`)
- **DBSCAN:** `-1` = ruido; no usa `k` sino `eps` y `min_samples`. **GMM:** usa `n_components`.

## Dendrograma (scipy)
```python
from scipy.cluster.hierarchy import linkage, dendrogram
Z = linkage(X_muestra, method="ward")
dendrogram(Z, no_labels=True)
```

## Isolation Forest (anomalías)
```python
from sklearn.ensemble import IsolationForest
iso = IsolationForest(contamination=0.05, random_state=42).fit(X_red)
anomalias = iso.predict(X_red)   # 1 = normal, -1 = anomalía
```
