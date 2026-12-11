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
