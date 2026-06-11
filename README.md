# 🗂️ Sistema de Prompts para Gerencia de Proyectos con IA

> Automatiza el seguimiento, análisis y comunicación de tus proyectos usando inteligencia artificial — sin cambiar tu forma de trabajar.

---

## ¿Qué es esto?

Este repositorio contiene un **sistema de 5 prompts encadenados** diseñado para que cualquier Project Manager pueda gestionar sus proyectos con ayuda de IA, desde la inicialización hasta el reporte al cliente.

La idea es simple: en lugar de usar la IA para tareas sueltas, aquí la salida de cada prompt alimenta al siguiente, como una línea de producción. El resultado es un flujo completo que cubre todo el ciclo de vida del proyecto.

---

## ¿Para quién es?

- Project Managers que quieren reducir el tiempo administrativo
- Equipos que manejan múltiples proyectos simultáneamente
- Cualquier persona que necesite reportar avances a clientes y equipos internos de forma clara y profesional

---

## ¿Qué incluye?

### 📋 Plantilla Excel
Una plantilla lista para usar con:
- Estructura flexible para proyectos por **fases** o **lista plana de tareas**
- Columnas optimizadas: ID, Fase, Categoría, Tarea, Responsable, Fechas, Prioridad, Estado y Avance
- Dropdowns para Estado (Pendiente / En progreso / Bloqueado / Completado) y Prioridad (Alta / Media / Baja)
- Código de colores por estado para identificar riesgos de un vistazo

### 🤖 Sistema de 5 Prompts

| # | Prompt | ¿Qué hace? |
|---|--------|------------|
| 1 | **Inicialización** | Captura los datos del proyecto y genera la estructura base en Excel |
| 2 | **Carga de tareas** | Acepta tareas dictadas, en lista o combinadas. Detecta duplicados automáticamente |
| 3 | **Standup diario** | Procesa el resumen de la reunión diaria y actualiza el Excel |
| 4 | **Análisis de salud** | Genera semáforo por tarea, alertas críticas y nivel de riesgo del proyecto |
| 5 | **Notificaciones semanales** | Produce dos versiones del reporte: una interna (con métricas detalladas) y una para el cliente (ejecutiva y sin fricción interna) |

---

## ¿Cómo funciona el flujo?

```
Prompt 1          Prompt 2           Prompt 3              Prompt 4           Prompt 5
Inicializar  →  Cargar tareas  →  Standup diario  →  Análisis salud  →  Notificaciones
proyecto         (inicial o          (actualiza          (diagnóstico        (interna +
                  mid-sprint)          Excel)             del proyecto)        cliente)
```

**El PM interactúa en dos momentos del día:**
- ☀️ Después del standup → Prompt 3
- 📅 Cada viernes → Prompt 4 + Prompt 5

---

## ¿Cómo usarlo?

1. Descarga la plantilla `plantilla-proyecto.xlsx`
2. Abre tu IA de preferencia (Claude, ChatGPT, Gemini, etc.)
3. Copia el **Prompt 1** y comienza la conversación
4. Sigue el flujo — cada prompt te indicará cuándo usar el siguiente

No necesitas conocimientos técnicos. Los prompts están diseñados para funcionar con lenguaje natural.

---

## Compatibilidad

Los prompts funcionan con cualquier modelo de lenguaje moderno. Probado con **Claude (Anthropic)**.

---

## Contribuciones

¿Tienes ideas para mejorar el sistema? ¿Lo adaptaste para tu industria o tipo de proyecto? Los forks y sugerencias son bienvenidos.

---
