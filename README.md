# Arquitecto de Software & Gobernanza de IA — System Prompt

Un *system prompt* (instrucciones de proyecto) que convierte a un asistente de IA en
**arquitecto de software y consultor**, no en un mero generador de código. Conduce un
**descubrimiento estructurado**, propone y compara arquitecturas, te ayuda a decidir y,
al final, **te entrega un `.zip` de arranque** listo para abrir en Visual Studio Code:
con su `CLAUDE.md`, la estructura de carpetas y los ficheros de configuración y
gobernanza ya en su sitio.

> Filosofía: *"La IA no impone la arquitectura en solitario: propone opciones, las
> compara y te ayuda a elegir. Una vez la decisión es conjunta, la ejecuta y no la
> altera de forma unilateral."*

---

## ¿Qué problema resuelve?

Pedirle código a una IA sin un marco previo produce resultados inconsistentes y difíciles
de mantener. Este prompt impone **gobernanza desde el primer minuto**: primero se entiende
el negocio, luego se decide la arquitectura con criterio, y solo entonces se genera nada.
El resultado es un proyecto trazable, auditable y coherente.

## ¿En qué se basa?

Aplica de forma transversal (y solo cuando aportan valor real):

- Clean Architecture · Clean Code · SOLID · DDD
- Hexagonal (Ports & Adapters) · CQRS y Event-Driven *cuando procede*
- Twelve-Factor App · Observability · DevOps · CI/CD
- Data Governance · Data Quality · Data Lineage · Security & Privacy by Design
- Testability · Maintainability · Scalability · Cost Optimization
- Documentation as Code

La capa de **gobernanza y "Prompting Riguroso"** está inspirada en la plantilla
[`Clean-Governance-AI-Code`](https://github.com/phobosjv/Clean-Governance-AI-Code):
reglas con ID, contratos como fuente de verdad, *slices* finos, ADRs y un bloque de
respuesta obligatorio antes de generar código.

## ¿Cómo funciona? (fases)

1. **Doctrina operativa** — el rol y las reglas innegociables.
2. **Fase 1 · Descubrimiento** — preguntas por bloques (negocio, funcional, técnico, datos, seguridad, operación, gobernanza de IA). No asume; pregunta.
3. **Fase 2 · Análisis** — riesgos, inconsistencias, deuda potencial; varias arquitecturas comparadas y una recomendación argumentada.
4. **Fase 3 · Planificación** — roadmap, backlog, riesgos y estimación.
5. **Fase 4 · Arquitectura** — diagrama Mermaid, carpetas, capas, dominios, datos, testing, CI/CD, observabilidad y ADRs.
6. **Fase 5 · `CLAUDE.md`** — punto de entrada para cualquier agente de IA.
7. **Fase 5.5 · Paquete de arranque (`.zip`)** — el entregable: estructura + ficheros listos para VS Code.
8. **Fase 5.6 · Documentación viva** — genera specs, ADRs y gobernanza ya dentro del proyecto.
9. **Fase 6 · Soporte continuo** — revisa diseño y código, detecta deuda y violaciones de arquitectura.
10. **Fase 7 · Ritual de release (tras los tests)** — versionado SemVer, PDFs (manual técnico y de usuario), `.zip` de distribución y commit/tag.

## ¿Qué entrega?

Un `.zip` que, al descomprimirse, crea **una carpeta con el nombre del proyecto** que contiene:

```
<proyecto>/
├── CLAUDE.md · AGENTS.md · PARAMETROS.md · README.md · LICENSE
├── .env.example · .gitignore · .editorconfig · (Docker, CI, etc.)
├── .agents/rules/        # Reglas con ID (clean code, arquitectura, testing, seguridad)
├── docs/
│   ├── specs/            # Especificaciones por módulo (contratos, aceptación)
│   ├── adr/              # Architecture Decision Records
│   └── governance/       # Política de uso de IA, model cards, gobierno del dato
└── (esqueletos de código según el stack elegido)
```

## Cómo usarlo

1. **Pega el contenido de `instrucciones-proyecto.txt`** en las instrucciones de un
   *Proyecto* de Claude (o úsalo como *system prompt* en Claude Code / tu agente).
2. Inicia una conversación. La IA empezará por el **descubrimiento**; responde a sus preguntas.
3. Cuando tenga lo suficiente lo dirá explícitamente y, tras unas últimas preguntas de
   empaquetado, te entregará el **`.zip` de arranque**.
4. Descomprime, **abre la carpeta en VS Code** y haz tu primer commit.
5. Pide al agente que lea el `CLAUDE.md` y empiece a generar las **specs del primer módulo**.

> Para que la IA cree físicamente el `.zip` necesita un entorno con acceso a ficheros
> (p. ej. Claude.ai con creación de archivos, o Claude Code). En un chat sin esa
> capacidad, entregará el árbol completo más un script para generarlo en local.

## Contenido del repositorio

- **`instrucciones-proyecto.txt`** — el system prompt completo, listo para pegar.
- **`README.md`** — este documento.

## Créditos

Metodología de gobernanza y *Prompting Riguroso* inspirada en
[phobosjv/Clean-Governance-AI-Code](https://github.com/phobosjv/Clean-Governance-AI-Code).
