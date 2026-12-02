# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **catalogo**: agregar catálogos de satélites para Python y Java (`b5fdddb`)
- **check**: --sarif en la misma corrida, --md con el veredicto del perfil y devolución colapsable (N-RIPLEY-16) (`e61f93e`)
- **catalog**: sincronizar las 176 reglas canónicas v2.0 de gaff en P1_RULES_CATALOG (`c43106a`)
- **json**: el archivo de cada hallazgo, relativo al directorio de trabajo (`cbcfa27`)
- **incremental**: ripley-check diff-check informa solo lo que cambió desde una referencia de git (QoL #818) (`97c8820`)
- **orquestacion**: perfil de satélites por tema de la actividad y hallazgos comunes en el JSON (`ed186de`)
- **reglas**: ignorar reglas por actividad con [reglas] ignorar o .ripleyignore (QoL #808) (`73426bf`)
- **pista**: activar el modo pista de los satélites desde ripley.toml (revisión 05 §3) (`f43d094`)

### Cambiado

- **catalog**: migra códigos V1 a V2 en P1_RULES_CATALOG (RIPLEY-D0302) (`aaee226`)
- **evaluate**: la evaluación docente compila con daedalus, aislada en nostromo (N-RIPLEY-03) (`9ca4821`)
- **evaluacion**: partir evaluate_student en revisión y archivos (288 → 89 líneas) (`ede4ced`)
- **sanitizers**: ub_sentinel delega la traducción de ASan en tetsuo (N-ECO-12) (`e197754`)
- **p1**: una función por regla en P1RuleChecker, con caracterización previa (N-ECO-16) (`6f29c5e`)

### Corregido

- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`78c53e9`)
- **sarif**: rutas relativas a la raíz, enlace al apunte y errores de compilación (N-RIPLEY-15) (`f4f92e9`)
- **analisis**: rutas relativas en cada hallazgo y 0x0002h sin falsos positivos en llamadas (`160e718`)
- **diff-check**: escapar el mensaje de git en el aviso de que no hay repositorio (N-RIPLEY-13) (`c1d9ed9`)
- **watch**: los casos del paquete se escriben como bytes; mypy en el CI (`f822a7a`)
- **windows**: evaluación con .exe, rutas con / en el informe y hooks ajenos en cp1252 (N-ECO-10) (`f305923`)
- **make**: en Windows el objetivo sin .exe no es un rebuild innecesario (N-ECO-10) (`0ab5d5f`)
- **zipapp**: leer la salida del zipapp en UTF-8 también en Windows (N-ECO-10) (`5d6ef9b`)
- **compiler**: compilar con el toolchain de Windows (MinGW) (N-ECO-10) (`7a00740`)
- **diagnosticos**: reconocer las rutas de Windows en la salida de gcc (N-ECO-22) (`5d01346`)

### Documentación

- **readme**: actualizar información de contacto (`879f2ee`)
- SARIF para Code Scanning, --sarif y devolución colapsable (Ola 25) (`873099f`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`c413787`)

### Mantenimiento

- **deps**: actualizar pines de dependencias y workflow CI (`5fa0484`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`343cad1`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`7dcf42f`)
- **deps**: actualizar URL de yutani a INGCOM-UNRN (`e74d5bd`)
- **windows**: tope de 20 minutos para el job de Windows (`9a9c19d`)
- **workflows**: actualizar setup-uv a v7 para soporte nativo de Node 24 (`c56935b`)
- fijar commits de satelites en ci.yml para evitar conflicto de version de yutani (`79c8f04`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`c2999f8`)
- **evaluacion**: la caracterización no falla en Windows al borrar el directorio temporal (`d513d8f`)
- **evaluacion**: el informe completo se compara solo en el entorno donde se generó el golden (`933daeb`)
- **evaluacion**: caracterización de evaluate_student antes de partirla (`9c3db9b`)
- **imports**: quitar los imports sin usar y exigirlo en el CI (ruff F401, N-ECO-08) (`fda13c6`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`e879a12`)
- **deps**: subir yutani a 31f79c9 y las herramientas de las que depende (`67027b1`)
- **windows**: el job de Windows pasa a ser bloqueante (N-ECO-10) (`8a17fc5`)
- instalar los satélites en el job de Windows (N-ECO-10) (`353e7af`)
- **deps**: subir nostromo a 6469841 (N-NOSTROMO-01, N-ECO-10) (`466f6bd`)

## [Sin publicar]

### Agregado

- **check**: `--sarif ARCHIVO` escribe el SARIF en la misma corrida que `--md` (sulaco, Ola 25).
- **check**: la devolución Markdown resume arriba y deja el detalle en secciones colapsables (compilación, observaciones, pruebas y «Para estudiar» con enlaces al apunte).

### Corregido

- **sarif**: la ruta de cada resultado es relativa a la raíz del repositorio (`%SRCROOT%`), no sólo el nombre del archivo, para que GitHub Code Scanning la ubique; enlace al apunte, nivel por severidad y errores de compilación como resultados (N-RIPLEY-15).
- **check**: con `--md` el código de salida sigue el veredicto del perfil; antes sólo fallaba si no compilaba (N-RIPLEY-16).

## [1.2.2] - 2026-09-30

### Corregido

- **entrypoints**: sugerir instalar los satélites desde git y no por nombre (N-RIPLEY-10) (`6688d20`)
- **contrato**: sebastian no genera una advertencia vacía por cada función (N-RIPLEY-09) (`728c20d`)

### Mantenimiento

- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`3690837`)

## [1.2.1] - 2026-09-30

### Corregido

- **compiler**: funcionar en Windows sin el módulo resource (N-ECO-10) (`c669a8a`)

### Mantenimiento

- probar en Windows con MSYS2 UCRT64, por ahora como informativo (N-ECO-10) (`67938b3`)

## [1.2.0] - 2026-09-30

### Agregado

- **checks**: `checks list` muestra el catálogo unificado, con los satélites y su disponibilidad (N-RIPLEY-04) (`ae3878d`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`dd301d1`)
- **satelites**: retirar gcc_explainer (esper) del catálogo (N-ESPER-01) (`5a30806`)

### Corregido

- **zipapp**: incluir config_modelos y dejar afuera los CLIs docentes (N-RIPLEY-08) (`4b4ad2b`)
- **cli**: una ruta que no existe es un error de uso (N-ECO-18) (`0816413`)

### Documentación

- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`e513a8c`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`41d46f8`)

### Mantenimiento

- **deps**: declarar nostromo como extras en lugar de importarlos de carpetas hermanas (N-ECO-01) (`917f1ca`)

## [1.1.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`1257dc7`)

### Corregido

- **zipapp**: incluir las dependencias de ejecución en ripley.pyz (N-RIPLEY-07, N-RIPLEY-02) (`f6aa898`)
- **tipos**: importar los nombres de typing usados en anotaciones (N-ECO-08) (`2a5a4a5`)
- **doctor**: tomar las descripciones de los satélites del catálogo único (N-RIPLEY-01) (`8125faa`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`3752620`)
- **referencia**: corregir los enlaces a módulos movidos o extraídos a satélites (N-ECO-17) (`4f95dee`)
- **paquete**: describir ripley en español según su rol actual (N-RIPLEY-06) (`dd79642`)
- **instalacion**: instalar ripley desde el repositorio y no con pipx por nombre (N-ECO-02) (`18a40c8`)
- incorporar manual de uso integral y referencia tecnica (ripley) (`f4cb73d`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`f4a773a`)
- **deps**: mover las dependencias de desarrollo a dependency-groups (N-ECO-07) (`87cc5b0`)
- **release**: apuntar el comentario del workflow al repositorio real (N-RIPLEY-02) (`c437521`)
