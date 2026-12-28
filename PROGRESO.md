# Progreso del modo automático (desde el 27/12/2026)

Reglas: `AUTONOMIA.md`. Repos: `sdp-imnovarq-sdd` (SDD), `sdp-imnovarq-backend` (B), `sdp-imnovarq-web` (W).
El historial anterior (specs 001–008, sesiones nocturnas) está en git: `git log -- PROGRESO.md`.

## Cola
| Spec | Estado | Rama | Último paso |
|---|---|---|---|
| 009 materiales y entregas | Terminada | `009-materiales-entregas` | 30/30 ✅ verificada y mergeada en main (local) |
| 010 legajos, credencial, pagos | Terminada | `010-legajos-credencial-pagos-contratistas` | 33/33 ✅ verificada y mergeada en main (local) |
| 011 caja chica | Terminada | `011-caja-chica` | 18/18 ✅ verificada y mergeada en main (local) |
| 012 gastos del cliente | Terminada | `012-gastos-del-cliente` | 19/19 ✅ verificada y mergeada en main (local) |
| 013 terminaciones y catálogo | Terminada | `013-terminaciones-catalogo-estudio` | 19/19 ✅ verificada y mergeada en main (local) |
| 014 encargos a terceros | Hecha (merge local) | `014-encargos-a-terceros` | 19/19 |
| 015 incidencias | En curso (implementación) | `015-incidencias` | 13/15 |

## En curso
- 009: tasks.md aprobado (delegado); implementación desde T001.

## Notas para retomar
- Base de desarrollo al 27/12: 16 migraciones aplicadas; Postgres y Redis en Docker (`npm run db:levantar` en B).
- Usuarios de prueba manuales (para el usuario, no tocarlos): `*@prueba.innovarq` y la Arquitecta `arquitecta-e2e@pruebas.innovarq`.
- Playwright cambia las credenciales de la Arquitecta de prueba: después de correrlo, restaurarlas con
  `node <B>/node_modules/tsx/dist/cli.mjs "C:/Users/Daniel Andres Perez/AppData/Local/Temp/claude/s/743037575507/scratchpad/restaurar.mts" "<B>"`
  y limpiar `limite:*` en Redis (`docker exec sdp-imnovarq-backend-redis-1 sh -c "redis-cli --scan --pattern 'limite:*' | xargs -r redis-cli del"`).
- 28/12: T001 commit `4f39477` (B). Migraciones `20261228010000_materiales_entregas` y `20261228020000_permisos_base_27_12` aplicadas en desarrollo. El modelo Prisma sigue llamándose `PedidoMaterialTarea` (no se renombró para no tocar la 007). e2e permisos, semilla y tareas en verde.
