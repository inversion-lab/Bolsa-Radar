# Estado: Bolsa-Radar (actualizado 2026-12-02)

## En qué vamos
- 2026-11-19 · Nuevo `local/subir_trading.bat`: al final de cava_diario, lectura_ia_pc, rolo_vivos y publicar_desde_pc sube a GitHub lo que estos scripts generan dentro del repo Trading (cerebro/4_bitacora_viva y fuentes/). Antes quedaba sin commit y la Agenda avisaba «Trading: cambios sin commit».
- La página (https://inversion-lab.github.io/Bolsa-Radar/) se actualiza **solo a las 7, 8 y 9 a. m. de Colombia, de
  lunes a viernes**. A otras horas no se actualiza, salvo que Eduardo lo pida explícitamente.
- **En la nube (GitHub Actions):**
  - noticias a las :04;
  - mercado y calendario a las :11;
  - cierre diario y verificación de tesis a las 7:11.
- **En el PC de Eduardo:**
  - videos de Cava y Pablo Gil con extracción de tesis a las :20;
  - publicar tesis, radar y cerebro a las :35;
  - lectura del día con IA a las 8:10.
- **Nuevo (2026-11-02): sección "Operativa del profesor en vivo"** (caja 1). Lee los directos de El Trader Rolo y
  muestra lo que dice el profesor: operaciones con entrada, stop y TP, niveles, oportunidades y hora de Bogotá
  (`local/rolo_vivos.py` → `datos/web/rolo.json`). Ya están el del 30-oct y el del 2-nov por la mañana.
- El portafolio que muestra la página tiene 3 cajas. Desde el 2026-10-28 no hay bots.
- El repositorio es de la organización de Javier (`inversion-lab`) desde el 2026-10-29.

## Lo último que se hizo
- 2026-12-03 · **PAUSADO lo que gasta tokens de Claude (orden de Eduardo).** Desactivadas en el servidor las 3 tareas que llaman a `claude -p` (y lo hacían con Opus por defecto, sin `--model`): «Bolsa-Radar en vivos del profesor», «Bolsa-Radar lectura IA» y «Bolsa-Radar videos de Cava». «publicar desde PC» y los horarios de GitHub (noticias, mercado) NO usan Claude, pero también quedaron apagados en la pausa general; volver a encenderlos solo con el sí de Eduardo (`Enable-ScheduledTask -TaskName "Bolsa-Radar publicar desde PC"` y quitar los # del `schedule` de los dos workflows). Para reactivar, solo con su orden y con `--model sonnet` en los tres scripts: `Enable-ScheduledTask -TaskName "Bolsa-Radar lectura IA"` (y las otras dos).
- 2026-12-03 · **PAUSADO por orden de Eduardo (que no consuma más).** Desactivadas en el servidor las 4 tareas de Windows («Bolsa-Radar en vivos del profesor», «lectura IA», «publicar desde PC», «videos de Cava») y comentados los horarios de `mercado.yml` y `noticias.yml` (`resumen.yml` ya estaba sin horario). Para reactivar: `Get-ScheduledTask -TaskName "Bolsa-Radar*" | Enable-ScheduledTask` y quitar los # del `schedule` de los dos workflows. Solo con su orden.
- 2026-12-02 · noticias 2026-12-02T10:41Z (según los commits; lo anotó la Agenda)
- 2026-12-01 · noticias 2026-12-01T01:47Z (según los commits; lo anotó la Agenda)
- 2026-11-27 · noticias 2026-11-27T21:02Z (según los commits; lo anotó la Agenda)
- 2026-11-26 · noticias 2026-11-26T21:23Z (según los commits; lo anotó la Agenda)
- 2026-11-13 · **La página pasa al estilo visual de AIGOS, sin su marca** (orden de Eduardo: todo entregable suyo lleva ese sello). Cambió solo `sitio/estilo.css` y `index.html`: papel, tinta y bosque, nada de azul ni gradientes ni animaciones; títulos en Sora y texto en Inter. Modo oscuro verde cálido. La guía está en la Agenda (`ESTILO_ENTREGABLES.md`).
- 2026-11-03 · Eduardo decide unir las líneas de las plantillas MT5 del profesor con los precios dichos en los
  directos, porque "ahí están las posibilidades de entradas y salidas". Se usa el código de colores del profesor
  (clase 03): azul = medio, blanca = alto, amarilla = altísimo.
- 2026-11-03 · Eduardo cambió el MT5 de IC Markets por el de Exness: las plantillas (con sus dos líneas del oro) se
  reinstalaron en la carpeta de datos del MT5 de Exness, y `rolo_vivos.py` ahora las busca en cualquier MT5 instalado.
- 2026-11-03 · **Corrección de Eduardo:**
  - se usa SOLO la lógica de colores del profesor, sin rojo; el resto de colores queda "sin clasificar";
  - los niveles firmes son las líneas de las plantillas (`.tpl`) más los dos precios que dio Eduardo para el oro
    (3940.514 y 3887.920, en blanco);
  - los precios de los directos son comentarios de scalp del día, sin la contundencia de esas líneas. La revista
    marca si cada uno cae sobre una línea o no ("sin línea").
  - `rolo_vivos.py` lee las plantillas del MT5 del PC (`lineas_plantillas`).
  - Al publicar, marca cada entrada, stop, TP, nivel y objetivo que esté a menos de 0,25 % de una línea
    (`marcar_zonas`).
  - La revista muestra el color y la fuerza junto al precio.
  - No se publican las plantillas: solo el color de la línea que coincide con un precio ya dicho en el directo.
- 2026-11-03 · Eduardo decide:
  - la web nueva se construye sobre las **3 cajas** (1 intradía · corto plazo, 2 mediano, 3 largo), tanto en la lógica
    como en lo visual. Ya no existe el "cerebro de 4 cajas";
  - lo que el profesor opera en los directos se debe **correlacionar** con lo que dicen los expertos sobre esos mismos
    activos, incluidas sus plantillas de precios analizados por años, que van por colores. Eduardo las enviará.
- 2026-11-02 · Eduardo pide un respaldo manual: si YouTube bloquea o tarda, el directo sale como "pendiente" en la
  revista y se lee pegando la transcripción (`rolo_vivos.py --pegado archivo --inicio "AAAA-MM-DD HH:MM"`) o desde
  Chrome con `fundamental/receptor.py`. El directo de Asia del 2-nov ya está analizado (leído desde Chrome).
- 2026-11-02 · Eduardo decide el horario de la tarea "Bolsa-Radar en vivos del profesor": L-V 11:30 y 12:00 (Nueva
  York) y 21:40 y 22:00 (Asia). Creada en el Programador de tareas.
- 2026-11-02 · Eduardo pide que, por norma, cada directo del profesor se analice al quedar grabado y salga en la
  revista. Se crea `local/rolo_vivos.py` (mismo método que Cava: transcripción + Claude Code con esquema fijo + citas
  comprobadas). La hora de Nueva York en la página pasa a ~9:15 (fin del horario de verano en EE. UU.).
- 2026-10-30 · Eduardo decide: la lectura y la transcripción de los videos (Cava y Pablo Gil) **siguen en el PC**. YouTube
  bloquea los servidores de GitHub y la extracción de tesis usa el plan Pro.
- 2026-10-30 · Se adopta la metodología común (`C:\Users\franc\Agenda\METODOLOGIA.md`): este `ESTADO.md` reemplaza la
  sección 9 del `CLAUDE.md`.
- 2026-10-29 · Eduardo decide: noticias, mercado y tareas del PC solo a las 7, 8 y 9 a. m. Se desactiva el respaldo
  del PC, que relanzaba los flujos fuera de ese horario.
- 2026-10-29 · Repositorio transferido de `Aigosco` a `inversion-lab`. La página, los scripts del PC y la
  documentación ya apuntan allí.
- 2026-10-28 · Se quitan los bots de la página y del arranque. La caja 1 pasa a "Intradía · corto plazo" (curso Tu
  Primer Trade).

## Qué falta / próximos pasos
0. **(2026-12-03, orden de Eduardo) Reemplazar a Claude por la IA local (Ollama) en las 3 tareas pausadas, con Claude como maestro.** Prueba hecha desde la Agenda (video Cava EupAFEXwvNs, ~2.000 palabras, `gemma4:e4b`, mismo SISTEMA+ESQUEMA vía `format` de Ollama): 11 min, 7 tesis (Claude 8), **0 citas no literales**, pero activos vagos («Sectores», «Trading», símbolo «N/A»), no vio XLV ni US500. Plan: (a) `local/ia_local.py` con Ollama y el mismo ESQUEMA; en el prompt 1-2 análisis de Claude como ejemplo resuelto (los 83 tesis.json de Cava y 34 operativa.json de Rolo son las respuestas correctas); (b) `local/examen_local.py`: corre la IA local sobre videos ya analizados por Claude (sin darle ese mismo caso de ejemplo) y mide: tesis emparejadas por activo/símbolo/dirección, citas literales, niveles de Rolo dentro de ±0,1 %; probar también `gemma4:12b-it-q4_K_M` y `qwen3.5:9b`; (c) Rolo (~19.000 palabras por directo): partir por tramos de ~20 min y unir; (d) lectura IA diaria: la más difícil, probar al final; (e) solo la tarea que pase el examen (meta: ≥ 85 % de tesis emparejadas y 0 citas inventadas) vuelve a encenderse con la IA local; Claude ya NO corre en automático (si falla la local, queda pendiente, nunca cae a Claude). Servidor sin GPU (i7-8665U, 4 núcleos): la salida va a ~5 tokens/s.
1. Cargar saldo en la API de Anthropic para encender `resumen.yml` (lectura con IA en la nube) y apagar la tarea
   "Bolsa-Radar lectura IA" del PC: **Eduardo o Javier**. Después, **la consola** hace el cambio.
2. Hacer privado el repositorio: **Javier**. Al hacerlo, hay que avisar a Agenda.
3. Crear la nueva web privada del equipo desde la organización: **Eduardo y Javier**. Requisitos de Eduardo
   (2026-11-03), ver "Lo último".
4. Recibir de **Eduardo** las plantillas de precios por años y colores de los expertos para NQ (Nasdaq), XAU (oro),
   DXY (índice dólar) y BTC. Después, **la consola** las pasa a datos (niveles por año y color, sin inventar nada) y
   las cruza con la operativa de los directos.

## Bloqueos o esperas
- La lectura con IA en la nube espera saldo en la API (desde el 2026-10-19).
- La privacidad del repositorio y la web nueva esperan a Javier (desde el 2026-10-29).

## Alertas
- Las líneas cian y verde de las plantillas quedan "sin clasificar": el profesor no las nombró. Las líneas sin
  color guardado (12 en el DXY) también quedan "sin clasificar".
- Repo público: el mapa completo de las plantillas (los niveles firmes) NO se publica en la revista; queda en el
  MT5 del PC hasta que el repo o la web nueva sean privados.
- A las 11:30 y a las 21:40 el directo puede no tener subtítulos todavía (YouTube tarda en generarlos); si a las
  12:00 o a las 22:00 tampoco están, ese directo no se analiza hasta la siguiente ejecución.
- YouTube bloqueó las descargas automáticas de este PC el 2026-11-02 ("confirma que no eres un bot"). Los directos se
  leyeron desde Chrome con `fundamental/receptor.py`. Si el bloqueo sigue, la tarea automática no podrá bajar
  transcripciones.
- **El repositorio sigue público.** No subir números de cuenta, saldos, resultados en dinero, el portafolio ni
  transcripciones completas.
- Si el PC está apagado entre las 7 y las 9:40 a. m., ese día no hay tesis nuevas de Cava ni publicación del radar y
  del cerebro. Noticias y mercado sí se actualizan, porque corren en GitHub.
- GitHub a veces dispara los horarios con retraso o se salta alguno. El respaldo del PC está desactivado, así que nada
  compensa un horario perdido. Para revisarlo: `gh run list -R inversion-lab/Bolsa-Radar --event schedule`.
