# Progreso de la sesión nocturna (rama `night/2026-12-08` en los tres repos)

Repos: `sdp-imnovarq-sdd` (SDD), `sdp-imnovarq-backend` (B), `sdp-imnovarq-web` (W).
La rama nocturna sale de `main` en el SDD y de `003-catalogo-presupuestos` en B y W. Nada se sube.

## Completadas
- 004 T002 (B `e4d38f5`), T003 (B `3534bcc`), T004+T016 (B `e841608`), T005 (B `58a6f43`), T006+T017 (B `3dfa97e`), T007+T020 (B `69cd7d6`), T008+T018 (B `7d29f7f`), T009+T019 (B `9c4c265`), T010+T021 (B `c56c50a`), T011+T022 (B `44c8abb`; más `4dc11e9` y su formato: timeout del e2e de PDF de la 003), T012+T023 (B `585587e`), T013+T024 (B `5ed3d82`), T014+T025 (B `ebcc095`), T015 (B `daab941`). Backend de la 004 completo. T031: sin commit propio, cada ruta se documentó al crearla (openapi.json regenerado en cada commit; 0 rutas de cobros sin summary ni respuesta 2xx; openapi y contrato e2e pasan). T026 (W `82e1457`). T027 (B `b4472a5` disparadorTipo en la cuota, W `981a9a8`). T028 (W `2f990c2`, en /presupuestos/[id]/pagos: N-012). T030: hecha dentro de T027 (Deslizar en validar y en registrar pago). T029 (W `5e2bd06`, `07e719b`; corre tras migrar la base de desarrollo, N-013 resuelta; arreglos B `fc233e4` N-022 y B `a2a83b0`). Fase 7 (N-021): T037 (B `4e5920c`, W `c288ea1`), T038 (W `02722ac`). Verificación y fase 6: T032 (B `ddd6e55`), T033 (B `0d3b45f`), T034 (W `bd693e7`), T035 (B `ed23ce9`), T036 (B `c459658`); N-021.
- 005 T001 (B `084ea27`), T002 (B `7c7cd26`; N-014), T003 (B `72294ff`), T012 (B `7efc9e4`), T004+T013 (B `64f5189`; N-015), T005+T014 (B `4eb9cb8`), T006+T015 (B `e8b8697`), T007+T016 (B `441f571`; N-016), T008+T017 (B `1cde673`), T009+T018 (B `7273128`), T010+T019 (B `ce03ac0`; N-017), T011+T020 (B `4bce81b`; N-018), T021 (W `c0e3358`), T022 (W `6e52fd6`), T023 (W `df5fb1d`), T024 (W `510d289`), T025 (W `ed3b3fa`), T027 (W `39586b7`), T028 (B `5cd2bef`, W `94ebd37`). T026 (W `64e0444`, `07e719b`). Verificación (`9a57e46`) y fase 6: T029 (B `c7f6988`, W `78ea15c`), T030 (B `6130905`), T031 (B `48e7958`; N-019), T032 (B `5f5a1ed`, W `3c1d475`), T033 (B `3c8ad48`, W `a2b3dc3`), T034 (B `0849720`); N-020. Fase 7 (N-017): T035 (B `055ace9`, `b07e749`; W `667fb40`; migración `20261209180000_cuota_anulada`, aplicada en desarrollo el 09/12); T036 (B `5e94019`; W `ca18824`; migración `20261209200000_devoluciones`, aplicada en desarrollo el 09/12; Playwright cobros 5/5 y obras 3/3). Arreglo 004: fecha de acreditación del recibo un día antes (B `8ae7f96`). Arreglo 004: enlaces de avisos al panel de Administración (B `f6c5ad4`).
- N-009: aviso y reproceso de eventos descartados (B `f7b9c7e`).
- 004 T001: modelo y migración `20261209010000_cobros` (B `26a5483`).
- 003 H22 (W `e9eb3ff`), H23 y H24 (SDD `4f769cd`): retoques de texto de la verificación final.

## En curso
- 006 (rama `006-cronograma-gantt` en los tres repos): T001 (B `0e36aa9`; migración `20261210010000_cronograma`, sin aplicar en desarrollo; N-023), T002 (B `2147478`, `5d3353d`), T003 (B `b301441`), T004 (B `8ba492d`), T005+T017 (B `704c81c`), T006+T007+T018 (B `f26495e`), T008 (B `fe74f1d`; reglas puras de T019). T019-T021 (B `9912c83`; e2e T009, T010), T022 (B `c19b13e`), T023 (B `3a96c69`; e2e T013), T024+T025 (B `d6653eb`; e2e T012), T026 (B `228cc82`; e2e T014), T027 (B `fae2487`; e2e T015), T028 (B `5867d4e`; e2e T016), T011 (B `7c72c94`), T029 (B `c5af392`); corrección de T001 (B `352fb94`; N-024). Backend: unit 439, e2e 848 (83 archivos). Migración `20261210010000_cronograma` aplicada en desarrollo el 09/12. Web: T030 (W `74f5e26`), T031 (W `34f10e3`), T032 (W `81b0356`, `23c3def`), T033 (W `e08efad`), T034 (W `76db58a`), T035 (W `9351bc7`), T036 (W `849ed8c`), T037 (W `753ecf2`), T038 (W `7a172fd`; Playwright cronograma 5/5), T039 (documentación, N-025). Siguiente: T040.

## Próximas
1. 006: T040 (suite completa y /sdd-verify).

## Notas para retomar
- Playwright cambia las credenciales de desarrollo de la Arquitecta: después de correrlo, restaurarlas con
  `node <B>/node_modules/tsx/dist/cli.mjs "C:/Users/Daniel Andres Perez/AppData/Local/Temp/claude/s/743037575507/scratchpad/restaurar.mts" "<B>"`
  y limpiar `limite:*` en Redis (`sdp-imnovarq-backend-redis-1`).
