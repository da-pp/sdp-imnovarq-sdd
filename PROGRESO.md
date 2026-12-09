# Progreso de la sesión nocturna (rama `night/2026-12-08` en los tres repos)

Repos: `sdp-imnovarq-sdd` (SDD), `sdp-imnovarq-backend` (B), `sdp-imnovarq-web` (W).
La rama nocturna sale de `main` en el SDD y de `003-catalogo-presupuestos` en B y W. Nada se sube.

## Completadas
- 004 T002 (B `e4d38f5`), T003 (B `3534bcc`), T004+T016 (B: ver git log, «T004+T016»).
- 004 T001: modelo y migración `20261209010000_cobros` (B `26a5483`).
- 003 H22 (W `e9eb3ff`), H23 y H24 (SDD `4f769cd`): retoques de texto de la verificación final.

## En curso
- 004 T005+T017: comprobantes (subida por cliente y contacto, datos bancarios por moneda).

## Próximas
1. 004: T001 → T031, en el orden de tasks.md.
2. 005: T001 → T028.

## Notas para retomar
- Playwright cambia las credenciales de desarrollo de la Arquitecta: después de correrlo, restaurarlas con
  `node <B>/node_modules/tsx/dist/cli.mjs "C:/Users/Daniel Andres Perez/AppData/Local/Temp/claude/s/743037575507/scratchpad/restaurar.mts" "<B>"`
  y limpiar `limite:*` en Redis (`sdp-imnovarq-backend-redis-1`).
