# Progreso de la sesión nocturna (rama `night/2026-12-08` en los tres repos)

Repos: `sdp-imnovarq-sdd` (SDD), `sdp-imnovarq-backend` (B), `sdp-imnovarq-web` (W).
La rama nocturna sale de `main` en el SDD y de `003-catalogo-presupuestos` en B y W. Nada se sube.

## Completadas
- 003 H22 (W `e9eb3ff`), H23 y H24 (SDD `4f769cd`): retoques de texto de la verificación final.

## En curso
- Spec 004 (cobros, cuotas y recibos): leyendo spec, plan y código existente.

## Próximas
1. 004: T001 → T031, en el orden de tasks.md.
2. 005: T001 → T028.

## Notas para retomar
- Playwright cambia las credenciales de desarrollo de la Arquitecta: después de correrlo, restaurarlas con
  `node <B>/node_modules/tsx/dist/cli.mjs "C:/Users/Daniel Andres Perez/AppData/Local/Temp/claude/s/743037575507/scratchpad/restaurar.mts" "<B>"`
  y limpiar `limite:*` en Redis (`sdp-imnovarq-backend-redis-1`).
