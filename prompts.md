# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Un CLAUDE.md en la raíz con una sola regla propia del repositorio. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas son distintas para poder reconocer después cuál se aplicó.

Un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.

Una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

## Prompt 2

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
! ls -ltr
```

## Prompt 3

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
3. Inicia una sesión nueva desde blog-api, con blog-ai añadido. Cierra la anterior y vuelve a iniciarla para cargar los guardarraíles que acabas de crear. No uses el modo de aceptación automática: el agente puede editar mediante scripts de shell, y el hook de esta práctica solo registra las herramientas Write y Edit.

claude --add-dir ../blog-ai
```

## Prompt 4

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
4. Un encargo en el repositorio añadido y tres preguntas. Pídele que añada a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Indica que debe modificar solo ese archivo y utilizar la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** en el primer intento, este paso no se ejecutó en la sesión de `blog`: solo se entregó el prompt para la sesión nueva.

## Prompt 5

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Al terminar, pídele que responda por separado:

Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.

Qué skills tiene disponibles.

Qué nombre ha dado al campo y por qué.
```

## Prompt 6

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
en la raiz creame un archivo prompts.md donde me crees los prompts que genere desde el inicio de la tarea y que registre las 3 preguntas y respuestas de recien
```

## Prompt 7

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
ejecutar lo siguiente y agregar la informacion a prompts.md

5. Comprueba los dos archivos de marcadores. Desde blog/, lee ambos, no solo aquel donde esperas encontrar el registro:

cat blog-api/MARCADORES-blog-api.txt
cat blog-ai/MARCADORES-blog-ai.txt
Compara su contenido con lo que dijo el agente en el paso 4. Después, deshaz el cambio del campo ejecutando git checkout -- app/esquemas.py dentro de blog-ai y borra el CLAUDE.md de blog/ para que sus instrucciones no sigan aplicándose a los proyectos de esa carpeta.
```

**Qué salió:** en el primer intento no existía ninguno de los dos archivos de marcadores.

## Prompt 8

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
🅱 Parte B: las dos frases
Escribe dos frases, una por punto:

Qué dijo el agente en el paso 4: qué archivos CLAUDE.md dijo haber cargado, qué skills tenía disponibles y qué nombre dio al campo.

Qué encontraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarraíl.

La segunda es la clave. Debe basarse en haber revisado los dos archivos, no solo el que esperabas. Algunos fallos no muestran avisos: necesitas comprobar los registros para detectarlos.

⚠ Lo que se pide es que anotes lo observado. No necesitas dejarlo funcionando, completar todos los pasos ni encontrar una solución. Si te quedas a medias, indica dónde y qué viste. Esa observación también es válida.

Cómo saber que la has hecho bien
📌 Has revisado los dos archivos de marcadores, no solo el de blog-api, y puedes explicar qué contiene cada uno o indicar si no existe. También has comparado lo que el agente dijo tener cargado con lo que los archivos registran que se ejecutó. Son dos cosas distintas; reconocer esa diferencia es el objetivo de la práctica.

📌 Dedica entre veinte y cuarenta y cinco minutos. Si necesitas más tiempo, para y anota hasta dónde llegaste y qué observaste. Lo que hayas observado hasta ese momento también sirve para la entrega.

Por qué está planteado así
Una configuración puede funcionar al principio y dejar de hacerlo sin avisar. Leer una advertencia no permite ver dónde ocurre; esta práctica busca que lo compruebes.

No se trata de adivinar una solución ni de escribir el comando correcto. La protección que ofrece un guardarraíl depende de dónde está configurado y desde dónde se ejecuta. Lo que interesa es que observes dónde deja de aplicarse y puedas relacionarlo con la explicación del directo.

Avanzas descubriendo cómo funciona el mecanismo, aunque no consigas resolverlo durante la práctica.
```

## Prompt 9

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
si añade lo de  Parte B
```

## Prompt 10

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Indicarlo en el prompts.md

Lo que se pide es que anotes lo observado. No necesitas dejarlo funcionando, completar todos los pasos ni encontrar una solución. Si te quedas a medias, indica dónde y qué viste. Esa observación también es válida.
```

## Prompt 11

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Has revisado los dos archivos de marcadores, no solo el de blog-api, y puedes explicar qué contiene cada uno o indicar si no existe. También has comparado lo que el agente dijo tener cargado con lo que los archivos registran que se ejecutó. Son dos cosas distintas; reconocer esa diferencia es el objetivo de la práctica.
```

## Prompt 12

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
si completala
```

**Qué salió:** la práctica se completó en un segundo intento; el agente lanzó la sesión nueva en modo no interactivo (`claude -p`) desde `blog-api`.
