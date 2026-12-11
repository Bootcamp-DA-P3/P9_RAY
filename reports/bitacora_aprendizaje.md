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
