# Innovarq — SDD

Este repo es la fuente de verdad (Spec-Driven Development con el plugin `sdd-assistant`). El código vive en repos hermanos.

## Espacio de trabajo esperado
```
innovarq/
├── sdp-imnovarq-sdd/       ← este repo (.sdd/, specs/, docs/)
├── sdp-imnovarq-backend/   ← API NestJS
└── sdp-imnovarq-web/       ← Next.js + PWA
```
Abrir Claude Code desde este repo con acceso a los otros dos:
`claude --add-dir ../sdp-imnovarq-backend --add-dir ../sdp-imnovarq-web`

## Rutas en tasks.md
- `backend/…` = `../sdp-imnovarq-backend/…`
- `web/…` = `../sdp-imnovarq-web/…`
- Los comandos de test, lint y build se corren dentro de cada repo de código.

## Reglas
- Seguir `.sdd/constitution.md` y las fases del plugin (no implementar sin `tasks.md`).
- Ante contradicciones manda `docs/fuentes/INNOVARQ_MVP_DEFINICION.md`; las decisiones posteriores están en `.sdd/base/decisiones.md`.
- Marcar las tareas como `- [x]` en este repo; los commits de código van en el repo de código correspondiente, con el ID de tarea en el mensaje (`T00X: …`).
