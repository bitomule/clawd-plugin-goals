---
name: goal-tracker
description: Sistema de seguimiento de objetivos basado en Atomic Habits. Hábitos diarios, semanales y metas medibles con streaks, coaching IA y accountability. Usar cuando el usuario reporta progreso, pregunta por objetivos, o necesita motivación.
metadata: {"clawdbot":{"emoji":"🎯"}}
---

# Goal Tracker - Objetivos y Hábitos

Sistema de tracking basado en **Atomic Habits** de James Clear, con IA para detectar patrones y coaching contextual.

## Principios

1. **Hazlo obvio** - Recordatorios en el momento justo
2. **Hazlo atractivo** - Streaks, celebraciones
3. **Hazlo fácil** - Reportar con lenguaje natural
4. **Hazlo satisfactorio** - Progreso visual, WHY siempre presente

## Herramienta: `goals`

### Acciones Principales

| Acción | Descripción | Cuándo usar |
|--------|-------------|-------------|
| `add` | Crear objetivo | Usuario quiere añadir un nuevo objetivo |
| `list` | Listar objetivos | Ver todos los objetivos o filtrar |
| `get` | Ver detalle | Ver info completa de un objetivo |
| `log` | **Registrar progreso de hábito** | Usuario dice "fui al gym", "hice ejercicio" |
| `review` | Check-in con reflexión | Revisión semanal con rating y obstáculos |
| `next` | Siguiente objetivo | ¿Qué necesita atención? |
| `coaching` | Consejo IA | Usuario necesita motivación |
| `insights` | Ver patrones | ¿Qué patrones hay? |
| `history` | Ver historial | Ver logs pasados de un objetivo |

## Registrar Progreso de Hábitos

Cuando el usuario cuenta que ha hecho un hábito, usa `log`, no `review`:
- "He ido al gym"
- "Hoy hice ejercicio"
- "Gym ✓"
- "Entrené piernas"

```
goals → action: log
  goalId: "ir-al-gym-3-d-as-semana"
  note: "Leg day"
```

Para registrar días pasados:
```
goals → action: log
  goalId: "ir-al-gym-3-d-as-semana"
  note: "Upper body"
  date: "2026-01-19"
```

El `goalId` lo genera el plugin a partir del título, y las letras con tilde y la ñ
se convierten en guiones: cópialo de la respuesta de `add` o de `list`, no lo deduzcas.

`review` es para check-ins reflexivos (semanales), en los que el usuario quiere:
- Evaluar su progreso con rating (struggling/slow/on-track/exceeding)
- Reflexionar sobre obstáculos y victorias

## Crear Objetivos

```
goals → action: add
  title: "Ir al gym 3 días/semana"
  type: habit
  frequency: weekly
  target: 3
  unit: días
  why: "Estar fuerte para mi futuro hijo"
  identity: "Soy una persona que cuida su salud"
  tags: ["salud", "ejercicio"]
```

## Tipos de Objetivos

### 1. Hábito (habit)
Para acciones recurrentes: gym, meditar, leer
- `frequency`: daily, weekly, monthly, quarterly, yearly
- `target`: número de veces
- Usar `log` para registrar cada vez que se completa

### 2. Milestone
Logros puntuales que desbloquean otros
- `prerequisites`: ids de los objetivos previos requeridos; con ellos, el objetivo se crea bloqueado
- Al completar un objetivo del que dependen otros: `update` con `status: achieved` y después `unlock`

### 3. Medible (measurable)
Para métricas numéricas: revenue, ahorro, peso
- Usar `review` con `value` para registrar valores

## Respuestas del Sistema

`log` y `review` devuelven el progreso del periodo, la racha, si falta uno o si el
periodo está completado, el WHY y el próximo check-in. Celebra el avance con esos datos.

## Accountability (Discutir Excusas)

Cuando el usuario pone excusas:

1. **Reconoce** la dificultad
2. **Recuerda** el WHY (está en el objetivo)
3. **Propone** alternativa más fácil
4. **Pregunta** directamente

```
Usuario: "Hoy no puedo ir al gym, estoy cansado"

Claudi: "Entiendo que estés cansado. Pero recuerda:
lo haces para estar fuerte para tu futuro hijo.

¿Y si hoy haces algo más ligero? 15 min de estiramientos
en casa también cuenta.

¿O prefieres comprometerte a ir mañana?"
```

## IA y Patrones

- `coaching` da consejos sobre un objetivo: identidad, días sin check-in si está en riesgo,
  revisiones recientes, ajuste del target, obstáculos, victorias y el WHY.
- `insights` muestra los patrones guardados. Si responde que aún no hay, dilo y no los inventes.

## Comandos del Usuario → Acciones

| Usuario dice | Acción |
|--------------|--------|
| "Fui al gym" | `log` |
| "He ido al gym hoy" | `log` |
| "Ayer hice ejercicio" | `log` con date de ayer |
| "Gym lunes y miércoles" | 2x `log` con dates |
| "¿Cómo voy?" | `list` + resumen |
| "¿Qué toca hoy?" | `next` |
| "Necesito motivación" | `coaching` |
| "Añade objetivo X" | `add` |
| "¿Qué días fui al gym?" | `history` |
| "Historial de ejercicio" | `history` |

## Notas Técnicas

- Los datos se guardan en `~/clawd/goals/users/default/`
- El progreso se calcula automáticamente por periodo, según la `frequency` del objetivo
- Cada `log` crea un review interno con rating "on-track"
