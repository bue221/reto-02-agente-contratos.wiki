# Wiki · Agente "Registro de Contratos Vigentes"

Documentación técnica del repositorio: cómo está construido, por qué y cómo cambiarlo sin romper nada. El enunciado está en [`docs/PRD.md`](https://github.com/bue221/reto-02-agente-contratos/blob/main/docs/PRD.md), las decisiones de la entrega en [`SOLUCION.md`](https://github.com/bue221/reto-02-agente-contratos/blob/main/SOLUCION.md) y las reglas para agentes de código en [`AGENTS.md`](https://github.com/bue221/reto-02-agente-contratos/blob/main/AGENTS.md).

## En 30 segundos

El maestro de contratos de la empresa está congelado desde el 2026-05-30. Este agente es el **punto único de recepción**: lee un buzón de correos, extrae los datos de cada contrato con una confianza por campo, lo clasifica contra el maestro, registra lo limpio, **pide confirmación humana** para lo dudoso y genera alertas de vencimientos y pólizas.

```mermaid
flowchart LR
  U[Analista] -->|chat o bandeja| W[Front React]
  W -->|HTTP /api| B[Backend Bun + Hono]
  B --> A[Ciclo del agente]
  A -->|enviar| L[ProveedorLlm: Gemini u offline]
  A -->|contratos_*| T[Herramientas zod]
  T --> F[(fixtures/ solo lectura)]
  T --> O[(out/ maestro, archivo, logs)]
```

## Páginas

| Página | Para qué |
|---|---|
| [Primeros pasos](Getting-Started) | Instalar, levantar en local, variables de entorno, flujo de la demo. |
| [Arquitectura](Architecture) | Capas, dependencias, composición y concurrencia. |
| [Estructura del proyecto](Project-Structure) | Qué hay en cada carpeta y archivo. |
| [Ciclo del agente](Agent-Loop) | Turno, topes, confirmación humana (CA1–CA5) y sesiones. |
| [Herramientas](Tools) | Contrato `contratos_*`, validación, log y cómo llamarlas. |
| [Extracción](Extraction) | Extractor determinista y niveles de confianza. |
| [Reglas de negocio](Business-Rules) | RN1–RN7, clasificación, campos efectivos y estados de un mensaje. |
| [Datos y almacenamiento](Data-and-Storage) | Fixtures de entrada y cada archivo de `out/`. |
| [API HTTP](API) | Endpoints, cuerpos, errores tipados. |
| [Front](Frontend) | Pestañas, componentes y cliente de API. |
| [Proveedores LLM](LLM-Providers) | Interfaz `ProveedorLlm`, Gemini, offline, cómo agregar otro. |
| [Módulo reutilizable](Agent-Module) | `modulo/` (bonus PRD 9.4) y su sincronía. |
| [Pruebas](Testing) | Organización, utilidades y CI. |
| [Despliegue](Deployment) | Docker, Vercel + AWS Lightsail, Render. |
| [Contribuir](Contributing) | Convenciones, recetas paso a paso y checklist. |
| [Glosario](Glossary) | Términos del dominio y equivalencias español ↔ inglés. |

## Enlaces rápidos

- Demo pública: <https://reto02-contratos.vercel.app>
- Comandos: `bun install && bun run dev` · `bun test` · `bun run typecheck` · `bun run demo`
