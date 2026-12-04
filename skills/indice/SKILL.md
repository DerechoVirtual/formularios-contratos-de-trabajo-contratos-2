---
name: indice
description: "Índice de los 19 formularios de Contratos de trabajo y contratación laboral — Contratos y pactos II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos de trabajo y contratación laboral — Contratos y pactos II: índice de formularios

> Plugin `formularios-contratos-de-trabajo-contratos-2` · 19 formularios · normativa revisada el 25-11-2026.

## Qué es

Para contratar: contratos indefinidos, temporales y formativos tras la reforma de 2021, fijos discontinuos, relaciones laborales especiales (alta dirección, deportistas, artistas, representantes de comercio, hogar), periodo de prueba, pactos y cláusulas del contrato, ETT y cesión de trabajadores, y su información y comunicación.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-de-trabajo-contratos-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-de-trabajo`: Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras
- `formularios-contratos-de-trabajo-contratos-1`: Contratos y pactos I
- `formularios-contratos-de-trabajo-contratos-3`: Contratos y pactos III
- `formularios-contratos-de-trabajo-contratos-4`: Contratos y pactos IV

### Contratos, pactos y cláusulas (19)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0022 | Contrato de trabajo de pescadores (en inglés) | `contrato-trabajo-pescadores-ingles-lab-0022` |
| LAB-0023 | Contrato de trabajo de pescadores (en euskera) | `contrato-trabajo-pescadores-euskera-lab-0023` |
| LAB-0025 | Contrato de trabajo de pescadores (en gallego) | `contrato-trabajo-pescadores-gallego-lab-0025` |
| LAB-0026 | Contrato de trabajo de pescadores (en valenciano) | `contrato-trabajo-pescadores-valenciano-lab-0026` |
| LAB-0032 | Contrato formativo de práctica profesional del Plan de Recuperación (en valenciano) | `contrato-formativo-practica-profesional-plan-lab-0032` |
| LAB-0033 | Contrato formativo de práctica profesional del Plan de Recuperación (en catalán) | `contrato-formativo-practica-profesional-plan-lab-0033` |
| LAB-0037 | Contrato formativo de práctica profesional del Plan de Recuperación (en euskera) | `contrato-formativo-practica-profesional-plan-lab-0037` |
| LAB-0038 | Contrato formativo de práctica profesional del Plan de Recuperación (en gallego) | `contrato-formativo-practica-profesional-plan-lab-0038` |
| LAB-0039 | Contrato formativo de práctica profesional del Plan de Recuperación | `contrato-formativo-practica-profesional-plan-lab-0039` |
| LAB-0047 | Contrato formativo para la práctica profesional (en catalán) | `contrato-formativo-practica-profesional-catalan-lab-0047` |
| LAB-0050 | Contrato formativo en alternancia (en catalán) | `contrato-formativo-alternancia-catalan-lab-0050` |
| LAB-0051 | Contrato formativo en alternancia (en gallego) | `contrato-formativo-alternancia-gallego-lab-0051` |
| LAB-0052 | Contrato formativo en alternancia (en euskera) | `contrato-formativo-alternancia-euskera-lab-0052` |
| LAB-0053 | Contrato formativo en alternancia (en valenciano) | `contrato-formativo-alternancia-valenciano-lab-0053` |
| LAB-0074 | Contrato del autónomo económicamente dependiente (TRADE) | `contrato-autonomo-economicamente-dependiente-trade-lab-0074` |
| LAB-0086 | Contrato formativo en alternancia de trabajo y formación | `contrato-formativo-alternancia-trabajo-formacion-lab-0086` |
| LAB-0095 | Contrato entre el titular del hogar y el empleado para el servicio del hogar familiar | `contrato-entre-titular-hogar-empleado-servicio-hogar-lab-0095` |
| LAB-0125 | Contrato de trabajo de representante de comercio (relación laboral especial) | `contrato-trabajo-representante-comercio-relacion-lab-0125` |
| LAB-0126 | Contrato de trabajo de un jugador de fútbol profesional con su club | `contrato-trabajo-jugador-futbol-profesional-club-lab-0126` |
