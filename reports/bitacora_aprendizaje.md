# 📚 Bitácora de aprendizaje – Clustering de Mushrooms (P9)

> Dudas y respuestas, cronológicas. Cada entrada tiene nivel **básico** y nivel **técnico**.

## Plantilla

```
### [AAAA-MM-DD] Tema
**❓ Duda:**
**🌱 Nivel básico:**
**🔧 Nivel técnico:**
**✅ Idea clave:**
```

---

### [2026-12-11] Archivos de solo lectura
**❓ Duda:** ¿Cómo se protegen los originales y se puede hacer desde VS Code?

**🌱 Nivel básico:** Un fichero de solo lectura se puede abrir y copiar, pero no guardar cambios sobre él. Es un candado. En VS Code no hay botón para ponerlo; se hace desde el Explorador de Windows (clic derecho → Propiedades → «Solo lectura») o con un comando en el terminal.

**🔧 Nivel técnico:** `attrib +R "originales\*" /S` activa el atributo R en cada fichero, recursivamente. Se revierte con `-R`. El atributo de una carpeta en Windows no impide editar su contenido, por eso se aplica a los ficheros. Alternativa solo dentro de VS Code: `files.readonlyInclude` en `settings.json` (`"originales/**": true`); no protege fuera del editor.

**✅ Idea clave:** el candado vive en el sistema de ficheros, no en Git ni en VS Code (salvo la opción de ajustes).

---

### [2026-12-11] Git: carpetas vacías, `.gitignore` y staging
**❓ Duda:** ¿Cómo mantengo `trabajo/` y `entrega/` si quedan vacías, y cómo excluyo `teoria/`?

**🌱 Nivel básico:** Git solo guarda ficheros, no carpetas. Para que una carpeta vacía exista, se mete dentro un fichero vacío llamado `.gitkeep`. El `.gitignore` es una lista de cosas que Git debe ignorar, como `teoria/`.

**🔧 Nivel técnico:** `.gitignore` solo afecta a ficheros **no rastreados**. Si ya están en el índice (staging, estado `A` en `git status`), siguen añadidos; hay que quitarlos con `git rm --cached -r teoria`, que los saca del índice sin borrarlos del disco. `git status -sb` muestra la rama y el estado; sin commits, no hay nada que hacer push. `git mv` mueve un fichero conservando su historial.

**✅ Idea clave:** `.gitignore` previene; `git rm --cached` corrige lo que ya se añadió.

---

### [2026-12-11] Límite de 100 MB de GitHub y CSV
**❓ Duda:** ¿Qué hago con los CSV si pesan más de 100 MB?

**🌱 Nivel básico:** GitHub no acepta ficheros de más de 100 MB. Los nuestros pesan menos de 1 MB (`credit_card.csv` 0,86 MB y `mushrooms.csv` 0,36 MB), así que se pueden subir sin problema. Si algún día uno superase el límite, se añadiría al `.gitignore`.

**🔧 Nivel técnico:** el límite duro es 100 MB por fichero y GitHub avisa desde 50 MB. Para ficheros grandes se usa `.gitignore` (por ruta o patrón, p. ej. `data/*.csv`) o Git LFS. Si el fichero ya está en un commit, ignorarlo no basta: hay que reescribir el historial, por eso se comprueba el tamaño **antes** del primer commit. Comando de comprobación en PowerShell: `Get-ChildItem data -Filter *.csv | ForEach-Object { "$($_.Name): $([math]::Round($_.Length/1MB,2)) MB" }`.

**✅ Idea clave:** comprobar tamaños antes del primer commit.

---

### [2026-12-11] Deshacer `git add` y leer `git status`
**❓ Duda:** ¿Cómo deshago un `git add .` y qué significa la salida de `git status`?

**🌱 Nivel básico:** Git funciona como un álbum de fotos del proyecto.
- **Untracked:** cosas que están en la mesa, pero Git aún no las vigila.
- **`git add`:** las pones en la bandeja de preparación.
- **`git commit`:** haces la foto y queda guardada.
- **`git push`:** subes el álbum a GitHub.
- **`git reset`:** vacía la bandeja sin borrar nada de tu disco.

**🔧 Nivel técnico:**

| Salida de `git status` | Significado |
|---|---|
| `On branch master` | Rama actual. |
| `No commits yet` | Historial vacío. |
| `Untracked files` | Ni en el índice ni en un commit. |
| `nothing added to commit but untracked files present` | Índice vacío, pero hay ficheros sin seguimiento. |

Tres zonas: directorio de trabajo → índice (staging) → repositorio (commits). `git reset` sin argumentos restaura el índice al estado de `HEAD`; sin commits, queda vacío. Si un fichero ya estaba en el índice, `.gitignore` no lo quita: se usa `git rm --cached`. `git status -sb` da la versión corta (`A` añadido, `??` sin seguimiento, `D` borrado).

**✅ Idea clave:** `reset` deshace lo preparado, no lo que hay en disco.

---

### [2026-12-11] Remoto vacío y renombrar la rama
**❓ Duda:** ¿Por qué `git ls-remote origin` no muestra nada y por qué la rama será `main`?

**🌱 Nivel básico:** `git ls-remote origin` pregunta a GitHub qué ramas tiene. Si no responde nada, el repositorio existe pero está vacío, como una carpeta nueva. La rama es la «línea» principal de tu historial. Antes se llamaba `master`; hoy GitHub usa `main`, y conviene que se llame igual en tu ordenador y en GitHub.

**🔧 Nivel técnico:** `ls-remote` lista referencias remotas (`refs/heads/*`, `refs/tags/*`, `HEAD`). Sin commits no hay referencias, así que sale vacío con código 0; un fallo de URL o credenciales daría un `fatal:`. `git branch -M main` renombra la rama actual (`-M` fuerza el cambio aunque `main` ya exista). Funciona sin commits porque solo cambia a qué apunta `HEAD`. El primer push será `git push -u origin main`; `-u` guarda la rama remota como destino por defecto.

**✅ Idea clave:** remoto vacío = sin errores y sin salida; mismo nombre de rama a ambos lados.

---

### [2026-12-11] Cómo diferenciar los estados de un fichero (originales / trabajo / entrega)
**❓ Duda:** ¿Cómo distingo los tres estados de un fichero si no quiero que viaje de carpeta en carpeta, pero al terminar vaya a `entrega`?

**🌱 Nivel básico:** `originales/` es el punto de partida y no se toca. Trabajas sobre una copia en `trabajo/`. Cuando está terminada, se mueve a `entrega/`. Al final solo quedan ficheros en `originales/` y `entrega/`; `trabajo/` es una zona de paso que acaba vacía.

**🔧 Nivel técnico:** el estado lo da la carpeta. Se mantiene el mismo nombre en todo el flujo, sin sufijos como "copy", para poder comparar con el original. Con Git se mueve con `git mv trabajo/X entrega/X`, que conserva el historial. Las alternativas descartadas fueron prefijos numéricos en las carpetas, sufijos de estado en el nombre (`_wip`, `_final`) y etiquetas de Git (`git tag entrega-v1`), que se pueden añadir después.

**✅ Idea clave:** nombre único del fichero, y el estado lo marca la carpeta.

---

### [2026-12-11] README propio, bilingüe, y por qué en la raíz
**❓ Duda:** ¿Qué README creamos si el original es del curso?

**🌱 Nivel básico:** el README del curso es el enunciado y se guarda en `originales/`. El nuestro es la portada del proyecto: explica qué hay en cada carpeta y en qué estado van los notebooks. Está en español y en inglés.

**🔧 Nivel técnico:** GitHub muestra automáticamente el `README.md` de la raíz en la página del repositorio, por eso va ahí y no en `reports/`. Contiene la estructura, el flujo, una tabla de estado por notebook y las conclusiones por dataset, que dejé en blanco para que las rellenes con tu criterio.

**✅ Idea clave:** el README de la raíz es la «portada» del repositorio.

---

### [2026-12-11] `.gitkeep`: carpetas vacías en Git
**❓ Duda:** ¿Cómo conservo `trabajo/` y `entrega/` si quedan vacías?

**🌱 Nivel básico:** Git solo guarda ficheros, no carpetas. Si una carpeta está vacía, desaparece al clonar. Con un fichero vacío llamado `.gitkeep` dentro, la carpeta se conserva.

**🔧 Nivel técnico:** `.gitkeep` no es una función de Git, es solo una convención: un fichero cualquiera que obliga a que la carpeta tenga contenido rastreable.

**✅ Idea clave:** para Git, una carpeta existe si contiene al menos un fichero.

---

### [2026-12-11] Ramas por notebook (`setas`, `tarjetas`…)
**❓ Duda:** ¿Cómo organizamos una rama por cada notebook?

**🌱 Nivel básico:** una rama es una copia paralela del historial donde trabajas sin tocar `main`. `main` solo tendrá lo terminado. Cada notebook tiene su rama (`setas`, `tarjetas`, `tarjetas-extendido`, `pca`, `pca-extendido`). Al terminar, se fusiona con `main`.

**🔧 Nivel técnico:** se crea con `git switch -c setas` y sale del commit actual de `main`. La fusión se hace con `git merge` o con un Pull Request en GitHub, que deja constancia y permite revisar. Puede haber conflictos en los ficheros que se editan en varias ramas, como las bitácoras o el README. Para evitarlos, esos ficheros se editan solo en `main` o se fusiona con frecuencia. Se necesita al menos un commit antes de crear ramas.

**✅ Idea clave:** una rama por tarea; `main` limpia.

---

### [2026-12-11] `git add .` y `git commit`
**❓ Duda:** ¿Qué hacen `git add .` y `git commit -m`?

**🌱 Nivel básico:** `git add .` mete en la bandeja todo lo de la carpeta actual (el punto es «aquí»), salvo lo ignorado. `git commit -m "mensaje"` hace la foto y queda guardada en el historial local. Ninguno sube nada a GitHub; eso lo hace `git push`.

**🔧 Nivel técnico:** `.` es el directorio actual y `git add` lo procesa de forma recursiva, copiando la versión actual de cada fichero al índice. `commit` crea un objeto con hash y mueve `main` hasta él. `-m` pasa el mensaje en línea; sin él se abre un editor. Si Git dice `Please tell me who you are`, hay que configurar `user.name` y `user.email`. Los avisos `LF will be replaced by CRLF` son normales en Windows: indican la conversión de saltos de línea y no son un error.

**✅ Idea clave:** `add` prepara, `commit` guarda en local, `push` sube.

---

### [2026-12-11] ¿`.gitignore` ignora también el Git local?
**❓ Duda:** ¿`.gitignore` solo evita subir a GitHub o ignora también el Git local?

**🌱 Nivel básico:** ignora los ficheros para Git entero, local y remoto. Los ficheros siguen en tu disco y puedes usarlos; Git simplemente no los guarda en ningún commit.

**🔧 Nivel técnico:** los commits se construyen desde el índice, y `.gitignore` impide que los ficheros no rastreados entren en él con `git add`. Por eso nunca llegan al historial local ni al remoto. Si un fichero ya estaba rastreado, hay que quitarlo con `git rm --cached`. Consecuencias para `teoria/`: no hay copia en Git, así que la copia de seguridad es OneDrive (versiones y papelera), y la carpeta no viaja si clonas el repositorio en otro equipo.

**✅ Idea clave:** ignorar no es borrar, es no guardar.

---

### [2026-12-11] ¿Se verán todos los commits en GitHub? Repositorio público
**❓ Duda:** Al subirlo a GitHub, ¿se verán todos los commits? El repositorio es público.

**🌱 Nivel básico:** sí. GitHub muestra el historial completo de lo que subas, foto a foto, con el mensaje, el autor y la fecha. Lo que no subas sigue solo en tu ordenador. Al ser público, cualquiera con la URL puede verlo todo.

**🔧 Nivel técnico:** `git push` sube los commits de la rama indicada y GitHub los muestra en la pestaña *Commits* y en el historial de cada fichero. Cada commit lleva el `user.name` y `user.email` configurados. Los ficheros ignorados, como `teoria/`, no están en ningún commit. Una vez subido, el historial es inmutable en la práctica: aunque borres un fichero después, sigue accesible en commits anteriores, y quitarlo exige `git filter-repo` y push forzado.

**Lista de comprobación antes del primer push en un repositorio público:**
1. Correo visible en los commits (alternativa: correo `noreply` de GitHub).
2. Derechos del material del curso (`originales/`; `teoria/` ya queda fuera).
3. Licencia de los datasets.
4. Rutas personales (`C:\Users\ramon\…`) en las salidas de los notebooks.
5. Bitácoras de `reports/` también públicas.

**Decisión tomada:** se acepta publicar todo lo anterior, incluido el correo.

**✅ Idea clave:** en un repositorio público, lo subido no se puede retirar de verdad; se revisa antes.

---

### [2026-12-11] Primer commit y «Everything up-to-date»
**❓ Duda:** Hice `git commit` y `git push -u origin main` y salió `Everything up-to-date`. ¿Qué significa?

**🌱 Nivel básico:** el commit (`d9e77c7`) guardó 15 ficheros en el historial. `Everything up-to-date` significa que GitHub ya tenía ese commit, así que no había nada nuevo que enviar. Lo más probable es que VS Code lo subiera antes con su botón de sincronizar. Lo que escribí en las bitácoras después de tu `git add .` no entró en esa foto; hace falta otro commit.

**🔧 Nivel técnico:** `[main (root-commit) d9e77c7]` indica el primer commit del repositorio, sin padres. `git status -sb` mostró `main...origin/main` sin `ahead` ni `behind`: `origin/main` es una referencia local que recuerda dónde estaba la rama en el remoto tras la última comunicación, y coincide con `main`. `-u` (`--set-upstream`) enlaza `main` con `origin/main` para que los siguientes `git push` y `git pull` no necesiten argumentos. Los ficheros modificados después del `add` aparecen con `M` (modificado, sin preparar).

**✅ Idea clave:** el commit guarda lo que había en el índice, no lo que hay en disco.

---

### [2026-12-11] `git push -u origin setas`: qué sube y qué hace `-u`
**❓ Duda:** ¿`push` sube a GitHub? ¿Qué es `-u`? ¿`origin setas` sube a una rama `setas` o a `main`?

**🌱 Nivel básico:** `push` sube tus commits a GitHub. El comando `git push -u origin setas` los sube a una rama que se llama `setas` en GitHub, y `main` no se toca. Si esa rama no existe en GitHub, se crea. `-u` es como guardar un contacto: la primera vez le dices a Git «mi `setas` va con la `setas` de GitHub», y después basta con escribir `git push`.

**🔧 Nivel técnico:**
| Parte | Significado |
|---|---|
| `origin` | Alias de la URL del remoto. |
| `setas` | Rama local a subir; por defecto se sube a una rama remota con el mismo nombre. |
| `-u` / `--set-upstream` | Escribe en `.git/config` `branch.setas.remote=origin` y `branch.setas.merge=refs/heads/setas`. |

Con el upstream configurado, `git push` y `git pull` funcionan sin argumentos y `git status` informa de `ahead`/`behind`. Solo se pone la primera vez por rama. Para usar otro nombre remoto: `git push origin setas:otro-nombre` (local:remoto).

**Flujo:** `git switch -c setas` → trabajar, `add`, `commit` → `git push -u origin setas` (primera vez) → `git push` (después).

**✅ Idea clave:** `-u` enlaza una vez y evita repetir `origin rama` después.

---

### [2026-12-11] Tablas más bonitas que `display`: pandas `Styler` y librerías
**❓ Duda:** ¿Hay una librería que haga las tablas mejor que `display`? ¿Cómo adapto `display(df.isnull().sum())`?

**🌱 Nivel básico:** `display` solo muestra el objeto; no lo embellece. La opción más sencilla es `df.style`, que viene con pandas. Para los nulos, primero se convierte el resultado en tabla con `.to_frame("nulos")` y luego se colorea y formatea. Otras librerías: `itables` (tabla interactiva), `great_tables` (aspecto de publicación) y `tabulate`/`rich` (texto en terminal).

```python
(df.isnull().sum()
   .to_frame("nulos")
   .assign(porcentaje=lambda t: t["nulos"] / len(df) * 100)
   .style
   .format({"porcentaje": "{:.2f}%"})
   .background_gradient(cmap="Reds", subset=["nulos"])
   .set_caption("Valores nulos por columna"))
```

**🔧 Nivel técnico:** `df.isnull().sum()` devuelve una `Series`. `Series.to_frame(name)` la convierte en `DataFrame`. `.style` devuelve un `Styler` que genera HTML con CSS sin modificar los datos. `display` llama a `_repr_html_`. `itables` usa DataTables.js (JavaScript), por eso puede no verse en el visor de notebooks de GitHub; los estilos de pandas sí. En el dataset de setas, los valores faltantes pueden venir como `?`, que `isnull()` no detecta; se revisa con `df[col].value_counts()`.

**✅ Idea clave:** convierte la `Series` en `DataFrame` y aplica `.style`.

---

### [2026-12-11] Guardar un estilo en una variable vs. una función
**❓ Duda:** ¿Puedo crear `bonito = df.head().style.background_gradient(cmap="Blues").format(precision=2)`?

**🌱 Nivel básico:** sí, pero esa variable guarda **el resultado para `df.head()`**, no una receta. Sirve solo para esa tabla. Si quieres aplicar el mismo estilo a cualquier tabla, necesitas una **función**: una variable guarda un resultado, una función guarda un procedimiento.

```python
def bonito(tabla, cmap="Blues"):
    return tabla.style.background_gradient(cmap=cmap).format(precision=2)

display(bonito(df.head()))
display(bonito(df.describe()))
display(bonito(df.isnull().sum().to_frame("nulos"), cmap="Reds"))
```

**🔧 Nivel técnico:** `df.head().style...` se evalúa al momento y devuelve un `Styler` ligado a ese `DataFrame`; la asignación guarda solo la referencia. El `Styler` es perezoso: registra los estilos y los renderiza al mostrarse, así que puede mostrarse varias veces. Si luego cambia `df`, `bonito` sigue apuntando a la copia anterior de `head()`. Alternativas: `Styler.pipe(func)` para encadenar una función de estilo, y `pd.set_option("display.precision", 2)` para un formato global sin colores. `background_gradient` solo colorea columnas numéricas; en el dataset de setas, casi todas son categóricas.

**✅ Idea clave:** variable = resultado ya calculado; función = receta reutilizable.

---

## ⭐ DESTACADO · Detectar columnas con valores nulos

```python
nulos = df.isnull().sum()
nulos = nulos[nulos > 0]
print("Sin valores nulos" if nulos.empty else nulos)
```

> [!IMPORTANT]
> Este patrón (contar → filtrar → mostrar) se repite constantemente en el análisis de datos. Conviene dominarlo.

### 🌱 Nivel básico: línea a línea

| Línea | Qué hace | Analogía |
|---|---|---|
| `nulos = df.isnull().sum()` | Cuenta cuántos huecos vacíos hay en cada columna. | Repasar una hoja de cálculo y anotar, columna a columna, cuántas celdas están vacías. |
| `nulos = nulos[nulos > 0]` | Se queda solo con las columnas que tienen al menos un hueco. | Tachar de la lista las columnas que están completas. |
| `print("Sin valores nulos" if nulos.empty else nulos)` | Si la lista quedó vacía, escribe un mensaje; si no, muestra la lista. | Decir «todo en orden» si no queda nada, o enseñar las columnas con problemas. |

### 🔧 Nivel técnico

**Línea 1: `df.isnull().sum()`**
- `df.isnull()` devuelve un `DataFrame` de booleanos con la misma forma que `df`: `True` donde hay `NaN` o `None`.
- `.sum()` suma por columnas (`axis=0` por defecto). `True` vale 1 y `False` vale 0, así que la suma cuenta los nulos.
- El resultado es una `Series` con el nombre de cada columna como índice y el recuento como valor.

**Línea 2: `nulos[nulos > 0]` (filtrado booleano)**
- `nulos > 0` devuelve otra `Series` de `True`/`False` con el mismo índice.
- Al pasarla entre corchetes, pandas conserva solo las filas donde es `True`.
- Se **reasigna** a `nulos`, así que la variable pasa a contener la versión filtrada.

**Línea 3: expresión condicional (operador ternario)**
- Forma: `valor_si_cierto if condición else valor_si_falso`.
- `nulos.empty` es `True` cuando la `Series` no tiene elementos, es decir, cuando ninguna columna tiene nulos.
- `print(...)` imprime el texto o la `Series`, según el caso.

### 🧪 Ejemplo mental

| columna | nulos (línea 1) | `> 0` | resultado (línea 2) |
|---|---|---|---|
| A | 0 | False | — |
| B | 3 | True | B = 3 |
| C | 0 | False | — |
| D | 7 | True | D = 7 |

Salida: `B  3` y `D  7`. Si todos fueran 0, saldría `Sin valores nulos`.

### ⚠️ Limitaciones y trampas
- `isnull()` solo detecta `NaN` y `None`. Si el dataset marca los faltantes con `?`, `"unknown"` o `" "`, **no los ve**. Para el dataset de setas comprueba con `(df == "?").sum()`.
- `print` muestra texto plano. Para tabla con formato en Jupyter, usa `display(nulos)` o `nulos.to_frame("nulos")`.
- Si reasignas `nulos` en la línea 2, pierdes la `Series` completa. Si la necesitas, usa otro nombre, por ejemplo `con_nulos`.

### ✅ Ideas clave
1. `isnull().sum()` cuenta nulos por columna.
2. `serie[serie > 0]` filtra con una condición.
3. `A if condición else B` elige entre dos valores en una sola línea.

---

### [2026-12-11] ¿Por qué se repite la variable `nulos`? (asignación y reasignación)
**❓ Duda:** En el código de los nulos, ¿por qué aparece `nulos` tantas veces?

**🌱 Nivel básico:** una variable es una **caja con etiqueta**. En la línea 1 metes en la caja `nulos` el recuento de todas las columnas. En la línea 2 tomas lo que hay en esa caja, te quedas solo con las columnas con huecos y **lo vuelves a guardar en la misma caja**, así que el contenido anterior se pierde. En la línea 3 usas la caja por tercera vez para mostrarla. Es la misma caja con contenido distinto en cada paso.

```
caja nulos → [A:0, B:3, C:0, D:7]   (línea 1)
caja nulos → [B:3, D:7]             (línea 2, sustituye al contenido anterior)
```

**🔧 Nivel técnico:** en `nulos = nulos[nulos > 0]` Python evalúa primero el lado derecho, con el valor actual de `nulos`, y después asigna el resultado al nombre `nulos`. No hay conflicto porque la evaluación precede a la asignación. El objeto antiguo se descarta si no hay otra referencia que lo conserve. Esto no cambia los datos de `df`: el filtrado crea una nueva `Series`.

**Alternativa con nombres distintos (más clara para aprender):**
```python
recuento = df.isnull().sum()
con_nulos = recuento[recuento > 0]
print("Sin valores nulos" if con_nulos.empty else con_nulos)
```
Aquí `recuento` conserva todas las columnas y `con_nulos` solo las filtradas.

**Ventajas de cada estilo**
| Estilo | Ventaja | Inconveniente |
|---|---|---|
| Reutilizar `nulos` | Menos variables, compacto | Se pierde el recuento completo |
| Nombres distintos | Cada paso se entiende y se conservan los datos | Más variables |

**✅ Idea clave:** `x = f(x)` es válido: se calcula el lado derecho y luego se guarda el resultado con el mismo nombre.

---

### [2026-12-11] ¿El 0 es nulo y el 1 no nulo? (`True`/`False` y `sum()`)
**❓ Duda:** ¿El 0 significa nulo y el 1 no nulo?

**🌱 Nivel básico:** es al revés, y hay dos momentos distintos.
- **Por celda (`isnull()`):** `True` (cuenta como **1**) significa que la celda **es nula**; `False` (cuenta como **0**) significa que **no lo es**.
- **Por columna (`sum()`):** el número no es un 0 o un 1, sino **cuántas celdas nulas** tiene la columna. `0` significa «ninguna nula»; `7` significa «siete nulas».

```
columna X:  [dato, NaN, dato, NaN, dato]
isnull():   [False, True, False, True, False]
sum():      0+1+0+1+0 = 2   → 2 nulos
```

**🔧 Nivel técnico:** `sum()` trata los booleanos como enteros (`True == 1`, `False == 0`). Para contar **no nulos**: `df.notnull().sum()` o `df.count()`. En cada columna se cumple `df.isnull().sum() + df.count() == len(df)`.

**✅ Idea clave:** `isnull()` marca con `True` lo que está vacío; `sum()` cuenta cuántos `True` hay.

---

### [2026-12-11] Markdown: encabezados (`#`) y cómo cambiar el tamaño de un bloque
**❓ Duda:** ¿Cuál es el máximo de `#` y cómo hago que afecten a todo el texto de la celda?

**🌱 Nivel básico:** el máximo es 6 (`######`, el encabezado más pequeño). `#` es el más grande. Con 7 o más ya no es un encabezado. Además, `#` afecta solo a **su línea**; no existe un «encabezado de bloque» en Markdown. Opciones para texto pequeño en varias líneas:

1. Poner `######` al inicio de cada línea (válido, pero cada línea cuenta como sección).
2. Rodear el texto con `<small>` (recomendada):
```markdown
<small>

Texto con **Markdown** normal.

</small>
```
3. Un `<div style="font-size: 12px">…</div>`, que permite fijar el tamaño, pero GitHub elimina los estilos.

**🔧 Nivel técnico:** Markdown solo define formato de bloque para encabezados, listas, citas y código; no tiene un control de tamaño de texto. Para eso el renderizador acepta HTML en línea. Hay que dejar **líneas en blanco** dentro de la etiqueta para que el Markdown interior se siga interpretando. GitHub sanea el HTML: acepta etiquetas simples (`<small>`) y descarta atributos como `style`. Los encabezados alimentan el índice del notebook, por eso conviene usarlos solo para títulos.

**✅ Idea clave:** `#` es por línea; para un bloque pequeño, `<small>` con líneas en blanco.

---

### [2026-12-11] Nuevo DataFrame con features y número de valores únicos (`nunique`, `reset_index`)
**❓ Duda (ejercicio del notebook):** «Obtener un nuevo dataframe: en una columna las features (`feature`) y en la otra el número de valores únicos asociados (`n_values`)».

**🌱 Nivel básico:** queremos una tabla de dos columnas: el nombre de cada variable y cuántos valores distintos tiene. Pasos:
1. `df.nunique()` cuenta los valores distintos de cada columna (una columna con `e` y `p` vale 2).
2. `.reset_index()` convierte los nombres de las filas en una columna normal.
3. Se renombran las columnas a `feature` y `n_values`.

```python
n_values = df.nunique().reset_index()
n_values.columns = ["feature", "n_values"]
n_values
```

**🔧 Nivel técnico:**
- `nunique()` devuelve una `Series` con el nombre de columna como índice; por defecto excluye los `NaN` (`dropna=True`).
- `reset_index()` devuelve un `DataFrame` nuevo con índice `0..n-1` y la antigua etiqueta pasa a ser columna. La `Series` original no cambia.
- Asignar a `.columns` renombra por posición, que es más seguro que `rename(columns={"index": ...})`, porque el nombre de la columna que genera `reset_index` puede variar según la versión de pandas.
- Variante: `df.nunique().reset_index(name="n_values").rename(columns={"index": "feature"})`.

**Utilidad para el análisis:** una columna con 1 valor único es constante y no aporta información. Una con muchos valores tiene alta cardinalidad, relevante al codificar variables categóricas (por ejemplo, con *one-hot*). Ordenar: `n_values.sort_values("n_values", ascending=False)`.

**✅ Idea clave:** `nunique()` → `Series`; `reset_index()` la convierte en tabla.

---

### [2026-12-11] ¿Cómo sabemos que `stalk-root` tiene nulos encubiertos (`'?'`)?
**❓ Duda:** ¿Cómo sabemos que «`stalk-root` contiene el valor `'?'`, que en realidad es un valor desconocido (nulo encubierto)»?

**🌱 Nivel básico:** un *nulo encubierto* es un dato que falta, pero está escrito con otro símbolo (`?`, `-`, `desconocido`…). Pandas solo considera nulos `NaN` y `None`, así que no lo detecta. Se sabe por dos razones:
1. **Los datos:** `stalk-root` tiene `?` en 2480 de 8124 filas, y `df.info()` indica `8124 non-null` para esa columna: para pandas no falta nada.
2. **La documentación del dataset (UCI Mushroom):** indica que los valores faltantes se marcan con `?` y que están todos en `stalk-root`. Conviene confirmarlo en su página.

La frase la escribió el autor del curso (aparece en `originales/` y en `trabajo/`); es una interpretación correcta, y conviene validarla con los datos.

| `stalk-root` | Filas |
|---|---|
| `b` | 3776 |
| `?` | 2480 |
| `e` | 1120 |
| `c` | 556 |
| `r` | 192 |

**🔧 Nivel técnico:** `pd.read_csv` solo convierte a `NaN` una lista por defecto de marcadores (`""`, `"NA"`, `"NaN"`, `"null"`…); `?` no está. Soluciones: `pd.read_csv(..., na_values="?")` al leer, o `df.replace("?", np.nan)` después. Comprobaciones: `(df == "?").sum()` y `df["stalk-root"].value_counts()`. Tras convertir, `isnull().sum()` daría 2480 en `stalk-root`.

**✅ Idea clave:** un dato puede faltar sin ser `NaN`; hay que mirar los valores, no solo `isnull()`.

---

### [2026-12-11] «Observad dos cosas»: qué se deduce de `n_values` y qué no
**❓ Duda:** El notebook dice: «`veil-type` tiene un único valor → no aporta información» y «`stalk-root` contiene el valor `'?'`, que en realidad es un valor desconocido (nulo encubierto)». ¿Cómo sabemos eso?

**🌱 Nivel básico:** la tabla de valores únicos (`n_values`) dice **cuántos** valores distintos hay, no **cuáles**.
- **`veil-type`:** `n_values = 1`; comprobado, las 8124 filas valen `p`. Una columna constante no distingue unas setas de otras, así que no aporta información. **Se deduce de la tabla.**
- **`stalk-root`:** `n_values = 5` (`b`, `?`, `e`, `c`, `r`). El 5 no dice que uno sea `?`. Ese `?` se ve en otra celda que muestre los valores (`unique()`, `value_counts()`…). Y que `?` signifique «desconocido» es una **interpretación** del autor, basada en la documentación del dataset, no algo que se pruebe con código.

**🔧 Nivel técnico:** de los datos se puede inferir la cardinalidad (1 → constante) y la presencia del símbolo `?` (2480 filas, 8124 `non-null` en `df.info()`). No se puede inferir de los datos su significado; eso exige documentación o conocimiento del dominio. Es una inferencia razonable, no una prueba.

**✅ Idea clave:** distingue lo que dicen los datos (hechos) de lo que añade el autor (interpretación).

---

### [2026-12-11] ¿De dónde saca el profe lo del `?`? Cómo se encuentran «valores extraños»
**❓ Duda:** ¿Por qué el profe ha puesto ese comentario? ¿De dónde saca lo del `?`?

**🌱 Nivel básico:**
- La celda de `n_values` está **vacía** en el notebook: solo trae el enunciado. El comentario «Observad dos cosas» lo escribió pensando en el resultado de su solución, que aún no has generado.
- El título de la sección es «**Buscar valores extraños.** Para ello, ver los valores únicos en cada feature». El `?` es justo un valor extraño: todas las demás categorías son letras.
- Más abajo el profe lo confirma: «Aquí imputamos `?` con la moda», y `df.info()` marca `8124 non-null` para `stalk-root`, por eso es un nulo *encubierto*.
- Posibles orígenes (sin certeza de cuál usó): (1) conoce el dataset *Mushroom* de UCI, cuya documentación usa `?` para valores faltantes en `stalk-root`; (2) vio el `?` al mirar `unique()`; (3) miró una tabla de valores únicos por feature.
- Con `n_values` (solo un número) **no** se ve el `?`.

**🔧 Nivel técnico:**
```python
df["stalk-root"].unique()        # ['e', 'c', 'b', 'r', '?']
df["stalk-root"].value_counts()  # cuántas veces aparece cada valor
```
El proceso general para detectar nulos encubiertos es: 1) `isnull()` para los nulos reales; 2) `unique()` o `value_counts()` para buscar símbolos sospechosos (`?`, `-`, `NA`, `unknown`, espacios); 3) contrastar con la documentación del dataset; 4) tratarlos (eliminar filas, imputar con la moda o dejarlos como categoría propia).

**💬 Pregunta sugerida para el profe:** «¿Cómo identificaste que `?` era un valor desconocido? ¿Por la documentación?».

**✅ Idea clave:** detectar nulos encubiertos exige mirar los valores concretos y contrastarlos con la documentación.

---

### [2026-12-11] ¿Convertir strings a `category` para optimizar?
**❓ Duda:** Si todas las columnas son strings, ¿podemos convertirlas a categorías para optimizar los datos?

**🌱 Nivel básico:** sí. Un `string` guarda el texto completo en cada fila. Una `category` guarda cada valor distinto una sola vez y, en cada fila, un número pequeño que apunta a él. Con pocos valores distintos muy repetidos, como en las setas, ocupa mucho menos.

```python
df = df.astype("category")
df.info()   # compara la memoria antes y después
```

**Por qué aquí aporta poco:**
1. El dataset es pequeño (≈1,4 MB), así que ahorrar memoria es irrelevante.
2. Para clustering hay que pasar a números de todas formas: `KMeans` y `PCA` no aceptan `category` ni texto. Hay que usar *one-hot encoding* (`pd.get_dummies`) u otro codificador.

**🔧 Nivel técnico:** una `Categorical` guarda un array de `categories` y otro de `codes` (enteros pequeños, normalmente `int8`), y acelera `groupby` o `value_counts`. Conviene con cardinalidad baja y muchas filas. Puede ayudar como paso intermedio, porque `get_dummies` y los codificadores de scikit-learn trabajan bien con ella. **Cuidado:** `.cat.codes` genera números (0, 1, 2…) que sugieren un orden inexistente en estas variables; usarlos directamente en `KMeans` introduce distancias sin significado. Para variables sin orden, *one-hot*. En el `df.info()` actual aparece `str(23)` (tipo de texto de pandas recientes); tras convertir saldría `category(23)`.

**✅ Idea clave:** `category` ahorra memoria, pero no sustituye a la codificación numérica que exige el clustering.

---

### [2026-12-11] Fechas de los commits y plazo de entrega
**❓ Duda:** Si subo el repositorio antes del plazo y lo edito el fin de semana, ¿los commits llevan fecha?

**🌱 Nivel básico:** sí. Cada commit guarda la fecha y hora en que se hizo, y GitHub las muestra en *Commits* y en el historial de cada fichero. Quien revise el repositorio verá lo último, pero también que hubo cambios después del plazo. Cambiar las fechas a mano es posible, pero equivale a falsear la entrega y no es una opción válida.

**Qué hacer:**
1. Entregar a tiempo lo que esté hecho.
2. Preguntar al profe si admite cambios posteriores.
3. Marcar la versión entregada con una etiqueta: `git tag entrega-v1` y `git push origin entrega-v1`.
4. Si lo acepta, trabajar los cambios posteriores en otra rama (`mejoras`) y fusionar al final.

**🔧 Nivel técnico:** un commit tiene `AuthorDate` y `CommitDate`; se ven con `git log --format=fuller`. El `push` no añade fecha al commit, pero GitHub registra la actividad con sus propios sellos de tiempo. Para ver el estado en el momento del plazo: `git log --until="2026-12-11 23:59"`. Una etiqueta (*tag*) apunta a un commit concreto y sirve como «foto» de lo entregado.

**✅ Idea clave:** el historial de Git es un registro honesto; lo seguro es entregar a tiempo y acordar con el profe lo posterior.

---

### [2026-12-11] Ver los valores únicos de todas las columnas (diccionarios y *dict comprehension*)
**❓ Duda:** ¿Puedo ver todos los valores de todas las columnas con algo parecido a `df["stalk-root"].unique()`, «creando una librería»?

**🌱 Nivel básico:** sí. Lo que se quiere decir con «librería» es un **diccionario** (`dict`): pares clave → valor. Una *librería* (`library`) es un paquete de código ajeno, como pandas.
```python
valores = {col: df[col].unique() for col in df.columns}
valores["stalk-root"]      # array(['e', 'c', 'b', 'r', '?'])
```
Se lee: «para cada columna `col` de `df`, la clave es `col` y el valor son sus valores únicos». Verlos todos:
```python
for col, vals in valores.items():
    print(f"{col}: {list(vals)}")
```
Versión en tabla (junta el ejercicio de `n_values` con los valores concretos):
```python
unicos = pd.DataFrame({
    "feature": df.columns,
    "n_values": [df[c].nunique() for c in df.columns],
    "valores": [sorted(df[c].unique()) for c in df.columns],
})
unicos
```
Para buscar valores raros, `value_counts()` es más informativo porque además da el recuento de cada valor.

**🔧 Nivel técnico:** `unique()` devuelve un `ndarray` en orden de aparición e incluye `NaN`; `nunique()` lo excluye por defecto. `sorted()` falla si mezcla tipos (texto y números). Un diccionario es una tabla hash: buscar por clave es inmediato. Una *dict comprehension* tiene la forma `{clave: valor for elemento in iterable}`.

**✅ Idea clave:** «librería» ≠ diccionario. Un diccionario con comprensión recorre todas las columnas en una línea.

---

### [2026-12-11] Imputar el `?` de `stalk-root` con la moda
**❓ Duda (ejercicio del notebook):** «Imputaciones. Podéis quitar esos puntos (fila entera), imputar con la moda o dejar ese valor como una posibilidad más. Aquí imputamos `?` con la moda».

**🌱 Nivel básico:** hay tres formas de tratar los `?`.
| Opción | Qué hace | Coste |
|---|---|---|
| Quitar filas | Elimina las filas con `?` | Se pierden 2480 de 8124 (30 %) |
| **Imputar con la moda** | Sustituye `?` por el valor más frecuente | Se conservan todas las filas, pero se inventan datos |
| Dejar como categoría | Trata `?` como una categoría más | No se inventa nada, pero se mantiene un valor poco informativo |

Solución del ejercicio:
```python
moda = df.loc[df["stalk-root"] != "?", "stalk-root"].mode()[0]
df["stalk-root"] = df["stalk-root"].replace("?", moda)
df["stalk-root"].value_counts()   # comprobar que ya no hay '?'
```
La moda se calcula sin contar los `?`, para que el propio `?` no influya.

**🔧 Nivel técnico:** `df.loc[condición, "col"]` filtra filas y selecciona la columna. `.mode()` devuelve una `Series` (puede haber empates), por eso `[0]`. `replace` devuelve una nueva columna que se reasigna; `df` no cambia hasta asignar. En estos datos la moda es `b` (3776 filas), que pasaría a 3776 + 2480 = 6256.

**⚠️ Reflexión crítica:** la moda no es neutra. Atribuir `b` al 30 % de las setas puede cambiar los clusters. En un trabajo serio conviene probar también «dejar `?` como categoría» y comparar resultados; es un buen punto para las conclusiones.

**✅ Idea clave:** imputar conserva filas pero inventa datos; conviene comparar alternativas.

---

### [2026-12-11] ¿Dónde le digo a Python que use la moda? (`.mode()`)
**❓ Duda:** En el código de imputación, ¿dónde se le dice a Python lo de la moda?

**🌱 Nivel básico:** en el método `.mode()` de la primera línea (en inglés, la moda es *mode*). La variable `moda` es solo un nombre que elegimos nosotros; podría llamarse `x` y funcionaría igual.

```python
moda = df.loc[df["stalk-root"] != "?", "stalk-root"].mode()[0]
df["stalk-root"] = df["stalk-root"].replace("?", moda)
```

| Trozo | Función |
|---|---|
| `df.loc[... != "?", "stalk-root"]` | Selecciona la columna sin las filas con `?` |
| `.mode()` | Calcula el valor más frecuente |
| `[0]` | Toma el primero (por si hay empate) |
| `moda = ...` | Guarda el resultado (`b`) en la variable |
| `.replace("?", moda)` | **Usa** la variable para sustituir |

**🔧 Nivel técnico:** `Series.mode()` devuelve una `Series` con los valores más frecuentes (varios si hay empate), por eso se indexa con `[0]`. En variables categóricas la moda es el único estadístico de tendencia central aplicable: la media y la mediana no se pueden calcular con letras.

**✅ Idea clave:** `moda` es un nombre de variable; el cálculo lo hace `.mode()`.

---

### [2026-12-11] `.mode()` = moda y vocabulario estadístico en pandas
**❓ Duda:** «Ah… ¿`.mode` es `.moda`?»

**🌱 Nivel básico:** sí, `mode` es la **moda** (el valor que más se repite). Las funciones de pandas y Python se escriben en inglés; `.moda()` no existe.

| Inglés (código) | Español |
|---|---|
| `mean()` | media |
| `median()` | mediana |
| `mode()` | moda |
| `std()` | desviación típica |
| `min()` / `max()` | mínimo / máximo |
| `count()` | recuento |

**🔧 Nivel técnico:** son métodos de `Series` y `DataFrame`. Para variables categóricas solo la moda tiene sentido; la media y la mediana exigen números.

**✅ Idea clave:** el código va en inglés; `moda` solo es el nombre de una variable.

---

### [2026-12-11] El operador `!=` (distinto de) y la máscara booleana
**❓ Duda:** ¿Por qué se usa `!=` en `df["stalk-root"] != "?"`?

**🌱 Nivel básico:** `!=` significa **«distinto de»**. Se usa para quedarse solo con las filas cuyo valor **no** es `?`. Así la moda se calcula sin contar los `?`: si los incluyéramos, el `?` podría ganar y imputaríamos `?` con `?`. Aquí no pasa (`b` 3776 filas frente a `?` 2480), pero la condición evita depender de esa casualidad.

| Operador | Significa |
|---|---|
| `==` | igual a |
| `!=` | distinto de |
| `>` / `<` | mayor / menor que |
| `>=` / `<=` | mayor o igual / menor o igual |

Ojo: `=` **asigna** (`x = 5`) y `==` **compara** (`x == 5`); confundirlos es un error típico al empezar.

**🔧 Nivel técnico:** la comparación devuelve una `Series` de `True`/`False`, una por fila. `df.loc[esa_serie, "col"]` conserva solo las filas con `True` (**máscara booleana**).

**✅ Idea clave:** `!=` crea una condición; `loc` la usa para filtrar filas.

---

## ⭐ DESTACADO · Fundamentos que se repiten en todo el análisis

> [!IMPORTANT]
> Estas tres ideas aparecen en casi cada celda de limpieza y exploración de datos. Merece la pena dominarlas.

### 1. Operadores de comparación → crean una condición (`True`/`False`)

| Operador | Significa | Ejemplo |
|---|---|---|
| `==` | igual a | `df["class"] == "e"` |
| **`!=`** | **distinto de** | `df["stalk-root"] != "?"` |
| `>` / `<` | mayor / menor que | `nulos > 0` |
| `>=` / `<=` | mayor o igual / menor o igual | `edad >= 18` |

> [!WARNING]
> `=` **asigna** (`x = 5`) y `==` **compara** (`x == 5`). Confundirlos es el error más típico al empezar.

### 2. Máscara booleana → filtrar filas con una condición
```python
df[df["stalk-root"] != "?"]                    # solo las filas que cumplen la condición
df.loc[df["stalk-root"] != "?", "stalk-root"]  # filas que cumplen + una columna concreta
```
La condición produce una `Series` de `True`/`False` (una por fila), y los corchetes o `loc` conservan solo las filas con `True`. Es el mismo mecanismo que `nulos[nulos > 0]`.

### 3. Estadísticos: el código va en inglés

| Inglés (código) | Español | Sirve para |
|---|---|---|
| `mean()` | media | variables numéricas |
| `median()` | mediana | variables numéricas (resistente a valores extremos) |
| **`mode()`** | **moda** | **variables categóricas** (la única aplicable con letras) |
| `std()` | desviación típica | dispersión |
| `min()` / `max()` | mínimo / máximo | rango |
| `count()` | recuento | datos no nulos |

> [!TIP]
> `moda` solo es el **nombre de una variable** que elegimos nosotros. El cálculo lo hace `.mode()`, y `.moda()` no existe.

### 🧩 Los tres juntos
```python
moda = df.loc[df["stalk-root"] != "?", "stalk-root"].mode()[0]
#              └──────── 2. máscara ────────┘       └ 3. estadístico
#                         └ 1. comparación
```

---

### [2026-12-11] Eliminar features con un solo valor (`nunique`, `drop`, *list comprehension*)
**❓ Duda (ejercicio del notebook):** «Dejar por el camino las features con un solo valor (no aportan nada)».

**🌱 Nivel básico:** una columna con un único valor no distingue unas setas de otras, así que se quita. En este dataset es `veil-type` (`p` en las 8124 filas).
```python
constantes = [col for col in df.columns if df[col].nunique() == 1]
print(constantes)                      # ['veil-type']
df = df.drop(columns=constantes)
df.shape                               # una columna menos
```
Versión corta:
```python
df = df.loc[:, df.nunique() > 1]
```
Pasos: 1) `nunique()` cuenta valores distintos; 2) se guardan los nombres de las columnas con 1; 3) `drop(columns=...)` las elimina.

**🔧 Nivel técnico:** `[col for col in df.columns if condición]` es una *list comprehension*, hermana de la *dict comprehension*. `df.loc[filas, columnas]`: antes filtrábamos filas (`loc[máscara, "col"]`); aquí se filtran **columnas** con `loc[:, máscara]`, donde `:` significa «todas las filas». `drop` devuelve un `DataFrame` nuevo, por eso se reasigna (`inplace=True` modifica en sitio, no recomendable). Detectar las constantes automáticamente es mejor que escribir el nombre a mano, porque sirve para cualquier dataset. Una columna constante tiene varianza cero; no aporta al clustering y con *one-hot* generaría una columna inútil.

**⚠️ Orden:** conviene hacerlo después de imputar los `?`; el recuento de `stalk-root` pasa de 5 a 4 valores, pero no afecta a esta decisión.

**✅ Idea clave:** buscar columnas con `nunique() == 1` y quitarlas con `drop`.

---

### [2026-12-11] `drop` de una columna que ya conozco (`axis` y `columns`)
**❓ Duda:** Si ya sé cuál es la columna constante, ¿no puedo hacer `df.drop('veil-type')`?

**🌱 Nivel básico:** puedes, pero hay que decirle que es una **columna**. Por defecto `drop` quita **filas**; sin más, busca una fila llamada `veil-type`, no la encuentra y da `KeyError`.
```python
df.drop("veil-type")                  # ❌ KeyError: busca una FILA
df = df.drop(columns="veil-type")     # ✅
df = df.drop("veil-type", axis=1)     # ✅ equivalente
df = df.drop(columns=["veil-type"])   # ✅ con lista (varias: ["a", "b"])
```

**🔧 Nivel técnico:** `axis=0` (por defecto) actúa sobre filas y `axis=1` sobre columnas; `columns=` es la forma más legible. `drop` devuelve un `DataFrame` nuevo, por eso hay que reasignarlo. Un nombre inexistente (por ejemplo, un fallo de escritura como `veil-typ2`) lanza `KeyError`; `errors="ignore"` lo silencia pero puede esconder erratas.

**Cuándo usar cada enfoque:** si ya sabes cuál es, `drop(columns="veil-type")` es lo más directo. Si quieres que sirva para cualquier dataset, detección automática con `nunique() == 1`. Buena práctica: detectar y comprobar con `print(constantes)` que sale solo `veil-type`.

**✅ Idea clave:** `drop` sin `columns=` o `axis=1` busca filas.

---

### [2026-12-11] Separar `X` (predictoras) de `y` (variable a predecir)
**❓ Duda:** «No me acuerdo: la X era la que tenemos que predecir y la y las predictoras».

**🌱 Nivel básico:** es al revés: **`X` son las predictoras y `y` es la variable a predecir.** Truco: viene de `y = f(x)`; la `y` es el resultado y la `x` lo que metes. `X` va en mayúscula porque es una tabla (varias columnas) e `y` en minúscula porque es una sola columna.
```python
X = df.drop(columns="class")   # todas las columnas menos class
y = df["class"]                # e (comestible) / p (venenosa)
```
- `X`: las características de cada seta (olor, color, forma…), lo que se conoce.
- `y`: la etiqueta que interesa, si es comestible o venenosa.

**🔧 Nivel técnico:** `X` es un `DataFrame` de forma `(n_filas, n_features)`; `y` es una `Series` de forma `(n_filas,)`. Es la convención de scikit-learn (`modelo.fit(X, y)`). `drop(columns=...)` devuelve una copia, así que `X` ya no contiene `class`.

**⚠️ Matiz en este proyecto (clustering = no supervisado):** el modelo **no usa `y`** para agrupar. Se separa para (1) entrenar solo con `X`, sin que el modelo vea la respuesta, y (2) comparar después los clusters con `y` para ver si coinciden con comestibles/venenosas. En aprendizaje supervisado, en cambio, `y` sí se usa para entrenar.

**✅ Idea clave:** `X` = entrada (tabla), `y` = lo que queremos predecir (columna).

---

## ⭐ DESTACADO · `pd.get_dummies` (one-hot encoding) no es «1, 2, 3»

**❓ Duda:** «Ahora viene `pd.get_dummies` para que sean 1, 2, 3».

**🌱 Nivel básico:** `get_dummies` **no** asigna 1, 2, 3. Crea **una columna por cada valor** de la variable, con 1 si la fila tiene ese valor y 0 si no:
```
odor: [a, l, n]          odor_a  odor_l  odor_n
                    →       1       0       0
                            0       1       0
                            0       0       1
```
```python
X = pd.get_dummies(X)                      # todas las columnas de texto
X = pd.get_dummies(X, dtype=int)           # 0/1 en lugar de True/False
X = pd.get_dummies(X, drop_first=True)     # quita una columna por variable (opcional)
```
Lo de «1, 2, 3» es *label encoding*: asigna un número a cada categoría.

| | Label encoding (1, 2, 3) | One-hot (`get_dummies`) |
|---|---|---|
| Columnas | 1 por variable | 1 por **valor** |
| Implica orden | **Sí**, aunque no exista | No |
| Distancias | Inventadas | Todas las categorías equidistantes |
| Uso | Variables con orden (talla S < M < L) | Variables sin orden (olor, color) |

Con `a`=1, `l`=2, `n`=3 el modelo creería que `n` es «el triple» de `a`; en olores o colores eso no significa nada.

**🔧 Nivel técnico:** `KMeans` mide distancias euclídeas. Con *label encoding*, `a` y `n` estarían a distancia 2 y `a` y `l` a 1, algo arbitrario que distorsiona los clusters. Con *one-hot*, cualquier par de categorías distintas está a la misma distancia (√2). Coste: aumenta el número de columnas (de 22 pasan a más de 100), lo que se llama aumento de dimensionalidad y motiva el uso posterior de PCA. Se aplica solo a `X`; `y` se deja como texto o se pasa a 0/1 solo para comparar.

**✅ Idea clave:** variables sin orden → *one-hot*; variables con orden → *label encoding*.

---

### [2026-12-11] Tipos de dato: `string` vs `category`, y tipos de variable
**❓ Duda:** «¿Cómo era lo de `string` vs ???».

**🌱 Nivel básico:** dos comparaciones posibles.
1. **Tipos de dato en pandas:** `string` (`str`) guarda el texto completo en cada fila; `category` guarda cada valor distinto una sola vez y, por fila, un código pequeño (ahorra memoria).
2. **Tipos de variable:**
| Tipo | Ejemplo | Cómo se pasa a número |
|---|---|---|
| Categórica **nominal** (sin orden) | olor, color | `get_dummies` (*one-hot*) |
| Categórica **ordinal** (con orden) | talla S < M < L | *label encoding* (1, 2, 3) |
| Numérica | edad, precio | ya lo es |

**🔧 Nivel técnico:** en `df.info()` aparece `str` en pandas recientes y `object` en versiones anteriores; ambos son columnas de texto.

**✅ Idea clave:** nominal → *one-hot*; ordinal → *label encoding*.

---

### [2026-12-11] Texto → números: codificación de variables categóricas
**❓ Duda:** «¿Cómo era lo de `string` vs números?».

**🌱 Nivel básico:** pasar de texto a números se llama **codificación de variables categóricas** (*categorical encoding*).
| Técnica | Resultado | Cuándo |
|---|---|---|
| *One-hot* (`get_dummies`) | Una columna 0/1 por cada valor | Sin orden (olor, color) |
| *Label encoding* | Un número por categoría (1, 2, 3) | Con orden (S < M < L) |

Tipos en `df.info()`: `str`/`object` (texto) frente a `int64` (enteros), `float64` (decimales) y `bool` (`True`/`False`, que cuentan como 1/0).

**🔧 Nivel técnico:** `pd.get_dummies(X)` → *one-hot* (da `bool`, o `int64` con `dtype=int`). `df[col].astype("category").cat.codes` → *label encoding*. `pd.to_numeric(serie)` convierte a número un texto que ya es número (`"3"` → `3`); con `"a"` da error.

**✅ Idea clave:** el nombre del proceso es *encoding*; elegir la técnica depende de si la variable tiene orden.

---

## ⭐ DESTACADO · Tipos de variables (estadística) vs tipos de dato (Python)

**❓ Duda:** «Los tipos de variables: string, lineal, continua…». Precisión: «lineal» no es un tipo; probablemente se quería decir **ordinal** o **discreta**. Y `string` no es un tipo de variable, es un tipo de dato.

**🌱 Nivel básico:**
```
Variables
├── Cualitativas (categóricas): describen una cualidad
│   ├── Nominal   → sin orden           (color, olor, sexo)
│   └── Ordinal   → con orden           (talla S<M<L, nivel bajo/medio/alto)
└── Cuantitativas (numéricas): se miden con números
    ├── Discreta  → valores contables   (nº de hijos, nº de anillos)
    └── Continua  → cualquier valor     (altura, precio, temperatura)
```
| Tipo | Pregunta para reconocerla | Ejemplo en setas |
|---|---|---|
| Nominal | ¿Son etiquetas sin orden? | `odor`, `cap-color` |
| Ordinal | ¿Son etiquetas con orden? | `ring-number`, si se interpreta con orden |
| Discreta | ¿Cuento unidades enteras? | número de anillos |
| Continua | ¿Puede tener decimales? | tamaño del sombrero (si estuviera medido) |

**🔧 Nivel técnico:** el **tipo de dato** (`str`, `int64`, `float64`, `bool`) es cómo se guarda en Python; el **tipo de variable** es su naturaleza estadística. Un `string` puede ser nominal, un `int64` puede ser discreta y un `float64` continua. El tipo determina las operaciones con sentido: en nominales, la moda; en ordinales, también la mediana; en cuantitativas, la media y la desviación típica. También decide la codificación (nominal → *one-hot*; ordinal → *label encoding*).

**Aplicado al dataset de setas:** casi todas las variables son **nominales** y no hay continuas, de ahí `get_dummies` y la elección del algoritmo de clustering.

**✅ Idea clave:** tipo de dato (cómo se guarda) ≠ tipo de variable (qué representa).

---

### [2026-12-11] `int` vs `float`
**❓ Duda / confirmación:** «`int` son números sin decimales, `float` con decimales».

**🌱 Nivel básico:** correcto.
| Tipo | Qué guarda | Ejemplo |
|---|---|---|
| `int` (`int64`) | Enteros, sin decimales | `3`, `-7`, `100` |
| `float` (`float64`) | Números con decimales | `3.5`, `0.001` |

**🔧 Nivel técnico:**
- Un `NaN` es un `float`: una columna de enteros con un nulo pasa a `float64` (`1, 2, NaN` → `1.0, 2.0, NaN`).
- Tipo de dato ≠ tipo de variable: un código postal es `int64` pero no se puede sumar ni promediar.
- El 64 son los bits que ocupa; `int8`, `int32`… gastan menos memoria si el rango es pequeño.

**✅ Idea clave:** `int` = enteros, `float` = decimales; un nulo convierte enteros en `float`.

---

### [2026-12-11] `get_dummies(df.drop("class"), drop_first=True)`: dos fallos
**❓ Duda:** el código `X = pd.get_dummies(df.drop("class"), drop_first=True)`.

**🌱 Nivel básico:**
1. **Falta `columns=`:** `df.drop("class")` busca una **fila** llamada `class` y da `KeyError`. Correcto: `df.drop(columns="class")`.
2. **`drop_first=True` no conviene en clustering.** Elimina la primera columna de cada variable; en regresión lineal evita redundancia, pero en clustering distorsiona las distancias.

Ejemplo con `odor` = `a`, `l`, `n` y `drop_first=True` (desaparece `odor_a`):
| Seta | odor_l | odor_n |
|---|---|---|
| a | 0 | 0 |
| l | 1 | 0 |
| n | 0 | 1 |

Distancias: `l`–`n` = √2, pero `a`–`l` = 1 y `a`–`n` = 1. La categoría eliminada queda más cerca de las demás que estas entre sí, una asimetría que no existe en los datos. Sin `drop_first`, las tres están a √2.

**Versión recomendada:**
```python
X = pd.get_dummies(df.drop(columns="class"), dtype=int)
X.shape
```

**🔧 Nivel técnico:** el *dummy variable trap* (multicolinealidad perfecta) solo afecta a modelos que invierten matrices, como la regresión lineal. `KMeans` y `PCA` no lo necesitan, y para ellos `drop_first=True` altera la geometría del espacio.

**✅ Idea clave:** `drop` sin `columns=` busca filas; en clustering, `get_dummies` sin `drop_first`.

---

### [2026-12-11] ¿Cómo sé el número de una celda? (`[17]` ≠ posición)
**❓ Duda:** «¿Cómo sé yo el número de la celda?».

**🌱 Nivel básico:** el `[17]` que aparece junto a una celda **no es su posición en el notebook**: es el **contador de ejecución** (la celda se ejecutó en 17º lugar desde que se inició el *kernel*). Puede coincidir con la posición o no. VS Code no muestra un número de posición.

Formas de identificar una celda:
- Copiar su contenido (`Ctrl + A` dentro de la celda y `Ctrl + C`) y pegarlo en el chat: es lo más fiable.
- Indicar el título de la sección anterior.
- Usar el panel **Outline (Esquema)** de la barra lateral, que lista los títulos de Markdown y permite saltar entre secciones.

**🔧 Nivel técnico:** `execution_count` se guarda en el `.ipynb` junto con cada celda y se reinicia al reiniciar el *kernel*. La posición es el índice de la celda en la lista `cells` del JSON del fichero. Un notebook sin guardar (`Ctrl + S`) no refleja en disco lo que se ve en pantalla.

**✅ Idea clave:** `[17]` = orden de ejecución, no posición.

---

### [2026-12-11] ¿Está mal `drop_first=True`?
**❓ Duda:** «`drop_first=True`, ¿está mal?».

**🌱 Nivel básico:** no está mal: funciona y es una decisión de diseño. Elimina una columna de cada variable (si `odor` tiene 9 valores, genera 8 columnas).
- **A favor:** menos columnas; evita la redundancia perfecta (*dummy variable trap*), que importa en regresión lineal; es habitual en tutoriales y posiblemente en la solución del profe.
- **En contra (clustering por distancias):** la categoría eliminada queda como «todo ceros», a distancia 1 de las demás, mientras que estas están a √2 entre sí. Es una asimetría que no existe en los datos y puede mover algo los clusters. Con 22 variables el efecto probablemente sea pequeño.

**Recomendación:** `pd.get_dummies(df.drop("class", axis=1), dtype=int)` (sin `drop_first`).

**🔧 Nivel técnico:** `KMeans` minimiza distancias euclídeas; con *one-hot* completo, todo par de categorías distintas está a √2. Con `drop_first=True` se rompe esa simetría. Para decidir con criterio: probar ambas versiones, aplicar el mismo clustering y comparar. Si salen casi iguales, la elección importa poco; si cambian, es un punto para las conclusiones. Es un argumento geométrico sólido, pero **no está verificado** en este dataset.

**✅ Idea clave:** `drop_first` es válido, pero en clustering introduce un sesgo innecesario; compara ambas.

---

### [2026-12-11] `train_test_split`: separar entrenamiento y prueba
**❓ Duda:** «`X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=42)` — nada que hacer, ¿no?».

**🌱 Nivel básico:** correcto, el código viene dado. Solo hace falta que `X` e `y` existan antes (si no, `NameError`).
| Parte | Significado |
|---|---|
| `train_test_split(X, y, ...)` | Divide los datos en dos grupos |
| `test_size=0.33` | 33 % a prueba (test), 67 % a entrenamiento (train) |
| `random_state=42` | Fija el azar: misma división cada vez |
| Las 4 variables | `X_train`, `y_train` (entrenar); `X_test`, `y_test` (evaluar) |

Analogía: estudiar con unos ejercicios y examinarte con otros que no has visto; si te examinas con los mismos, no sabes si has aprendido o memorizado.

**🔧 Nivel técnico:** la división es aleatoria y reproducible por `random_state` (el 42 es solo una convención). `X` e `y` se dividen a la vez para mantener cada fila emparejada con su etiqueta. Con 8124 filas salen ≈2681 de test y ≈5443 de entrenamiento. Requiere `from sklearn.model_selection import train_test_split`. Comprobación: `X_train.shape, X_test.shape`.

**⚠️ Matiz:** el clustering es no supervisado y en rigor no necesita esta división. Aquí se usa para evaluar si los clusters aprendidos con una parte generalizan a la otra; es un enfoque didáctico y válido.

**✅ Idea clave:** entrenar con una parte, evaluar con otra que el modelo no ha visto.

---

### [2026-12-11] PCA con scikit-learn y scatterplot coloreado
**❓ Duda (ejercicio):** `pca = ...  # método de sklearn`, `pca.fit(X_train)`, «representar en un scatterplot y poner en color las etiquetas de entrenamiento».

**🌱 Nivel básico:** el PCA (análisis de componentes principales) resume muchas columnas (más de 100 tras los *dummies*) en pocos «ejes nuevos» que conservan la mayor parte de la información, para poder dibujarlas en un plano. El color de los puntos permite ver si las setas comestibles y las venenosas quedan separadas.
```python
from sklearn.decomposition import PCA
import matplotlib.pyplot as plt

pca = PCA(n_components=2)
pca.fit(X_train)
X_train_pca = pca.transform(X_train)

plt.figure(figsize=(7, 5))
for etiqueta, color in [("e", "tab:green"), ("p", "tab:red")]:
    mascara = (y_train == etiqueta).to_numpy()
    plt.scatter(X_train_pca[mascara, 0], X_train_pca[mascara, 1],
                c=color, label=etiqueta, alpha=0.5, s=10)
plt.xlabel("PC1"); plt.ylabel("PC2")
plt.legend(title="class"); plt.title("PCA de las setas (entrenamiento)")
plt.show()
```
Versión corta con seaborn: `sns.scatterplot(x=X_train_pca[:, 0], y=X_train_pca[:, 1], hue=y_train, alpha=0.5)`.

**🔧 Nivel técnico:** `fit` calcula los componentes principales (direcciones de máxima varianza) **solo con `X_train`**, para no filtrar información del test. `transform` proyecta las filas y devuelve un array `(n_filas, 2)`. `.to_numpy()` evita problemas de índices al aplicar la máscara sobre un array. Varianza conservada: `pca.explained_variance_ratio_`.

**Interpretación:** si los dos colores forman grupos separados, el PCA captura la diferencia entre comestibles y venenosas; si se mezclan, dos componentes no bastan.

**✅ Idea clave:** `fit` aprende los ejes, `transform` proyecta los datos, y el color muestra si la estructura coincide con las etiquetas.

---

## ⭐ DESTACADO · ¿Qué es el PCA?

**❓ Duda:** «PCA, ¿qué es?».

**🌱 Nivel básico:** PCA = *Principal Component Analysis* (análisis de componentes principales). Es una técnica para **reducir el número de columnas** perdiendo la menor información posible.

**Analogía de la sombra:** un objeto en 3D (una taza) proyecta una sombra en 2D. Desde un mal ángulo la sombra es una línea que no distingue nada; desde un buen ángulo se ve casi toda la forma. El PCA busca **el mejor ángulo**.

**Para qué sirve aquí:** tras los *dummies* cada seta tiene más de 100 columnas, imposibles de dibujar. El PCA las resume en **2 ejes nuevos** (PC1 y PC2) para poder hacer un gráfico. Si comestibles y venenosas salen en zonas distintas, los datos tienen estructura aprovechable por un algoritmo de clustering.

**🔧 Nivel técnico:**
- Cada componente principal es una combinación lineal de las columnas originales.
- **PC1** es la dirección de mayor varianza; **PC2** es la siguiente, perpendicular a PC1.
- Se obtienen de los autovectores de la matriz de covarianza (o por SVD); cada autovalor indica la varianza que explica ese componente.
- `pca.explained_variance_ratio_` da la fracción de información de cada uno (`[0.25, 0.12]` → dos ejes conservan el 37 %).

**Limitaciones:** se pierde información (dos componentes casi nunca lo explican todo), y los ejes nuevos son mezclas de columnas, sin significado directo como «olor» o «color».

**⚠️ PCA no es clustering:** no agrupa; solo resume y permite dibujar. El clustering (`KMeans`) viene después.

**✅ Idea clave:** PCA = buscar el mejor «ángulo de la sombra» para resumir muchas columnas en pocas.

---

### [2026-12-11] Error en el PCA: falta `transform` (`NameError`)
**❓ Duda:** la celda del PCA da error.

**🌱 Nivel básico:** faltaba la línea `X_train_pca = pca.transform(X_train)`. `fit` solo **aprende** los ejes; la proyección a 2 dimensiones la hace `transform`, y de ahí sale `X_train_pca`, usada en el `scatter`. Error esperado: `NameError: name 'X_train_pca' is not defined`.
```python
pca = PCA(n_components=2)
pca.fit(X_train)
X_train_pca = pca.transform(X_train)   # la que faltaba
```
**Cómo leer un error:** mira siempre la **última línea** del mensaje.
- `NameError: name 'PCA' is not defined` → falta `from sklearn.decomposition import PCA`.
- `NameError: name 'plt' is not defined` → falta `import matplotlib.pyplot as plt`.
- `NameError: ... 'y_train'` → falta ejecutar antes la celda de `train_test_split`.

**🔧 Nivel técnico:** `NameError` significa que Python no conoce ese nombre (nunca se creó o el *kernel* se reinició). `fit_transform(X_train)` hace ambas cosas a la vez; con el conjunto de test se usa solo `transform` para no recalcular los ejes con datos que el modelo no debe ver.

**✅ Idea clave:** `fit` aprende, `transform` aplica; sin `transform` no hay datos proyectados que dibujar.

---

### [2026-12-11] Colores `tab:` en matplotlib
**❓ Duda:** ¿Qué colores puedo poner en `tab:[color]`?

**🌱 Nivel básico:** los `tab:` son la paleta *Tableau* de matplotlib, con 10 colores: `tab:blue`, `tab:orange`, `tab:green`, `tab:red`, `tab:purple`, `tab:brown`, `tab:pink`, `tab:gray`, `tab:olive`, `tab:cyan`. Uso: `c="tab:purple"`. Otras opciones: nombres (`"gold"`, `"navy"`…), letras (`"r"`, `"g"`, `"b"`, `"k"`), hexadecimal (`"#2E86AB"`) o gris con un texto entre 0 y 1 (`"0.5"`).

**🔧 Nivel técnico:** son los 10 colores del ciclo por defecto de matplotlib (`tab10`), diseñados para ser distinguibles entre sí. Para listar todos los colores con nombre: `matplotlib.colors.CSS4_COLORS`.

**💡 Consejo:** verde/rojo para comestible/venenosa tiene lógica visual, pero para daltonismo rojo-verde se distinguen mejor `tab:blue` y `tab:orange`.

**✅ Idea clave:** `tab:` + uno de los 10 nombres de la paleta Tableau.

---

### [2026-12-11] Colores accesibles para daltonismo
**❓ Duda:** «Y para daltónicos, ¿gris y…?».

**🌱 Nivel básico:** combinaciones seguras para dos clases:
| Pareja | Nota |
|---|---|
| `tab:blue` + `tab:orange` | La más segura |
| `tab:blue` + `gold` / `tab:olive` | Mucho contraste de luminosidad |
| `black` + `gold` | Contraste máximo claro/oscuro |
| `tab:gray` + `tab:blue` | Vale, pero el gris se lee como «neutro» más que como clase |

Evitar: rojo + verde, verde + marrón, azul + morado, rosa + gris.

**Truco más robusto:** no depender solo del color; añadir otra forma a cada clase (`marker="o"` y `marker="^"`).

**Paleta Okabe-Ito** (apta para todos los daltonismos): `#0072B2` azul, `#E69F00` naranja, `#009E73` verde azulado, `#D55E00` rojo anaranjado, `#CC79A7` rosa.

**🔧 Nivel técnico:** un color tiene tono, saturación y luminosidad. El daltonismo rojo-verde confunde tonos de luminosidad parecida; por eso se eligen colores con **luminosidades distintas**. El gris no tiene tono, así que funciona como contraste de luminosidad con un color saturado.

**✅ Idea clave:** diferenciar por luminosidad y forma, no solo por tono.

---

### [2026-12-11] Random Forest como línea base (supervisado)
**❓ Duda (ejercicio):** «1. Definir el clasificador y el número de estimadores. 2. Entrenar en train. 3. Calcular la precisión sobre test».

**🌱 Nivel básico:** el notebook indica después que es un **Random Forest**, una línea base supervisada para saber cuánta información hay en los datos antes del clustering.
```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

rf = RandomForestClassifier(n_estimators=100, random_state=42)   # 1
rf.fit(X_train, y_train)                                          # 2
y_pred = rf.predict(X_test)                                       # 3
print("Precisión:", accuracy_score(y_test, y_pred))              # o rf.score(X_test, y_test)
```
- **Random Forest:** muchos árboles de decisión que votan; gana la respuesta más votada.
- **Estimadores:** número de árboles (`n_estimators=100`, razonable; más árboles = más estable pero más lento).
- **Precisión:** % de aciertos sobre `X_test`, que el modelo no vio al entrenar.

**🔧 Nivel técnico:** `random_state=42` fija el azar interno (cada árbol usa una muestra aleatoria). En un clasificador, `score` devuelve la **exactitud** (*accuracy*): aciertos / total. En estadística, *precision* es otra métrica (verdaderos positivos / predichos positivos); en el enunciado «precisión» significa *accuracy*. En setas se espera una exactitud muy alta (cercana al 100 %); expectativa, no dato verificado.

**⚠️ Detalle:** este paso es **supervisado** (usa `y_train`); sirve de referencia para comparar con el clustering no supervisado.

**✅ Idea clave:** definir (`RandomForestClassifier`), entrenar (`fit`), evaluar (`predict` + `accuracy_score`).

---

### [2026-12-11] Cómo crear el archivo `requirements.txt`
**❓ Duda:** «Tenemos que hacer el `requirements`. Explícame cómo se hace».

**🌱 Nivel básico:** `requirements.txt` es la **lista de la compra** de tu proyecto. Se guarda en la carpeta principal (raíz), junto al `README.md`, y sirve para que otra persona (o tu profe) pueda instalar de una vez todas las librerías necesarias con un solo comando: `pip install -r requirements.txt`.

Hay dos formas de crearlo:
1. **A mano (recomendada aquí):** creas el archivo `requirements.txt` en la raíz y escribes una librería por línea con las que realmente usan tus notebooks:
   ```text
   numpy
   pandas
   matplotlib
   seaborn
   scikit-learn
   ipykernel
   ```
2. **Automática (`pip freeze > requirements.txt`):** vuelca todas las librerías instaladas en tu Python actual. **Ojo:** si no tienes un entorno virtual limpio solo para este proyecto, meterá decenas de paquetes que no hacen falta.

**🔧 Nivel técnico:**
- **Nombre de import ≠ nombre de paquete:** en código escribes `import sklearn`, pero en PyPI (`pip`) el paquete se llama **`scikit-learn`**. Si pones `sklearn` en `requirements.txt`, `pip` dará error.
- **Versiones fijas vs. abiertas:** `pandas==2.2.3` fija la versión exacta (máxima reproducibilidad, pero puede fallar en otros SO o versiones de Python); `pandas` o `pandas>=2.0` instala la última compatible. Para ver tus versiones exactas sin ensuciar el archivo: `pip show numpy pandas matplotlib seaborn scikit-learn`.
- **Revisión en este proyecto:** los 5 notebooks de `originales/` y `trabajo/` importan únicamente `numpy`, `pandas`, `matplotlib`, `seaborn` y `scikit-learn`. Si más adelante añades otra librería (p. ej., `scipy` o `itables`), hay que añadirla al archivo.

**✅ Idea clave:** `requirements.txt` va en la raíz, lleva una librería por línea y usa el nombre de `pip` (`scikit-learn`, no `sklearn`).

---

### [2026-12-11] Formato de `requirements.txt`: una librería por línea
**❓ Duda:** «¿Así vale? `pandas numpy seaborn matplotlib scikit-learn` (todo en la misma línea)».

**🌱 Nivel básico:** **no**, así dará error. En `requirements.txt` tiene que ir **una librería en cada línea**, con un salto de línea (Enter) entre ellas.

```text
pandas
numpy
seaborn
matplotlib
scikit-learn
```

**🔧 Nivel técnico:** `pip install -r requirements.txt` lee el archivo línea a línea y pasa cada línea al parser de requisitos (PEP 508). Si encuentra varios nombres separados por espacios en una sola línea, lanza `ERROR: Invalid requirement`. (En cambio, directamente en la terminal sí puedes escribir `pip install pandas numpy ...` separados por espacios, porque ahí son argumentos distintos del comando.)

**✅ Idea clave:** en la terminal van separados por espacios; en `requirements.txt`, **uno por línea**.

---

### [2026-12-11] Comentarios en `requirements.txt`
**❓ Duda:** «¿Aquí puedo escribir yo comentarios?» (en `requirements.txt`).

**🌱 Nivel básico:** **sí**, usando `#` igual que en Python o en `.gitignore`. Todo lo que va detrás de `#` es ignorado por `pip`. Puedes poner comentarios en su propia línea o al final de una línea (dejando un espacio antes de `#`):
```text
# Librerías del proyecto de clustering
pandas          # manejo de tablas
numpy
seaborn
matplotlib
scikit-learn    # algoritmos de ML y PCA
```

**🔧 Nivel técnico:** el formato de `requirements.txt` de `pip` ignora líneas vacías y todo texto a partir de `#` precedido por inicio de línea o espacio en blanco. Esto sirve para agrupar dependencias por bloque (análisis, visualización, modelado) o explicar por qué se fijó una versión.

**✅ Idea clave:** en `requirements.txt` los comentarios van con `#`.

---

### [2026-12-11] Bucle `for` para elegir cuántas componentes de PCA usar (con Random Forest)
**❓ Duda (ejercicio):** completar el bucle que prueba distintos números de componentes de PCA, entrena Random Forest y grafica el `score` en test.

**🌱 Nivel básico:** queremos saber cuántas «columnas resumen» (componentes de PCA) bastan para que el Random Forest siga acertando casi igual de bien. Para eso probamos con 1, 2, 3… hasta 20 componentes, uno tras otro, en un bucle `for`, y vamos apuntando la nota (`score`) de cada intento en la lista `scores` con `.append(...)`. Al final dibujamos la curva con `sns.lineplot`: donde la línea se aplana (hacia ~10 componentes), ya no compensa añadir más.

```python
n_features = range(1, 21)   # probamos de 1 a 20 componentes
scores = []

for n in n_features:
    # 1. Definir y ajustar PCA sobre X_train
    pca = PCA(n_components=n)
    X_train_pca = pca.fit_transform(X_train)
    X_test_pca = pca.transform(X_test)

    # 2. Entrenar Random Forest sobre los datos reducidos
    rf = RandomForestClassifier(n_estimators=100, random_state=42)
    rf.fit(X_train_pca, y_train)

    # 3. Guardar el score en test
    scores.append(rf.score(X_test_pca, y_test))

sns.lineplot(x=list(n_features), y=scores)
```

**🔧 Nivel técnico:**
- `range(1, 21)` genera los enteros del 1 al 20 (el límite superior es exclusivo).
- **`fit_transform(X_train)` vs `transform(X_test)` (regla contra *data leakage*):** el PCA aprende los ejes **solo** con `X_train` y aplica esos mismos ejes a `X_test`. Llamar a `fit` sobre `X_test` sería «hacer trampas» (fuga de datos) porque los ejes se adaptarían al conjunto de evaluación.
- `rf.score(X_test_pca, y_test)` devuelve directamente la exactitud (*accuracy*) en test sin necesidad de llamar antes a `predict` y `accuracy_score`.
- `scores.append(valor)` añade un elemento al final de la lista en cada iteración del bucle.

**✅ Idea clave:** el bucle automatiza las pruebas; siempre `fit` solo en `train` y `transform` en `test`.

---

### [2026-12-11] Cambiar las marcas del eje X en seaborn (`plt.xticks` y `range` con paso)
**❓ Duda:** «¿Cómo le digo a seaborn que no haga el eje X de 5 en 5 sino de 2 en 2?».

**🌱 Nivel básico:** seaborn dibuja encima de matplotlib, así que las marcas del eje X se controlan con `plt.xticks(...)`. Para ir de 2 en 2 se usa `range(inicio, fin, paso)`:
```python
sns.lineplot(x=list(n_features), y=scores)
plt.xticks(range(2, 21, 2))   # marcas: 2, 4, 6, 8, ..., 20
plt.show()
```
- El primer número (`2`) es dónde empieza.
- El segundo (`21`) es dónde para (sin incluirlo).
- El tercero (`2`) es el salto (de 2 en 2). Si quisieras 1, 3, 5… pondrías `range(1, 21, 2)`.

**🔧 Nivel técnico:** `sns.lineplot` devuelve un objeto `Axes` de matplotlib (`ax = sns.lineplot(...)`). Puedes fijar los *ticks* con `plt.xticks(...)` (interfaz pyplot) o con `ax.set_xticks(range(2, 21, 2))` (interfaz orientada a objetos). Para que sea automático independientemente del rango máximo, matplotlib ofrece `matplotlib.ticker.MultipleLocator(2)`. Para el eje Y el equivalente es `plt.yticks(...)`.

**✅ Idea clave:** `plt.xticks(range(inicio, fin, paso))` fija exactamente qué números aparecen en el eje X.

---

### [2026-12-11] Hacer zoom en un eje (`plt.ylim` / `plt.xlim`)
**❓ Duda:** «¿Cómo modifico el gráfico para que en el eje Y solo se vea desde `0.98` hasta `1`?».

**🌱 Nivel básico:** se usa `plt.ylim(mínimo, máximo)` justo después de dibujar el gráfico (para el eje X es `plt.xlim(...)`):
```python
sns.lineplot(x=list(n_features), y=scores)
plt.ylim(0.98, 1.001)   # 1.001 deja un pelín de margen arriba para que no se corte la línea
plt.show()
```
Diferencia clave:
- `plt.yticks(...)` decide **qué marcas/números** se escriben en el eje.
- `plt.ylim(...)` decide **el tramo visible** (el zoom).

**🔧 Nivel técnico:** `plt.ylim(bottom, top)` (o `ax.set_ylim(0.98, 1.001)`) recorta la ventana de visualización del `Axes` sin eliminar ni modificar los datos subyacentes; los puntos por debajo de `0.98` (como `n=1, 2, 3`) simplemente quedan fuera del encuadre. **Ojo en visualización de datos:** recortar el eje Y amplifica diferencias muy pequeñas (p. ej. entre `0.997` y `0.999`); es útil para inspeccionar detalles, pero en un informe conviene indicarlo en el título («Zoom en Y: 0.98–1.00») para no engañar al lector.

**✅ Idea clave:** `ylim`/`xlim` = zoom del eje; `yticks`/`xticks` = marcas mostradas.

---

### [2026-12-11] t-SNE: reducción no lineal para visualizar
**❓ Duda (ejercicio):** «1. Tomar una muestra de `X_train` (t-SNE es lento). 2. Definir `TSNE(n_components=2, ...)` y ajustar. 3. Pintar el embedding coloreado por la etiqueta».

**🌱 Nivel básico:** igual que PCA, **t-SNE** reduce muchas columnas a 2 dimensiones para poder dibujarlas, pero de forma **no lineal**: en vez de proyectar una sombra recta, intenta que las setas parecidas («vecinas») sigan juntas en el mapa 2D. Por eso suele separar los grupos mucho más claramente que PCA.
- **Muestra:** t-SNE compara cada punto con los demás y es lento; con 1500 filas ya se ve el patrón en pocos segundos.
- **Embedding:** es simplemente el resultado (las nuevas coordenadas 2D de cada punto).

```python
from sklearn.manifold import TSNE

# 1. Tomar una muestra de X_train (y las mismas filas de y_train)
X_sample = X_train.sample(n=1500, random_state=42)
y_sample = y_train.loc[X_sample.index]

# 2. Definir TSNE y ajustar
tsne = TSNE(n_components=2, perplexity=30, random_state=42)
X_tsne = tsne.fit_transform(X_sample)

# 3. Pintar el embedding coloreado por la etiqueta
plt.figure(figsize=(7, 5))
sns.scatterplot(x=X_tsne[:, 0], y=X_tsne[:, 1], hue=y_sample, alpha=0.6, s=20)
plt.title("t-SNE de las setas (muestra de entrenamiento)")
plt.xlabel("t-SNE 1")
plt.ylabel("t-SNE 2")
plt.show()
```

**🔧 Nivel técnico:**
- `y_train.loc[X_sample.index]` usa el índice de la muestra para asegurar que cada fila conserve exactamente su etiqueta.
- `perplexity` (por defecto 30; típico 5–50) regula el equilibrio entre estructura local y global (aprox. cuántos vecinos considera cada punto).
- **Diferencia clave con PCA:** t-SNE **no tiene `.transform()`** para datos nuevos (solo `fit_transform`). Por tanto sirve para **visualizar**, no para transformar `X_test` ni como preprocesado de un clasificador.
- **Cautela al leer el gráfico:** los grupos cercanos sí reflejan similitud, pero el tamaño de las manchas y las distancias entre grupos muy separados no deben interpretarse literalmente.

**✅ Idea clave:** PCA = sombra recta (rápido y reutilizable con `transform`); t-SNE = mapa de vecinos (solo para visualizar, suele separar mejor los grupos).

---

### [2026-12-11] ¿Merece la pena añadir un eje Z (3D) en PCA o t-SNE?
**❓ Duda:** «¿Y poner el eje Z? ¿Ayudaría?».

**🌱 Nivel básico:** se puede (`n_components=3`), pero en un notebook estático **casi nunca ayuda** y suele leerse peor:
- En una pantalla plana cuesta percibir la profundidad: dos puntos que parecen juntos pueden estar muy separados en Z.
- Un gráfico 3D solo merece la pena si puedes **rotarlo con el ratón** (por ejemplo con `plotly`), y los gráficos interactivos no se muestran bien en el visor de GitHub.
- Además, en t-SNE 2D los grupos ya suelen quedar muy bien separados, y calcularlo en 3D es más lento.

**🔧 Nivel técnico:**
- Con `n_components=3`, en PCA sí ganas la varianza explicada de PC3, pero suele interpretarse mejor dibujando pares 2D (`PC1 vs PC2`, `PC1 vs PC3`, `PC2 vs PC3`, por ejemplo con `sns.pairplot`) que con un cubo 3D estático.
- En matplotlib se dibuja pasando `projection="3d"` al subplot:
```python
fig = plt.figure(figsize=(7, 5))
ax = fig.add_subplot(111, projection="3d")
ax.scatter(X_3d[:, 0], X_3d[:, 1], X_3d[:, 2], c=(y_sample == "p"), alpha=0.5, s=10)
```
- **Regla práctica en visualización:** usa 2D por defecto; añade 3D solo si es interactivo y la tercera dimensión revela una separación que en 2D quedaba solapada.

**✅ Idea clave:** 3D estático confunde más que ayuda; si quieres ver 3 dimensiones, mejor varios gráficos 2D (o un 3D interactivo).

---

### [2026-12-11] Elegir colores en `sns.scatterplot` con `palette`
**❓ Duda:** «Quiero que los colores del scatterplot sean naranja y azul».

**🌱 Nivel básico:** en `seaborn`, cuando coloreas por categoría (`hue=...`), el parámetro de colores se llama **`palette`**. Lo mejor es pasarle un diccionario que dice qué color va con cada etiqueta:
```python
sns.scatterplot(
    x=X_tsne[:, 0], y=X_tsne[:, 1],
    hue=y_sample,
    palette={"e": "tab:blue", "p": "tab:orange"},
    alpha=0.6, s=20
)
```

**🔧 Nivel técnico:** pasar un `dict` (`{"e": "tab:blue", "p": "tab:orange"}`) es mejor que una lista (`["tab:blue", "tab:orange"]`) porque fija la correspondencia exacta etiqueta → color aunque cambie el orden en que aparecen las clases en una muestra aleatoria. También admite códigos hexadecimales (p. ej. Okabe-Ito: `{"e": "#0072B2", "p": "#E69F00"}`).

**✅ Idea clave:** en `seaborn`, `hue` decide **qué** separa colores y `palette={...}` decide **cuáles**.

---

### [2026-12-11] Reducir `X` completo a 10 componentes (`X_red`) antes del clustering
**❓ Duda (inicio de la sección Clustering):** «Reducir `X` (one-hot completo) a 10 componentes con PCA → `X_red`».

**🌱 Nivel básico:** antes vimos con la curva de Random Forest que con ~10 componentes de PCA ya se conserva casi toda la información útil. Ahora comprimimos **todo `X`** (todas las filas, sin dividir en train/test) a 10 columnas y lo guardamos en `X_red`. Así los algoritmos de clustering tardan menos y sufren menos ruido.
```python
pca_10 = PCA(n_components=10, random_state=42)
X_red = pca_10.fit_transform(X)

print("Forma de X_red:", X_red.shape)
print(f"Varianza explicada acumulada: {pca_10.explained_variance_ratio_.sum():.2%}")
```

**🔧 Nivel técnico:** a diferencia de la parte supervisada (donde hacíamos `fit` solo en `X_train`), en clustering no supervisado queremos descubrir la estructura de **todo el conjunto de datos**, por eso aplicamos `fit_transform(X)` al one-hot completo. Además, en espacios de alta dimensión (>100 columnas) las distancias euclídeas pierden contraste (*maldición de la dimensionalidad*); reducir primero con PCA a 10 componentes mejora el rendimiento y la estabilidad de algoritmos basados en distancias como K-Means o DBSCAN.

**✅ Idea clave:** PCA(10) sobre todo `X` → `X_red` como base limpia y rápida para el clustering.

---

## ⭐ DESTACADO · K-Means: método del codo (inercia) y Silhouette

**❓ Duda (ejercicio):** probar distintos valores de `k` en `KMeans` sobre `X_red`, guardar `inertia_` y `silhouette_score`, y pintar ambas curvas.

**🌱 Nivel básico:** K-Means necesita que tú le digas **cuántos grupos (`k`)** buscar. Como en no supervisado no lo sabemos de antemano, probamos varios `k` (de 2 a 10) y miramos dos pistas:
- **Inercia (método del codo):** mide lo «apretados» que están los puntos alrededor del centro de su grupo. Siempre baja al añadir más grupos; buscamos el **codo** (donde la bajada se frena).
- **Silhouette:** nota entre `-1` y `+1` que mide si cada punto está bien metido en su grupo y lejos de los demás. **Cuanto más alto, mejor.**

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

k_values = range(2, 11)   # empieza en 2: con k=1 silhouette da error
inercias, silhouettes = [], []

for k in k_values:
    km = KMeans(n_clusters=k, random_state=42, n_init="auto")
    labels = km.fit_predict(X_red)
    inercias.append(km.inertia_)
    silhouettes.append(silhouette_score(X_red, labels))

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].plot(list(k_values), inercias, marker="o")
axes[0].set_title("Método del codo (Inercia)")
axes[0].set_xlabel("k"); axes[0].set_ylabel("Inercia")

axes[1].plot(list(k_values), silhouettes, marker="o", color="tab:orange")
axes[1].set_title("Coeficiente de Silhouette")
axes[1].set_xlabel("k"); axes[1].set_ylabel("Silhouette")

plt.tight_layout()
plt.show()
```

**🔧 Nivel técnico:**
- **Por qué `k` empieza en 2:** `silhouette_score` calcula $s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}$, donde $a(i)$ es la distancia media a su propio cluster y $b(i)$ al cluster vecino más cercano. Con $k=1$ no existe cluster vecino y lanza `ValueError`.
- `km.fit_predict(X_red)` ajusta los centroides y devuelve `km.labels_` (array de enteros `0..k-1`).
- `km.inertia_` es la suma de distancias euclídeas al cuadrado de cada punto a su centroide (*WCSS*).
- Si `silhouette_score` tarda demasiado en un dataset grande, acepta `sample_size=2000, random_state=42` para estimarlo sobre una muestra.
- `plt.subplots(1, 2)` crea 1 fila con 2 gráficos (`axes[0]` izquierda, `axes[1]` derecha).

**✅ Idea clave:** el codo busca dónde se frena la caída de inercia; silhouette busca el pico más alto. `k` siempre ≥ 2.

---

### [2026-12-11] Error `TypeError: 'list' object is not callable` (`silhouettes` vs `silhouette_score`)
**❓ Duda:** en la línea `silhouettes.append(silhouettes(X_red, km.labels_))` da error.

**🌱 Nivel básico:** pusiste el nombre de tu **lista** (`silhouettes`) con paréntesis como si fuera una función, en vez del nombre de la función de sklearn (**`silhouette_score`**). Además faltaba importarla arriba.
```python
from sklearn.metrics import silhouette_score   # arriba, junto al import de KMeans
...
silhouettes.append(silhouette_score(X_red, km.labels_))   # ← función, no la lista
```

**🔧 Nivel técnico:** en Python, poner `()` detrás de algo significa «llamarlo como función». Como `silhouettes` es una `list` (creada con `[]`), Python lanza `TypeError: 'list' object is not callable` («una lista no se puede llamar»). También es muy frecuente que ocurra cuando pisas el nombre de una función con una variable (p. ej. `list = [1, 2]`). Usar `km.fit(X_red)` y luego `km.labels_` es totalmente equivalente a `labels = km.fit_predict(X_red)`.

**✅ Idea clave:** la lista se llama `silhouettes`; la función que calcula la métrica se llama `silhouette_score`.

---

### [2026-12-11] Cuidado con los alias (`as`) al importar
**❓ Duda:** en `from sklearn.metrics import silhouette_score as silhouettes` seguido de `inercias, silhouettes = [], []`, da error.

**🌱 Nivel básico:** poner `as silhouettes` le cambia el nombre a la función, y dos líneas más abajo `silhouettes = []` **borra** esa función y guarda en su lugar una lista vacía. Además, en `silhouettes_score` sobraba la `s` del medio: es **`silhouette_score`** (en singular).

**🔧 Nivel técnico:** en Python los nombres de funciones y variables comparten el mismo espacio de nombres (*namespace*). Si haces `import f as x` y luego `x = []`, el nombre `x` pasa a apuntar a la lista y pierdes la referencia a la función.

**✅ Idea clave:** no uses `as` con el mismo nombre que una variable tuya; deja `from sklearn.metrics import silhouette_score`.

---

### [2026-12-11] Interpretar Codo + Silhouette: `k=6` (estructura) vs `k=2` (clases)
**❓ Duda:** «Según estos gráficos, 6 clusters, ¿no?».

**🌱 Nivel básico:** **sí, clavado.** Las dos gráficas coinciden en **`k = 6`**:
- En el **codo (inercia)** la curva cae fuerte hasta `k = 6` y ahí se aplana.
- En **Silhouette** el pico máximo está claramente en `k = 6` (por encima de `0.40`, frente a `~0.27` en `k = 2`).

**¿Por qué salen 6 grupos si solo hay 2 clases (comestible/venenosa)?** Porque en la naturaleza hay **varios subtipos morfológicos** de setas comestibles y varios subtipos de setas venenosas. K-Means no conoce la etiqueta «comestible/venenosa», solo agrupa por parecido físico, y encuentra 6 familias bien separadas.

**🔧 Nivel técnico:** esto ilustra la diferencia entre el número de clusters **óptimo según métricas internas** (`k = 6`, mejor compacidad/separación en el espacio de features) y el número de **clases reales** del problema (`k = 2`). Cuando luego comparas `k = 6` con la etiqueta real mediante un `catplot`, es habitual ver que casi cada uno de los 6 clusters es «puro» (casi todo comestible o casi todo venenoso), incluso más puro que forzando `k = 2`.

**✅ Idea clave:** el `k` óptimo de los datos (`6`) no tiene por qué coincidir con el número de etiquetas (`2`); distinguir ambos en las conclusiones demuestra criterio analítico.

---

### [2026-12-11] K-Means final, `catplot`, ARI y NMI (comparar clusters con la etiqueta real)
**❓ Duda (ejercicio):** entrenar `KMeans`, pintar `sns.catplot(..., kind='count')` para ver cómo se reparten comestibles y venenosas en cada cluster, y calcular ARI y NMI frente a `y_bin`.

**🌱 Nivel básico:** como tenemos la etiqueta real (`class`), podemos hacer una «autopsia» a los clusters que ha creado K-Means sin verla:
- **`catplot` (`kind="count"`):** dibuja un gráfico de barras por cada cluster (`col="cluster"`), contando cuántas setas `e` y cuántas `p` cayeron dentro. Si un cluster es casi todo `e` y otro casi todo `p`, K-Means ha separado bien las clases.
- **ARI y NMI:** son dos notas de **0 a 1** que miden cuánto coinciden los clusters con la etiqueta real (`0` = puro azar, `1` = coincidencia perfecta).
- **¿Por qué no usamos `accuracy_score`?** Porque K-Means llama «0» y «1» a sus grupos al azar (no sabe cuál es comestible y cuál venenosa). Si K-Means acierta todo pero con los números al revés, `accuracy` daría `0.0`, mientras que ARI y NMI dan `1.0`.

```python
from sklearn.metrics import adjusted_rand_score, normalized_mutual_info_score

# Etiqueta binaria (0 = comestible 'e', 1 = venenosa 'p')
y_bin = (y == "p").astype(int)

# 1. Definir y entrenar KMeans (prueba k=2 como pide el texto, y luego k=6 para comparar)
kmeans = KMeans(n_clusters=2, random_state=42, n_init="auto")
kmeans.fit(X_red)

# 2. Catplot: distribución de la clase real dentro de cada cluster
df_res = pd.DataFrame({"cluster": kmeans.labels_, "class": y})
ax = sns.catplot(col="cluster", x="class", data=df_res, kind="count", col_wrap=4, height=3.5)
plt.show()

# 3. Métricas externas: ARI y NMI
print(f"ARI: {adjusted_rand_score(y_bin, kmeans.labels_):.4f}")
print(f"NMI: {normalized_mutual_info_score(y_bin, kmeans.labels_):.4f}")
```

**🔧 Nivel técnico:**
- **ARI (*Adjusted Rand Index*):** mide la proporción de pares de puntos que caen en el mismo (o distinto) grupo tanto en los clusters como en las clases reales, ajustado por el azar (puede ser ligeramente negativo si es peor que el azar; 0 = aleatorio; 1 = perfecto).
- **NMI (*Normalized Mutual Information*):** mide cuánta información sobre la clase real te da conocer el cluster, normalizado entre 0 y 1 (basado en entropía).
- Ambas son **métricas externas** (requieren conocer `y` real) e **invariantes a permutaciones** de las etiquetas de cluster.
- `col_wrap=4` en `catplot` hace que si hay más de 4 clusters (por ejemplo con `k=6`), baje a una segunda fila automáticamente.

**✅ Idea clave:** para evaluar clusters contra etiquetas reales no se usa `accuracy` sino **ARI** y **NMI**, porque los números de cluster son arbitrarios.

---

### [2026-12-11] `k = 6` vs `k = 2` en K-Means final: pureza vs ARI/NMI
**❓ Duda:** «¿No hemos visto que el `k` óptimo era 6?» (el texto del notebook habla de `k=2`, pero el código pide «el `k` obtenido» y usa `col_wrap=4`).

**🌱 Nivel básico:** **sí, tienes razón**: tu gráfico daba `k = 6` y el `col_wrap=4` del `catplot` está pensado justo para cuando hay más de 4 clusters. Lo que ocurre al comparar ambos:
- Con **`k = 6`**: cada cluster suele ser **más puro** (casi todo `e` o casi todo `p`), porque separa los subtipos naturales de setas.
- Con **`k = 2`**: fuerzas dos grupos para compararlos uno a uno con las dos etiquetas (`e` y `p`).

**🔧 Nivel técnico:** ARI y NMI comparan una partición de $k$ clusters contra una partición de 2 clases. Con $k=6$, aunque cada cluster sea puro (*homogeneidad* alta), las clases reales quedan divididas en varios clusters (*completitud* menor), lo que puede bajar ARI/NMI respecto a un buen $k=2$. Probar ambos (`for k in [2, 6]:`) y comentar la diferencia en el notebook es el enfoque más riguroso.

**✅ Idea clave:** `k = 6` es fiel a los datos (subgrupos puros); `k = 2` es fiel a la etiqueta (2 clases). Comparar ambos da la mejor conclusión.

---

### [2026-12-11] Leer el `catplot` de `k = 6`: pureza de clusters y no confundir `cluster = 2` con `k = 2`
**❓ Duda:** al ver los 6 gráficos, «¿es correcta la expresión *Pues... sí, era el cluster 2*?».

**🌱 Nivel básico:** ojo, no hay que confundir dos cosas distintas:
- **`k = 2`** significa «pedirle a K-Means que haga **2 grupos**».
- **`cluster = 2`** es simplemente **el tercer grupo** de tus 6 clusters (se numeran `0, 1, 2, 3, 4, 5`).

Lo que realmente muestra tu gráfico de `k = 6` es muy bueno:
- **Clusters 0 y 5:** prácticamente **100 % comestibles (`e`)**.
- **Clusters 1 y 3:** prácticamente **100 % venenosas (`p`)**.
- **Cluster 4:** mayoría de `e` con una pequeña proporción de `p`.
- **Cluster 2:** el **único grupo mezclado** (~730 `p` y ~940 `e`), donde K-Means no distingue bien unas de otras.

**🔧 Nivel técnico:** el resultado valida la elección de `k = 6` del método del codo y Silhouette: K-Means descubre subgrupos con altísima **pureza** (*homogeneidad*) sin haber visto `class`. El solapamiento queda concentrado en un único cluster (`cluster = 2`).

**✅ Idea clave:** en `k = 6`, cuatro clusters son casi puros; el `cluster = 2` es el único donde se mezclan comestibles y venenosas.

---

## ⭐ DESTACADO · ¿Se «elige» un cluster para Machine Learning? (Qué significa un cluster mezclado)

**❓ Duda:** «¿Esto quiere decir que para el machine learning habrá que usar el cluster 2?».

**🌱 Nivel básico:** **no**, no eliges «un cluster». Los 6 clusters son **las 6 cajas en las que K-Means ha repartido todas las setas** (cada seta está en una caja: 0, 1, 2, 3, 4 o 5).

El **cluster 2** no es el bueno; al revés, es el **punto débil** del agrupamiento:
- Si una seta cae en el **cluster 0 o 5** → casi seguro es **comestible (`e`)**.
- Si cae en el **cluster 1 o 3** → casi seguro es **venenosa (`p`)**.
- Si cae en el **cluster 2** → **incertidumbre** (hay casi mitad `e` y mitad `p`): K-Means no sabe separarlas ahí.

En Machine Learning no «usas el cluster 2», usas **todo el modelo K-Means con sus 6 clusters** (o, si quieres predecir con precisión si una seta es venenosa —donde un error mata—, usas un modelo supervisado como Random Forest, que sí sabe resolver también las setas del cluster 2).

**🔧 Nivel técnico:** un modelo de clustering define una **partición completa** del espacio de features en $k$ regiones. La utilidad de cada cluster para inferir una etiqueta externa depende de su **pureza**: alta pureza (clusters 0, 1, 3, 5) = baja entropía condicional $H(y \mid \text{cluster})$; baja pureza (cluster 2) = alta entropía, es decir, las distancias euclídeas en PCA(10) no separan linealmente esas muestras y se requiere un clasificador supervisado no lineal o más variables/algoritmos distintos (GMM, DBSCAN, etc.).

**✅ Idea clave:** no se elige un cluster; el modelo son los 6 clusters juntos, y el cluster 2 es precisamente la zona donde K-Means se confunde.

---

## ⭐ DESTACADO · Comparativa de algoritmos de clustering y métricas (Silhouette, Davies-Bouldin, Calinski-Harabasz, ARI)

**❓ Duda (ejercicio):** definir `evaluar(nombre, labels, X)` con 4 métricas, aplicarla a K-Means, Aglomerativo, GMM y DBSCAN sobre `X_red`, y montar un `DataFrame` comparativo.

**🌱 Nivel básico — Los 4 algoritmos:**
| Algoritmo | Cómo agrupa | ¿Le dices `k`? |
|---|---|---|
| **K-Means** | Busca grupos «redondos» alrededor de un centro (centroide). | Sí |
| **Aglomerativo** | Empieza con cada punto suelto y va fusionando los más cercanos (jerárquico). | Sí |
| **GMM** (*Gaussian Mixture*) | Ajusta «campanas» (elipses) y calcula probabilidades de pertenencia. | Sí |
| **DBSCAN** | Agrupa zonas **densas** de puntos y marca los aislados como ruido (`-1`). | No (`eps`, `min_samples`) |

**Las 4 métricas (cómo leer la tabla):**
| Métrica | Tipo | ¿Mejor alto o bajo? | Qué mide |
|---|---|---|---|
| **Silhouette** | Interna | **Más alto** (máx. 1) | Separación y compacidad |
| **Davies-Bouldin** | Interna | **Más bajo** (mín. 0) | Solapamiento entre clusters |
| **Calinski-Harabasz** | Interna | **Más alto** | Dispersión entre grupos vs. dentro |
| **ARI** | Externa (usa `y_bin`) | **Más alto** (máx. 1) | Coincidencia con la etiqueta real |

```python
from sklearn.cluster import KMeans, AgglomerativeClustering, DBSCAN
from sklearn.mixture import GaussianMixture
from sklearn.metrics import (
    silhouette_score, davies_bouldin_score,
    calinski_harabasz_score, adjusted_rand_score
)

def evaluar(nombre, labels, X):
    # Si un algoritmo (ej. DBSCAN) devuelve menos de 2 clusters, las métricas internas fallan
    n_clusters = len(set(labels) - {-1})
    if len(set(labels)) < 2:
        return {"Algoritmo": nombre, "Clusters": n_clusters, "Silhouette": np.nan,
                "Davies-Bouldin": np.nan, "Calinski-Harabasz": np.nan, "ARI": np.nan}
    return {
        "Algoritmo": nombre,
        "Clusters": n_clusters,
        "Silhouette": silhouette_score(X, labels),
        "Davies-Bouldin": davies_bouldin_score(X, labels),
        "Calinski-Harabasz": calinski_harabasz_score(X, labels),
        "ARI": adjusted_rand_score(y_bin, labels),
    }

resultados = [
    evaluar("K-Means (k=6)", KMeans(n_clusters=6, random_state=42, n_init="auto").fit_predict(X_red), X_red),
    evaluar("Aglomerativo (k=6)", AgglomerativeClustering(n_clusters=6).fit_predict(X_red), X_red),
    evaluar("GMM (k=6)", GaussianMixture(n_components=6, random_state=42).fit_predict(X_red), X_red),
    evaluar("DBSCAN", DBSCAN(eps=1.0, min_samples=10).fit_predict(X_red), X_red),
]

tabla_comp = pd.DataFrame(resultados).set_index("Algoritmo")
display(tabla_comp.round(4))
```

**🔧 Nivel técnico:**
- `GaussianMixture` usa el parámetro `n_components` en lugar de `n_clusters`.
- En DBSCAN, la etiqueta `-1` representa ruido (*outliers*). `len(set(labels) - {-1})` cuenta los clusters reales excluyendo el ruido. Si `eps` es muy pequeño todo queda como `-1`; si es muy grande todo se funde en 1 solo cluster (`0`), por eso se ajusta `eps` según la escala de `X_red`.
- `pd.DataFrame(resultados)` convierte una lista de diccionarios (donde cada diccionario es una fila) directamente en una tabla.

**✅ Idea clave:** no existe un único algoritmo ganador siempre; se comparan con varias métricas (recordando que en **Davies-Bouldin** gana el **más bajo**).

---

### [2026-12-11] Cómo leer nuestra tabla comparativa de clustering
**❓ Duda:** «No tengo ni idea de qué significa esta tabla» (KMeans, AgglomerativeClustering, GaussianMixture, DBSCAN).

**🌱 Nivel básico (el resumen en 3 puntos):**
1. **Triple empate en cabeza:** **K-Means**, **GMM** y **Aglomerativo** sacan casi exactamente las mismas notas (`silhouette ~0.40`, `calinski ~3200`, `ARI ~0.26–0.27`). **K-Means** gana por los pelos en Silhouette (`0.4045`) y Calinski-Harabasz (`3229.16`), además de ser el más rápido y simple. **Aglomerativo** gana por unas milésimas en ARI (`0.2692`).
2. **DBSCAN queda último** en casi todo (`silhouette 0.1850`, `calinski 1152.66`, `ARI 0.2345`), aunque saca el mejor (más bajo) Davies-Bouldin (`1.0871`). Con `eps=1.0` suele generar clusters desiguales y puntos de ruido (`-1`) que hunden Silhouette y Calinski.
3. **¿Por qué el ARI es ~0.26 si antes vimos 4 clusters casi puros?** Porque estamos comparando **6 clusters** contra solo **2 clases** (`e`/`p`): ARI penaliza que las setas comestibles estén repartidas en varios clusters distintos, aunque cada cluster sea puro.

**🔧 Nivel técnico:**
- Que K-Means, Aglomerativo (Ward por defecto) y GMM converjan casi al mismo resultado confirma que la estructura de 6 grupos en `X_red` es **robusta** y aproximadamente convexa/esférica.
- Davies-Bouldin puede favorecer a DBSCAN si forma clusters pequeños muy compactos o si el cluster de ruido `-1` altera las dispersiones medias, por eso nunca se decide mirando una sola métrica.

**✅ Idea clave:** K-Means, GMM y Aglomerativo empatan arriba (K-Means es la opción más práctica por sencillez y velocidad); DBSCAN necesita ajuste fino de `eps` y aquí no mejora a los otros tres.

---

### [2026-12-11] Qué mide cada una de las 4 métricas de clustering (analogía de los 4 jueces)
**❓ Duda:** «¿Qué son las cosas que hay puestas en las columnas (`silhouette`, `davies_bouldin`, `calinski_harabasz`, `ARI`)?».

**🌱 Nivel básico (analogía de grupos en un patio):** imagina que cada algoritmo reparte puntos en grupos por un patio. Las 4 columnas son **4 jueces** poniendo nota a ese reparto:
1. **`silhouette` (de -1 a +1, ↑ mejor):** pregunta a cada punto «¿estás mucho más cerca de los tuyos que del grupo vecino?». `+1` = muy claro, `0` = en la frontera, negativo = en el grupo equivocado.
2. **`davies_bouldin` (desde 0, ↓ mejor):** mide cuánto se **solapan o estorban** los grupos entre sí. Grupos anchos y pegados = número alto (malo); grupos compactos y separados = número bajo (bueno).
3. **`calinski_harabasz` (desde 0, ↑ mejor):** divide lo **lejos** que están los grupos entre sí entre lo **apretados** que están los puntos dentro de cada grupo. Por eso da números grandes (~3200).
4. **`ARI` (hasta 1, ↑ mejor):** el **único juez que mira las respuestas reales (`y_bin`)**. Comprueba si setas de la misma clase real cayeron juntas, descontando el acierto por pura suerte (`0` = azar, `1` = perfecto).

**🔧 Nivel técnico:**
- **Métricas internas** (`silhouette`, `davies_bouldin`, `calinski_harabasz`): solo usan `X` y `labels`. Son las que se usan en problemas no supervisados reales donde no existe `y`.
  - *Silhouette:* media de $(b_i - a_i)/\max(a_i, b_i)$.
  - *Davies-Bouldin:* media del peor cociente de dispersión interna frente a distancia entre centroides, $(\sigma_i + \sigma_j)/d(c_i, c_j)$.
  - *Calinski-Harabasz:* cociente entre dispersión entre clusters y dispersión intra-cluster (similar al estadístico F de ANOVA).
- **Métrica externa** (`ARI`, *Adjusted Rand Index*): compara `labels` contra `y_bin` corrigiendo el azar; solo es posible cuando dispones de la etiqueta real para validar.

**✅ Idea clave:** las 3 primeras miden la **forma geométrica** de los grupos (sin etiquetas); ARI mide si coinciden con la **realidad** (con etiquetas).

---

### [2026-12-11] Dendrograma (clustering jerárquico) con `scipy`
**❓ Duda (ejercicio):** tomar una muestra de `X_red`, calcular `linkage(..., method='ward')` y dibujar `dendrogram(...)`.

**🌱 Nivel básico:** un **dendrograma** es como un árbol genealógico de tus datos:
- Abajo del todo cada seta empieza sola.
- Poco a poco se van uniendo las más parecidas formando ramas.
- La **altura** a la que se unen dos ramas indica cuánto se diferenciaban: uniones bajas = muy parecidas; uniones muy altas = muy distintas.
- Si trazas una línea horizontal imaginaria por donde los palos verticales son más largos, el número de ramas que cortas te sugiere cuántos clusters naturales hay.

```python
from scipy.cluster.hierarchy import linkage, dendrogram

# 1. Tomar una muestra de X_red
rng = np.random.default_rng(42)
X_muestra = X_red[rng.choice(len(X_red), size=200, replace=False)]

# 2. linkage(..., method='ward')
Z = linkage(X_muestra, method="ward")

# 3. dendrogram(...) para visualizar la jerarquia
plt.figure(figsize=(10, 5))
dendrogram(Z, no_labels=True)
plt.title("Dendrograma (muestra de 200 setas · método Ward)")
plt.xlabel("Muestras")
plt.ylabel("Distancia")
plt.show()
```

**🔧 Nivel técnico:**
- **Por qué no usamos `X_red.sample(...)`:** `X_red` es un array de NumPy (`ndarray`, salido de `PCA.fit_transform`), y `.sample()` solo existe en `DataFrame` de pandas. Por eso elegimos índices aleatorios sin reemplazo con `rng.choice(..., replace=False)`.
- **`method="ward"`:** en cada paso fusiona el par de clusters que produce el **menor incremento de varianza interna** (criterio similar a la inercia de K-Means; produce grupos compactos).
- `Z` es la matriz de enlaces (*linkage matrix*) de forma `(n-1, 4)`: cada fila indica qué dos clusters se unen, a qué distancia y cuántas muestras tiene el grupo resultante.
- `no_labels=True` oculta los 200 índices del eje X para que no se amontonen.
- `scipy` ya viene instalada con `scikit-learn`, pero al importarla directamente conviene añadir `scipy` a `requirements.txt`.

**✅ Idea clave:** en un dendrograma, la altura del puente mide la diferencia entre grupos; cortar por los puentes largos sugiere el número de clusters.

---

### [2026-12-11] Cómo leer nuestro dendrograma (regla del corte horizontal)
**❓ Duda:** «¿Y esto cómo se lee?» (al ver el dendrograma de 200 setas).

**🌱 Nivel básico:** se lee de **abajo hacia arriba** (donde se van juntando las setas) o haciendo un **corte con una línea horizontal** imaginaria: el número de líneas verticales que atravieses es el número de clusters.
- **Si cortas a altura `20`:** atraviesas **2 líneas** → 2 grandes bloques.
- **Si cortas a altura `17`:** atraviesas **3 líneas** → los 3 colores que pinta `scipy` (naranja, verde y rojo).
- **Si cortas a altura `10`** (en mitad de los «palos largos», justo antes de que las ramas se partan en mil trocitos por debajo de 7.5): atraviesas **6 líneas** (4 dentro del bloque naranja + 1 verde + 1 roja) → **¡los mismos 6 clusters que nos dio K-Means!**

**🔧 Nivel técnico:**
- El eje Y (**Distancia**) representa el coste de fusión de Ward (incremento de varianza al unir dos grupos). Los saltos verticales largos indican que fusionar esos grupos obligaría a juntar cosas muy distintas.
- Los colores por defecto de `scipy.cluster.hierarchy.dendrogram` se asignan cortando automáticamente en `color_threshold = 0.7 * max(distancia)` (aquí ~16, por eso salen 3 colores). Si pasas `color_threshold=10` (o añades `plt.axhline(10, color="gray", linestyle="--")`), verás coloreados directamente los **6 clusters**.

**✅ Idea clave:** busca el tramo de palos verticales largos, traza una línea horizontal ahí y cuenta cuántas líneas cortas; aquí sale `6`, confirmando el codo y Silhouette.

---

### [2026-12-11] Dendrograma desde cero: ¿qué es la «distancia»?
**❓ Duda:** «Explícamelo más didáctico y simple que no lo entiendo. ¿La distancia qué es?».

**🌱 Nivel básico:**
**«Distancia» = cuánto se diferencian dos setas (o dos grupos).**
- **Distancia `0`:** son gemelas (mismas características).
- **Distancia baja (`1` o `2`):** se parecen muchísimo, solo cambia un detalle (como una manzana roja y una verde).
- **Distancia alta (`15` o `20`):** no se parecen casi en nada (como una manzana y un plátano).

**Cómo se dibuja el árbol (de abajo hacia arriba):**
1. En el suelo (`0`) están las 200 setas sueltas.
2. El algoritmo junta primero las más parecidas con un **puentecito bajito** (poca diferencia).
3. Luego va juntando grupitos un poco más distintos con puentes más altos.
4. Al llegar a altura ~7 quedan **6 grupos**. Como esos 6 grupos son bastante distintos entre sí, el siguiente puente ya salta hasta altura `12`, luego `14`, `15`, `19` y `23` (arriba del todo, cuando junta todo en un único montón).

Por eso esos **palos largos vacíos** entre `7` y `12` significan: *«aquí hay 6 familias naturales; si sigues subiendo, empiezas a mezclar cosas muy distintas»*.

**🔧 Nivel técnico:** cada seta en `X_red` es un punto con 10 coordenadas numéricas (las 10 componentes de PCA). La distancia entre dos puntos es la distancia euclídea en ese espacio de 10 dimensiones; con `method="ward"`, la altura del puente representa el incremento de suma de distancias al cuadrado (varianza) que provoca fusionar esos dos grupos.

**✅ Idea clave:** distancia = grado de diferencia. Puente bajito = muy parecidos; puente alto = muy distintos.

---

### [2026-12-11] Por qué el dendrograma sigue subiendo y qué es el «salto grande»
**❓ Duda:** «No entiendo por qué cuando ya ha formado 6 grupos (altura 7) da un salto grande a puentes en 12, 14, 15, 19 y 23».

**🌱 Nivel básico:**
1. **El algoritmo no sabe parar:** su única regla es *«mientras quede más de 1 grupo, junta los dos menos distintos»*. Por eso empieza en 200 (abajo) y **siempre** acaba en 1 montón arriba del todo (`23`).
2. **Qué significa el «salto grande» en tu dibujo:**
   - Entre altura **`0` y `7`** hay muchísimos puentes pegaditos (junta setas muy parecidas).
   - Entre altura **`7` y `12`** hay una **franja vacía sin ningún puente**: solo 6 líneas verticales subiendo en paralelo. ¿Por qué? Porque los 6 grupos que quedan ya son muy distintos entre sí (ni los dos más cercanos bajan de distancia `12`).
   - Como el algoritmo está obligado a seguir hasta quedarse con 1, los va juntando a la fuerza de uno en uno: en `12` (quedan 5), en `14` (quedan 4), en `15` (quedan 3), en `19` (quedan 2) y en `23` (queda 1).

**🔧 Nivel técnico:** en clustering jerárquico aglomerativo, el árbol registra toda la secuencia de $n-1$ fusiones. El criterio visual del «mayor salto vertical» (*largest vertical gap*) identifica el corte donde la distancia entre fusiones consecutivas se dispara, indicando que las fusiones posteriores unen clusters heterogéneos.

**✅ Idea clave:** la franja vacía sin puentes (entre 7 y 12) te marca dónde parar: antes junta parecidos, después junta distintos a la fuerza.

---

### [2026-12-11] ¿Elegir `k` en clustering es subjetivo?
**❓ Duda / reflexión:** «Vamos, que en cierta manera es un poco subjetivo».

**🌱 Nivel básico:** **sí, totalmente.** En aprendizaje no supervisado no hay una hoja de respuestas única: elegir 2, 3 o 6 clusters depende de **qué nivel de detalle** necesites para tu problema (igual que puedes clasificar animales en 2 grupos —vertebrados/invertebrados— o en 6 —mamíferos, aves, reptiles…— y ambos son válidos).

**🔧 Nivel técnico:** elegir `k` combina **evidencia cuantitativa** (codo, Silhouette, Davies-Bouldin, saltos del dendrograma) con **criterio del dominio** (interpretabilidad y utilidad de los grupos). Por eso se justifican siempre las decisiones combinando varias métricas y no una sola.

**✅ Idea clave:** en no supervisado no existe un único `k` «verdadero»; se elige el que mejor combina las métricas con la utilidad para el problema.

---

### [2026-12-11] DBSCAN: distancia euclídea vs. distancia de Jaccard
**❓ Duda (ejercicio):** comparar `DBSCAN` con `metric='euclidean'` sobre `X_red` y `metric='jaccard'` sobre el one-hot binario `X`, y ver cuál logra mejor ARI.

**🌱 Nivel básico:** cuando los datos son listas de «sí / no» (unos y ceros del *one-hot*), la distancia normal (euclídea) cuenta como «parecido» que dos setas tengan un `0` en los mismos 90 rasgos que **ninguna** tiene. La **distancia de Jaccard** ignora esos `0–0` y solo mira los rasgos que sí tienen (`1`): `0` = comparten todos sus rasgos, `1` = no comparten ninguno.

```python
# Comparar DBSCAN con metric='euclidean' (sobre X_red) y metric='jaccard'
# (sobre el one-hot binario). Observar cual recupera mejor la estructura (ARI).

db_euc = DBSCAN(eps=1.0, min_samples=10, metric="euclidean").fit_predict(X_red)
db_jac = DBSCAN(eps=0.5, min_samples=10, metric="jaccard").fit_predict(X.astype(bool))

print(f"Euclídea -> clusters: {len(set(db_euc) - {-1})}, ARI: {adjusted_rand_score(y_bin, db_euc):.4f}")
print(f"Jaccard  -> clusters: {len(set(db_jac) - {-1})}, ARI: {adjusted_rand_score(y_bin, db_jac):.4f}")
```

**🔧 Nivel técnico:**
- $d_{\text{Jaccard}}(A, B) = 1 - \frac{|A \cap B|}{|A \cup B|} \in [0, 1]$. Al estar acotada entre `0` y `1`, `eps` debe estar en `(0, 1)` (p. ej. `0.5`; con `eps=1.0` todo quedaría en 1 solo cluster).
- `X.astype(bool)` evita el `DataConversionWarning` de scikit-learn al usar `metric="jaccard"`.
- Con 8124 filas, `metric="jaccard"` usa búsqueda por fuerza bruta y tarda unos segundos más que euclídea sobre `X_red`.

**✅ Idea clave:** para datos binarios / *one-hot*, Jaccard mide similitud solo por los rasgos presentes (`1`), ignorando los ceros compartidos.

---

### [2026-12-11] Isolation Forest (detección de anomalías) y visualización final
**❓ Duda (últimas celdas de Mushrooms):** comparar visualmente los clusters de K-Means frente a la etiqueta real en PCA(2), y detectar setas atípicas con `IsolationForest`.

**🌱 Nivel básico:**
- **Isolation Forest** sirve para encontrar los casos **raros o atípicos** (anomalías) sin usar etiquetas. Funciona haciendo cortes aleatorios en los datos: un punto raro en una esquina queda aislado en muy pocos cortes; un punto normal en medio de la multitud necesita muchos cortes.
- **`contamination=0.05`** le indica qué porcentaje aproximado de anomalías esperamos (aquí un 5 %).
- **`predict`** devuelve **`1`** para normal y **`-1`** para anomalía.

```python
from sklearn.ensemble import IsolationForest

iso = IsolationForest(contamination=0.05, random_state=42)
iso.fit(X_red)
anomalias = iso.predict(X_red)   # 1 = normal, -1 = anomalía
print("Anomalías detectadas:", (anomalias == -1).sum())
```

**🔧 Nivel técnico:** `IsolationForest` construye un bosque de árboles de decisión aleatorios (*iTrees*) y calcula la longitud media del camino hasta aislar cada muestra; caminos cortos = mayor puntuación de anomalía (`decision_function` / `score_samples`). Es rápido ($O(n \log n)$) y no asume distribución gaussiana. En DBSCAN con Jaccard, si `eps=0.5` junta casi todo en 1 bloque (`ARI ~0`), bajar `eps` a `0.30`–`0.35` permite que aparezcan los clusters reales porque la distancia Jaccard entre setas de distinta familia suele rondar `0.3–0.5`.

**✅ Idea clave:** Isolation Forest aísla lo raro en pocos cortes (`-1` = anomalía, `1` = normal).

---

## ⭐ DESTACADO · Supervisado (predecir) vs. No supervisado (descubrir grupos)

**❓ Duda:** «Entonces, el modelo que vamos a usar para predicción es K-Means? ¿Hasta ahora hemos estado probando qué algoritmo funciona mejor para predecir?».

**🌱 Nivel básico:** **no exactamente**, hay dos mundos distintos:
- **Para PREDECIR si una seta es comestible o venenosa (cuando TIENES etiquetas):** usarías **Random Forest** (aprendizaje **supervisado**), que roza el 100 % de acierto. En tu gráfico ves que abajo a la izquierda las azules (`e`) y naranjas (`p`) se mezclan: ahí K-Means se equivocaría (nadie se jugaría la vida comiéndose una seta con K-Means).
- **Para DESCUBRIR GRUPOS cuando NO tienes etiquetas (aprendizaje no supervisado):** ahí no puedes usar Random Forest. Entre los 4 algoritmos de clustering que hemos puesto a competir, **K-Means** (empatado con GMM y Aglomerativo) es el que mejor ha descubierto la estructura natural: **sin haber visto nunca `class`**, clavó por sí solo la isla de abajo a la derecha (100 % venenosas) y la nube de arriba (casi 100 % venenosas).

**🔧 Nivel técnico:** el clustering no es un clasificador predictivo; su objetivo es segmentar/descubrir estructura latente (p. ej. segmentación de clientes, taxonomía, reducción de ruido). En este ejercicio usamos un dataset que *sí* tiene etiqueta solo como «laboratorio» para poder validar externamente (con ARI, NMI y este gráfico lado a lado) cuánto es capaz de recuperar un algoritmo no supervisado a ciegas.

**✅ Idea clave:** si tienes etiquetas y quieres **predecir** → supervisado (Random Forest). Si no tienes etiquetas y quieres **descubrir grupos** → no supervisado (K-Means / GMM / Aglomerativo).
