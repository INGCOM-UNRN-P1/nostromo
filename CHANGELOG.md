# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **sandbox**: perfil --aislamiento examen sin red, con /proc propio y procesos limitados (`87bd623`)
- **sandbox**: ejecutar_comando_aislado para compilar dentro de bwrap (N-RIPLEY-03) (`4db7196`)
- **test**: diferencia pedagógica, --float-epsilon y filtro por caso o etiqueta (QoL #739, #740, #751) (`c4c3bfc`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`103a351`)

### Corregido

- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`129379b`)
- **windows**: aceptar el binario sin .exe y encontrarlo en el plugin (N-ECO-10) (`72a9356`)
- **windows**: correr en Windows sin resource, os.wait4 ni bwrap (N-ECO-10) (`e77f19d`)
- **sandbox**: escanear binario completo en bloques para detectar ASan/UBSan (`82a8797`)
- **sandbox**: no usar un bwrap que no arranca (N-NOSTROMO-01) (`4acc4e5`)

### Documentación

- **readme**: actualizar información de contacto (`a1926e9`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`272a750`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`30e2743`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`7c805ca`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`033edd1`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`d9f2a75`)
- **deps**: apuntar yutani a INGCOM-UNRN (`f956630`)
- **windows**: tope de 20 minutos para el job de Windows (`584cd2d`)
- **deps**: subir yutani a 6f95ad9 (yutani.ia) (`29589a0`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`e879acc`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`6a4f740`)
- **imports**: quitar los imports sin usar y exigirlo en el CI (ruff F401, N-ECO-08) (`68e1d08`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`cc3f792`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`ec62a77`)
- **windows**: el job de Windows pasa a ser bloqueante (N-ECO-10) (`55e03be`)
- **windows**: saltear en Windows lo que prueba límites y mediciones POSIX (N-ECO-10) (`fa1362f`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`6469841`)
- probar en Windows con MSYS2 UCRT64, por ahora como informativo (N-ECO-10) (`02c586f`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`446f5be`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`f02478a`)
- incorporar manual de uso integral y referencia tecnica (nostromo) (`8037260`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`dea12df`)
