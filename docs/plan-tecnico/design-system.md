# Plan técnico — Design system

**Estado:** borrador · **Fuentes:** MVP §17 (identidad visual, reemplaza la guía del 13/10), §21 (UX), Constitución X

## Tokens
| Token | Valor |
|---|---|
| `--color-tinta` | `#111110` |
| `--color-salvia` | `#82866F` |
| `--color-marfil` | `#F1EDE4` |
| `--color-blanco` | `#FFFFFF` |
| Bordes y divisores | tinta al 10–15% |
| Texto secundario | tinta al 40–70% (sobre claro); marfil al 45–60% (sobre oscuro) |
| Fondos suaves | salvia al 20–30% |
| Degradado sobre fotos | `linear-gradient(to top, rgba(17,17,16,.5) 0%, transparent 60%)` |
| `--font-serif` | Cormorant Garamond 300/400 (títulos, cifras, citas) |
| `--font-sans` | Inter 300/400 (cuerpo, navegación, botones, etiquetas) |
| Etiquetas | 0.55–0.7rem, MAYÚSCULAS, tracking 0.2–0.35em |
| Radio | 0 (salvo avatares) |
| Bordes | 1px |

Las fuentes se cargan como fuentes web (el sitio actual no lo hace, MVP §17.2).

## Estados con color (a definir)
La paleta no tiene rojo, verde ni ámbar para estados (aprobado, rechazado, crítico, vencido). **Propuesta:** derivar tonos apagados compatibles con la paleta y validar contraste AA.

## Componentes base
Botón (texto y contorno), input, select, tabla, tarjeta de obra ("carpeta"), barra inferior por perfil (4–5 íconos), hoja que sube (detalle), deslizar para confirmar, sello animado, visor de imágenes con marcadores, árbol de pendientes, línea de tiempo por etapas, Gantt.

## UX (MVP §21)
- Mobile-first para cliente, contratista y aprobaciones de la arquitecta.
- Una acción principal por pantalla; lenguaje sin jerga para cliente y contratista.
- Metáforas sutiles (carpeta de obra, mesa de dibujo, muestrario, sello) sin texturas recargadas; si confunden en pruebas, gana la versión simple.
- Áreas táctiles de 44 px o más; animaciones desactivables con `prefers-reduced-motion`.

## Pendiente
Revisar qué componentes ya existen en el repo del frontend para alinear tokens y nombres.
