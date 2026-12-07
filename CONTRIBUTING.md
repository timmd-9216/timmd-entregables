# Cómo entregar tu proyecto de TIMMD

Este repositorio reúne los proyectos de **TIMMD** y es el punto de entrega desde la **preentrega hasta la entrega formal**. Cada grupo abre **un solo pull request (PR) por proyecto** en la primera etapa que presenta y usa ese mismo PR para todas las etapas siguientes.

El PR propone incorporar el proyecto al listado de entregables del cuatrimestre: se agrega un registro en [`data/entregables.yaml`](data/entregables.yaml) y se regenera el README. El código y los avances del proyecto se suben al **repo del grupo**.

> 💡 Este documento está pensado para hacer el proceso **con un agente de código** (Claude Code, OpenCode, Cursor, etc.). Los pasos son los mismos a mano o con agente; al final hay un **prompt listo para copiar y pegar**.

## Antes de empezar

Necesitás:

- ✅ Un repositorio **público** en GitHub con el código y la documentación del proyecto.
- ✅ Los datos de todos los integrantes del grupo: nombre completo, mail FIUBA, padrón y usuario de GitHub.
- ✅ [uv](https://docs.astral.sh/uv/) instalado para regenerar el README:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```

**Datos del proyecto:** no hace falta subir el dataset completo al repo público.
Pueden incluir un dataset demo o simulado que permita mostrar el funcionamiento del proyecto
e indicar en el README cómo usarlo. Si el dataset original es necesario para la corrección,
pueden compartirlo por privado con el equipo docente.

## El flujo, paso a paso

### 1 · Forkeá y cloná el repo

Como alumno no tenés permisos de push en `timmd-9216/timmd-entregables`, así que la forma de trabajar es **fork + branch + PR**:

```bash
# con GitHub CLI (crea el fork y lo clona en un paso)
gh repo fork timmd-9216/timmd-entregables --clone
cd timmd-entregables

# o manualmente: botón "Fork" en github.com/timmd-9216/timmd-entregables y luego
git clone https://github.com/<tu-usuario>/timmd-entregables.git
cd timmd-entregables
git remote add upstream https://github.com/timmd-9216/timmd-entregables.git
```

Si sos miembro de la org y tenés permisos de push, podés clonar directo y saltear el fork.

### 2 · Creá una branch para tu entrega

```bash
git switch -c nuevo-entregable-<titulo-corto>
```

Ejemplo: `git switch -c nuevo-entregable-streamai`.

> ⚠️ No trabajes sobre `main`: usá la misma branch para actualizar el PR del proyecto.

### 3 · Agregá tu registro en `data/entregables.yaml`

Abrí [`data/entregables.yaml`](data/entregables.yaml) y agregá tu proyecto **al final de la lista `proyectos:`**, copiando el formato de los registros existentes:

```yaml
- repo: https://github.com/<usuario>/<repo>
  titulo: Nombre claro y descriptivo del proyecto
  cuatrimestre: 2026 2C
  descripcion: Qué hace el proyecto, con qué datos o herramientas y qué problema resuelve. 2 o 3 líneas.
  tags:
  - tag-tematico
  - otro-tag
  alumnos:
  - nombre: Nombre Apellido
    mail: nombre@fi.uba.ar
    padron: 100000
```

Convenciones del registro:

| Campo | Regla |
|:------|:------|
| `repo` | URL de GitHub del proyecto, sin `/tree/...` ni rama al final |
| `titulo` | Nombre del proyecto como quieran que aparezca en la tabla |
| `cuatrimestre` | Formato `AAAA S`: `2026 1C`, `2026 2C`, ... |
| `descripcion` | 2-3 líneas: qué hace, con qué datos/herramientas |
| `tags` | Minúsculas y temáticos (`visualizations`, `machine-learning`, `n8n`, `fiuba`, ...). Evitar tecnologías genéricas (`python`, `jupyter notebook`) |
| `alumnos` | **Un solo registro por grupo**: todos los integrantes van en la lista `alumnos` |
| `mail` | Mail FIUBA (`@fi.uba.ar`). Si alguien no completó el formulario: `mail: null` |
| `padron` | Número, sin puntos |

**Importante:** no edites `README.md` a mano — se genera desde el YAML y se pisa en cada regeneración.

### 4 · Regenerá el README

```bash
uv sync                         # instala las dependencias (solo la primera vez)
uv run scripts/build.py readme
```

El script lee el YAML y re-renderiza `README.md`. Si el YAML tiene un error de sintaxis, el script lo marca: corregilo y volvé a correr.

### 5 · Revisá el diff, commiteá y push

```bash
git diff        # debe verse: tu registro en el YAML + tu fila nueva en README.md, nada más
git add data/entregables.yaml README.md
git commit -m "Nuevo entregable: <Título> (<cuatrimestre>)"
git push -u origin nuevo-entregable-<titulo-corto>
```

### 6 · Abrí el único PR del grupo

Un integrante abre el PR hacia `main` en `timmd-9216/timmd-entregables`. Completá la [plantilla](.github/pull_request_template.md) con la etapa, los enlaces al proyecto y a la versión que presentás, y la lista completa del grupo. **En la descripción, escribí el nombre y padrón de cada integrante y mencioná a cada compañero con su `@usuario` de GitHub**, como texto normal para que la mención funcione.

También compartí el enlace con el grupo: [GitHub limita las notificaciones por mención](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#mentioning-people-and-teams) si tus compañeros no pertenecen a la organización. Cada integrante puede usar **Subscribe** en el PR para seguir la conversación.

Desde GitHub, elegí **Compare & pull request** después del push. Si usás GitHub CLI:

```bash
gh pr create --repo timmd-9216/timmd-entregables \
  --base main \
  --title "Nuevo entregable: <Título> (<cuatrimestre>)" \
  --template .github/pull_request_template.md
```

### 7 · Seguí la revisión y presentá las próximas etapas en el mismo PR

- **Cada etapa siguiente:** dejá un comentario en el mismo PR indicando la etapa y enlazando la versión que presentás en el repo del proyecto. Si hay ajustes al registro, hacelos en la misma branch y regenerá el README.
- **Entrega formal:** usá la línea `Entrega formal — <enlace al commit del proyecto>`.
  Ponela en la descripción al abrir el PR si es la primera presentación, o en un comentario nuevo
  del mismo PR si ya hiciste una preentrega. Enlazá el commit del repo de tu proyecto, no una rama
  ni un commit del catálogo. La fecha de presentación es la de apertura del PR o la del comentario,
  según corresponda, aunque el merge se haga después.
- **Intercambio:** usá el PR para las consultas y devoluciones de la entrega. Para temas específicos del proyecto también podés abrir issues en su repo original y enlazarlos desde el PR para que el grupo y los docentes puedan seguirlos.
- **Cierre:** mantené abierto el PR hasta la entrega formal. El equipo docente hace el merge después de revisar y aprobar el PR; ahí queda publicada la entrada en la tabla de `main`.
- Si tu fork quedó desactualizado para una futura edición, sincronizalo antes: botón **Sync fork** en GitHub, o `git fetch upstream && git rebase upstream/main`.

## Sumarte a un proyecto que ya existe

Otra forma de aportar es **continuar un trabajo anterior** en vez de registrar uno nuevo. Hay dos casos, y se modelan distinto:

### Caso A · Trabajás sobre el repo original del proyecto

El proyecto sigue siendo el mismo: lo que cambia es el equipo. **No** se crea una fila nueva: agregá a los nuevos integrantes a la lista `alumnos` de esa fila y conservá los integrantes originales. Si la continuación es la entrega de tu grupo, abrí el PR en la primera etapa y reutilizalo hasta la entrega formal.

El aporte en sí se hace en el **repo del proyecto** (forkeándolo si hace falta, con tus propios PRs hacia él); la edición acá es solo el alta en la fila:

```yaml
- repo: https://github.com/<usuario>/<repo-del-proyecto>
  titulo: ...
  alumnos:
  - nombre: Integrante original
    mail: original@fi.uba.ar
    padron: 100000
  - nombre: Vos            # ← agregás tu entrada acá, sin tocar el resto
    mail: vos@fi.uba.ar
    padron: 200000
```

En la descripción del PR explicá qué aporta tu grupo (continuación, fix, nueva feature) y mencioná con `@usuario` a todos los compañeros que presentan esta entrega.

### Caso B · Arrancás un fork o repo nuevo con dirección propia

Si el trabajo diverge (nueva versión, otro enfoque, unificación de varios trabajos), es **otro entregable: fila nueva**. Para que la genealogía no se pierda, el registro lleva un campo `origen` con la URL del repo del que deriva:

```yaml
- repo: https://github.com/<tu-usuario>/<repo-nuevo>
  titulo: Mi Proyecto — continuación de X
  cuatrimestre: 2026 2C
  descripcion: ...
  origen: https://github.com/<usuario>/<repo-original>
  tags:
  - tag-tematico
  alumnos:
  - nombre: Vos
    mail: vos@fi.uba.ar
    padron: 200000
```

En la tabla, la fila nueva se muestra con un `↳ continúa de <repo-original>` debajo del link al repositorio.

### Regla rápida

- **Mismo repo** → misma fila: sumás tu entrada en `alumnos`.
- **Repo nuevo / fork** → fila nueva, con `origen` apuntando al repo del que nace.

### Prompt para tu agente (caso A)

```text
Quiero sumarme como contributor a un proyecto ya listado en timmd-9216/timmd-entregables.

- Proyecto (título o repo, según aparece en la tabla): ...
- Nuevos integrantes: Nombre Apellido — mail@fi.uba.ar — padrón — @usuario
- Qué aportamos (1 línea): ...

Si ya tenemos un PR para esta entrega, actualizá ese PR y su branch. Si es
la primera etapa, forkeá y cloná timmd-9216/timmd-entregables a mi cuenta
si no lo tengo y creá una branch nueva: sumo-contributor-<titulo-corto>.

1. En data/entregables.yaml, buscá la fila de ese proyecto y agregá las entradas
   de los nuevos integrantes a `alumnos`, respetando el formato (nombre, mail,
   padron). No toques ningún otro registro ni campo.
2. Corré `uv run scripts/build.py readme` para regenerar el README.
3. Mostrame el diff: solo deben verse las altas en esa fila del YAML y la
   misma fila actualizada en el README.
4. Commiteá con "Sumo integrantes a <proyecto>" y hacé push.
5. Si es la primera etapa, abrí el PR hacia timmd-9216/timmd-entregables
   (base main). Usá la plantilla, explicá el aporte y listá a quienes
   presentan esta entrega con su nombre, padrón y mención de GitHub.
   Si ya existía el PR, avisá ahí de la actualización. Para la entrega
   formal, usá "Entrega formal — <enlace al commit del proyecto>" en la
   descripción del PR nuevo o en un comentario si ya estaba abierto.
```

## Atajo: prompt para tu agente de código

Copiá esto en tu agente (completá los `...`):

```text
Quiero abrir el PR de mi grupo para presentar nuestro proyecto de TIMMD en timmd-9216/timmd-entregables.

Datos del proyecto:
- Título: ...
- Cuatrimestre: ...
- Etapa que presentamos ahora (por ejemplo, preentrega): ...
- Repositorio del proyecto: https://github.com/...
- Enlace a la versión presentada: ...
- Descripción (2-3 líneas): ...
- Tags temáticos (minúsculas): ...
- Integrantes (todos): Nombre Apellido — mail@fi.uba.ar — padrón — @usuario

Si el grupo ya tiene un PR de este proyecto para la cursada, dejá ahí un
comentario con la etapa y el enlace a la versión presentada. Si es la
entrega formal, usá "Entrega formal — <enlace al commit del proyecto>".
Si hay cambios en la entrada, actualizá la misma branch y regenerá el README.
No abras otro PR.

Si es la primera etapa:
1. Si no tengo permisos de push en el repo, forkealo a mi cuenta y cloná mi
   fork (usando gh si está disponible); si no, clonalo directo.
2. Creá una branch nueva: nuevo-entregable-<titulo-corto>.
3. Agregá mi proyecto como nuevo registro al final de la lista `proyectos:` de
   data/entregables.yaml, copiando exactamente el formato de los registros
   existentes. Un solo registro por grupo, con todos los integrantes en `alumnos`.
4. Corré `uv sync` y después `uv run scripts/build.py readme` para regenerar el
   README. No edites README.md a mano: se genera desde el YAML.
5. Mostrame el diff para revisar: solo deben cambiar data/entregables.yaml y README.md.
6. Commiteá con el mensaje "Nuevo entregable: <Título> (<cuatrimestre>)" y hacé push.
7. Abrí el PR hacia timmd-9216/timmd-entregables (base main) con el mismo
   título. Completá .github/pull_request_template.md con los datos del proyecto
   y la etapa. Si ya es la entrega formal, incluí en la descripción
   "Entrega formal — <enlace al commit del proyecto>". Listá a todos los
   integrantes con nombre y padrón y escribí cada @usuario como mención
   en la descripción, fuera de los bloques de código.

Antes de cada paso irreversible (push, PR) confirmame qué vas a hacer.
```

## Preguntas frecuentes

**¿Puedo editar `README.md` directamente?**
No. Se genera desde el YAML con `uv run scripts/build.py readme`; una edición a mano se pisa en la próxima regeneración y el PR no pasa revisión.

**Somos 3 integrantes, ¿hacemos 3 PRs?**
No: un PR y un registro por proyecto, con los 3 integrantes en la lista `alumnos` y mencionados en la descripción del PR.

**Ya abrimos el PR de la preentrega; ¿abrimos otro para la entrega formal?**
No. En el mismo PR, dejá un comentario con `Entrega formal — <enlace al commit del proyecto>`.

**Mi repo del proyecto es privado.**
Hacelo público o consultá con los docentes cómo proceder antes de abrir el PR.

**¿Puedo sumar un proyecto de un cuatrimestre anterior que no está en la lista?**
¡Sí! Es exactamente el caso pensado para el PR: usá el `cuatrimestre` correspondiente en tu registro.
