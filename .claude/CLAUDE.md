# CLAUDE.md — Guía y Plantilla

## ¿Qué es este archivo?

`CLAUDE.md` es un archivo de instrucciones persistentes para Claude Code (la IA de Anthropic).
Claude lo lee automáticamente al inicio de cada sesión. Todo lo que escribas aquí se aplica
siempre, sin que tengas que repetirlo en cada conversación.

**Dónde colocarlo:**
- `CLAUDE.md` en la raíz del proyecto → instrucciones para ese proyecto
- `~/.claude/CLAUDE.md` → instrucciones globales para todos tus proyectos

---

## ¿Para qué sirve?

- Decirle a Claude quién eres y qué rol tienes
- Definir el stack técnico del proyecto
- Imponer convenciones de código (formato, nombres, etc.)
- Prohibir acciones peligrosas (deploys, borrados, etc.)
- Ahorrar tokens — no tienes que re-explicar el contexto cada vez

---

## Plantilla base

Copia y adapta las secciones que necesites. Borra las que no apliquen.

---

### 1. Agente (quién soy)

```markdown
## Agente

- **Usuario:** [Tu nombre] · [Tu rol] · [Tu nivel: junior / senior / estudiante…]
- **Objetivo:** [Qué quieres conseguir con Claude en este proyecto]
```

**Ejemplo:**
```markdown
## Agente

- **Usuario:** María López · Desarrolladora fullstack · 3 años de experiencia
- **Objetivo:** Mantener y añadir features al panel de administración
```

---

### 2. Contexto del proyecto

```markdown
## Proyecto

[Describe brevemente qué hace la app, para quién y por qué existe.]

**Estado actual:** [MVP / En producción / En refactor / etc.]
**Prioridad:** [Qué es más importante ahora mismo]
```

---

### 3. Stack técnico

```markdown
## Stack

- **Frontend:** [React 18 / Vue 3 / Next.js / etc.]
- **Backend:** [Node + Express / Django / Laravel / etc.]
- **Base de datos:** [PostgreSQL / MongoDB / etc.]
- **Otros:** [Docker / Redis / S3 / etc.]

### Comandos clave

\`\`\`bash
npm run dev        # arrancar en desarrollo
npm run build      # build de producción
npm test           # tests
\`\`\`
```

---

### 4. Convenciones de código

```markdown
## Convenciones

- **Módulos:** ESM (import/export) — nunca CommonJS
- **Formato:** Prettier — comillas simples, semi, tabWidth 2, printWidth 100
- **Nombres:**
  - Componentes → PascalCase (UserCard.jsx)
  - Funciones/vars → camelCase (getUserData)
  - Constantes → UPPER_SNAKE_CASE (MAX_RETRIES)
- **CSS:** [Tailwind / BEM / CSS Modules / etc.]
```

---

### 5. Estructura de archivos

```markdown
## Estructura

\`\`\`
src/
  components/   # componentes reutilizables
  views/        # páginas (una por ruta)
  services/     # llamadas a API
  stores/       # estado global (Pinia / Zustand / Redux)
  utils/        # helpers puros sin side effects
\`\`\`
```

> Solo incluye lo que no sea obvio. Claude ya entiende estructuras estándar.

---

### 6. Restricciones absolutas

```markdown
## Restricciones

- **PROHIBIDO** hacer push, merge o deploy — los aplico yo manualmente
- **PROHIBIDO** borrar archivos sin confirmación explícita
- **PROHIBIDO** modificar archivos de configuración de CI/CD
- No tocar [módulo X] — está en proceso de refactor por otro equipo
```

---

### 7. Prácticas de trabajo

```markdown
## Prácticas

- Leer archivos existentes antes de escribir código nuevo
- Preferir editar sobre reescribir archivos completos
- Sin introducciones ni cierres innecesarios en las respuestas
- Soluciones simples y directas — no añadir abstracciones sin pedirlas
- Sin comentarios obvios en el código
- Al terminar una tarea, recomendar /clear para limpiar contexto
```

---

### 8. Áreas fuera de alcance

```markdown
## Fuera de alcance

- El backend — actuar como si no existiera (lo gestiona otro equipo)
- La base de datos en producción — nunca ejecutar queries destructivas
- [Cualquier otro módulo o sistema que Claude no debe tocar]
```

---

## Consejos para escribirlo bien

| Hazlo | No hagas |
|---|---|
| Sé específico y concreto | Escribir instrucciones vagas |
| Prioriza lo que cambia tu comportamiento | Documentar lo obvio |
| Usa ejemplos cortos | Bloques de texto largos sin estructura |
| Actualízalo cuando cambie el proyecto | Dejarlo desactualizado |

---

## Ejemplo mínimo funcional

```markdown
# CLAUDE.md

## Proyecto
App de gestión de inventario para una tienda. Stack: Vue 3 + Vite + Pinia. Backend en Laravel (no tocar).

## Convenciones
- ESM, Prettier: comillas simples, semi, tabWidth 2
- Componentes en PascalCase

## Restricciones
- No hacer push ni deploy
- No modificar src/api/ — lo gestiona otro equipo

## Prácticas
- Leer antes de escribir
- Soluciones simples, sin over-engineering
```

---

> Este archivo lo lee Claude al inicio de cada sesión. Cuanto más claro y específico,
> menos tendrás que repetirte y más útil será la IA en tu proyecto.
