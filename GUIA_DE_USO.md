# Meta-loop (v1.0) — Guía rápida de uso

No necesitas redactar un prompt perfecto desde el primer mensaje: basta con describir qué quieres lograr y **Meta-loop** te hará solo las preguntas que falten. Si quieres ir más rápido y ahorrar turnos, usa esta referencia corta.

---

## 1. Qué incluir al pedir un loop

Para construir un buen loop, Meta-loop necesita cinco piezas básicas (puedes darlas desde el inicio o dejar que te las pregunte):

1. **Entregable exacto:** Qué producto o estado final esperas (p. ej., un documento corregido, un archivo optimizado, una tabla auditada).
2. **Entorno de ejecución (*Execution Target*):** Indica desde el inicio si lo correrás en **`Chat Environment`** (una ventana normal de chat) o en **`Agentic Environment`** (un agente con terminal, herramientas o acceso a archivos). *Si lo omites, Meta-loop se detendrá a preguntarte solo esto primero.*
3. **Cómo saber que está bien (*Verification Criteria*):**
   * **Reglas exactas (prioridad):** Cálculos, pruebas, comandos, datos fuente o formatos que deben cuadrar sin margen de error.
   * **Reglas de revisión (*Rubric*):** Condiciones claras de *Cumple / No cumple* (p. ej., «máximo 200 palabras», «cero afirmaciones sin dato de respaldo»).
4. **Qué es intocable (*Scope Boundary*):** Cifras base, secciones, archivos o contratos que el loop tiene prohibido alterar.
5. **Condición de parada y límite (*Stop Condition* e *Iteration Cap*):** Cuándo se da por terminado (p. ej., «0 fallos críticos») y cuántas pasadas máximas permites (o simplemente confirma los valores por defecto).

---

## 2. Qué cambia según tu entorno

| Si vas a usar `Chat Environment` | Si vas a usar `Agentic Environment` |
| :--- | :--- |
| Indica si prefieres **un solo chat** paso a paso (*Turn-Gated Loop*) o **dos chats** para evitar sesgo (*Split-Context Evaluator*: Chat A genera y Chat B evalúa en limpio). | Indica qué **comandos, pruebas o scripts** reales puede ejecutar el agente para verificar su propio trabajo. |
| Aclara si vas a pegar datos fuente, tablas o salidas de consola entre turnos. | Indica qué acciones irreversibles requieren tu **aprobación manual** (p. ej., `git push`, despliegues o borrados). |

---

## 3. Ejemplo 1 — `Chat Environment` (Negocio / Análisis)

*Ejemplo arrancando con una petición breve (sin indicar el entorno).*

**Tu primer mensaje a Gemini Notebook:**
> Quiero un loop para revisar una propuesta comercial antes de enviarla a un cliente: necesito validar que todos los precios y subtotales cuadren con nuestra lista de tarifas, y que el alcance no deje entregas ambiguas.

**Lo que te responde Meta-loop (Paso 0):**
> Te pregunta únicamente si ejecutarás este loop en **`Chat Environment`** o **`Agentic Environment`**.

**Tu respuesta:**
> Chat Environment.

**Lo que te pregunta Meta-loop (Paso 1):**
> Te hace 4–5 preguntas cortas: entregable exacto, reglas de revisión del alcance, qué no tocar, si prefieres *Turn-Gated* o *Split-Context*, y si pegarás la tarifa junto con el borrador.

**Tu respuesta:**
> 1. Entregable: propuesta corregida + lista breve de errores detectados.
> 2. Criterios: precios y totales exactos al centavo contra la tarifa; alcance con entregables medibles y sin palabras ambiguas («según necesidad», «etc.»); resumen inicial en máximo 150 palabras.
> 3. Intocable: no cambiar los precios unitarios de la tarifa ni agregar servicios que no estén en el borrador.
> 4. Patrón: Split-Context Evaluator, máximo 3 pasadas, parar con 0 errores críticos. Sí pegaré la tarifa y el borrador en el primer turno.

**Lo que te entrega Meta-loop (Resultado final):**
1. **Loop Spec:** Ficha resumida con el objetivo, límites, criterios ordenados de simples a complejos, topes y supuestos clave para que la valides en 30 segundos.
2. **Loop Prompt (en inglés por defecto):** Dos bloques listos para copiar y pegar:
   * **Parte 1 (Chat A — Generator):** Donde pegas tu tarifa y tu borrador para generar la propuesta corregida.
   * **Parte 2 (Chat B — Independent Evaluator):** Para pegar en un chat nuevo junto con la tarifa y la salida de Chat A, y auditarla sin sesgo hasta obtener `PASS` (o `ESCALATE` si falta algún dato).

---

## 4. Ejemplo 2 — `Agentic Environment` (Código / Pruebas)

*Ejemplo indicando el entorno desde el primer mensaje para ir directo a las preguntas clave.*

**Tu primer mensaje a Gemini Notebook:**
> Necesito un loop para Agentic Environment que corrija un fallo en el cálculo de descuentos dentro de `src/billing.py` hasta que pasen todas las pruebas sin introducir regresiones.

**Lo que te pregunta Meta-loop (Paso 1 — directo, sin pausa inicial):**
> Como ya especificaste `Agentic Environment`, te pregunta directamente por los comandos de verificación, qué archivos son intocables, el tope de iteraciones y si hay acciones irreversibles con pausa humana.

**Tu respuesta:**
> 1. Entregable: `src/billing.py` corregido.
> 2. Verificación: `ruff check src/billing.py` sin errores y `pytest tests/test_billing.py` pasando al 100 %.
> 3. Intocable: no modificar nada en `tests/` ni cambiar las firmas públicas de las funciones.
> 4. Tope: 6 iteraciones, corrida única en rama local. Pausa humana antes de hacer cualquier commit o push.

**Lo que te entrega Meta-loop (Resultado final):**
1. **Loop Spec:** Plan de ejecución con alcance permitido, archivos bloqueados, orden de pruebas (`ruff` primero por rápido, `pytest` después) y reglas de parada.
2. **Loop Prompt (en inglés por defecto):** Un único bloque listo para pegar en tu agente con el ciclo `inspeccionar -> cambio puntual -> verificar -> conservar o revertir`, prohibición explícita de alterar las pruebas, límites de seguridad y formato de reporte final (*Audit Trail*).

---

## 5. Tres consejos prácticos

* **Idioma:** Escribe siempre en español (o en tu idioma preferido). Meta-loop conversará contigo en ese idioma y generará el **Loop Spec** y el **Loop Prompt** en inglés por defecto para mayor precisión; si los necesitas en español, solo agrégalo al final (*«entrégamelo en español»*).
* **Si te recomienda *Single-Pass*:** No es un error. Significa que tu tarea es directa y se resuelve mejor con un solo prompt sin desperdiciar turnos; puedes aceptar el prompt simple o pedirle que construya el loop de todas formas.
* **No hace falta sobrepensar el primer mensaje:** Si tienes prisa, escribe en dos líneas qué necesitas y en qué entorno lo correrás. El flujo guiado se encarga de completar el resto contigo.