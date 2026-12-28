# Progreso del modo automático (desde el 27/12/2026)

Reglas: `AUTONOMIA.md`. Repos: `sdp-imnovarq-sdd` (SDD), `sdp-imnovarq-backend` (B), `sdp-imnovarq-web` (W).
El historial anterior (specs 001–008, sesiones nocturnas) está en git: `git log -- PROGRESO.md`.

## Cola
| Spec | Estado | Rama | Último paso |
|---|---|---|---|
| 009 materiales y entregas | En curso | `009-materiales-entregas` | Tareas aprobadas (25); sigue T001 |
| 010 legajos, credencial, pagos | Pendiente | | |
| 011 caja chica | Pendiente | | |
| 012 gastos del cliente | Pendiente | | |
| 013 terminaciones y catálogo | Pendiente | | |
| 014 encargos a terceros | Pendiente | | |
| 015 incidencias | Pendiente | | |

## En curso
- 009: tasks.md aprobado (delegado); implementación desde T001.

## Notas para retomar
- Base de desarrollo al 27/12: 16 migraciones aplicadas; Postgres y Redis en Docker (`npm run db:levantar` en B).
- Usuarios de prueba manuales (para el usuario, no tocarlos): `*@prueba.innovarq` y la Arquitecta `arquitecta-e2e@pruebas.innovarq`.
- Playwright cambia las credenciales de la Arquitecta de prueba: después de correrlo, restaurarlas con
  `node <B>/node_modules/tsx/dist/cli.mjs "C:/Users/Daniel Andres Perez/AppData/Local/Temp/claude/s/743037575507/scratchpad/restaurar.mts" "<B>"`
  y limpiar `limite:*` en Redis (`docker exec sdp-imnovarq-backend-redis-1 sh -c "redis-cli --scan --pattern 'limite:*' | xargs -r redis-cli del"`).
