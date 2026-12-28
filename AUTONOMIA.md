# Modo automático (desde el 27/12/2026)

El usuario pidió desarrollar sin preguntar las specs aprobadas, una detrás de otra. Cualquier sesión (interactiva o lanzada por `retomar.ps1`) sigue estas reglas.

## Qué hacer
1. Leer `PROGRESO.md` (dónde quedó el trabajo) y `DECISIONES.md` (qué se decidió).
2. Trabajar la **cola** en orden: **009 → 010 → 011 → 012 → 013 → 014 → 015**. Las 016–020 no están aprobadas: no se tocan.
3. Para cada spec, con los skills del plugin `sdd-assistant`:
   1. `/sdd-plan` → `plan.md`. Lo aprueba la sesión (el usuario lo delegó el 27/12/2026): estado `Aprobado (delegado por el usuario, 27/12/2026)`.
   2. `/sdd-tasks` → `tasks.md`, aprobado igual.
   3. `/sdd-implement` → tarea por tarea, tests primero, un commit por tarea en el repo de código con el ID (`T00X: …`), y `- [x]` en `tasks.md`.
   4. `/sdd-verify` → `verification.md`. Si no cumple, crear tareas de corrección y repetir hasta que cumpla.
   5. Suite completa en verde (backend: unit, e2e, lint, typecheck; web: unit, lint, typecheck, build; Playwright de la spec y por lotes).
   6. Merge de la rama de la spec a `main` **en local** en los tres repos (`git merge --no-ff`), y pasar a la siguiente spec.
4. Ramas: `NNN-slug` en los tres repos, saliendo de `main`.
5. Una duda que la spec no resuelve **no frena el trabajo**: tomar la opción más simple y coherente con la constitución y la base, y registrarla en `DECISIONES.md` (`N-0xx`, con contexto, opción elegida, impacto y urgencia). Si la duda obliga a cambiar una spec aprobada, cambiarla primero y anotarlo en su historial.
6. Actualizar `PROGRESO.md` al terminar cada tarea (commit y suite), para que una sesión nueva pueda retomar.

## Qué no hacer
- **No hacer push** ni abrir PRs. Nada sale de la máquina.
- No `git reset --hard`, `git clean`, `git branch -D`, `rm -rf`, ni reescribir historia.
- No migrar otra base que la de desarrollo (`docker compose` del backend). Las migraciones nuevas se aplican en desarrollo con `npx prisma migrate dev`.
- No tocar `.env` salvo para agregar variables nuevas que pida el plan.
- No tocar las specs 016–020 ni el sitio público (`C:\dev_zapotech\innovarq-frontend`).
- No hacer preguntas al usuario: no hay nadie para responder.

## Entorno
- Usar la herramienta **Bash** (Git Bash) para los comandos; la sesión automática no tiene permisos de PowerShell.
- La sesión automática tiene una lista cerrada de comandos permitidos (`retomar.ps1`). Usar **comandos simples**: uno por llamada, o encadenados con `&&` (por ejemplo `cd ../sdp-imnovarq-backend && npm run test`). Nada de `for`, `while`, `$(...)` ni `[ ... ]`: se rechazan. Para leer o buscar en varios archivos, usar Read, Glob y Grep.
- Correr los scripts desde el repo: `cd ../sdp-imnovarq-backend && npm run <script>` (o `npm --prefix ../sdp-imnovarq-backend run <script>`).
- Postgres y Redis: `npm run db:levantar` en el backend (Docker Desktop tiene que estar abierto; si no responde, anotarlo en `PROGRESO.md` y seguir con lo que no lo necesite).
- Playwright cambia las credenciales de la Arquitecta de prueba: después de correrlo, restaurarlas con el script de las notas de `PROGRESO.md` y limpiar `limite:*` en Redis.
- Puede haber servidores de desarrollo corriendo (web en 3000, API en 3001) para pruebas del usuario: no matarlos; si un test necesita esos puertos, usar otros o anotarlo.

## Cuando se acaba el límite de uso
La sesión se corta sola. `retomar.ps1`, lanzado cada hora por el Programador de tareas (`ClaudeAutomatico`), abre una sesión nueva si no hubo actividad en los últimos 30 minutos ni hay tests corriendo. La sesión nueva empieza por este archivo.
