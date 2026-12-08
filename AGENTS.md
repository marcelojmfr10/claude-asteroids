# AGENTS.md — 02-asteroids

Juego de asteroides en canvas HTML5, sin dependencias.

## Stack

- HTML
- CSS
- JavaScript (sin dependencias)

## Comandos

| Comando | Uso |
|---|---|
| `npx serve .` | Servidor local (o abrir `index.html`) |

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html` | Canvas y carga del script |
| `game.js` | Entidades, bucle de juego e input |

## Arquitectura

- Clases ES6 por entidad (`Ship`, `Asteroid`, `Bullet`, `Particle`) y bucle `requestAnimationFrame` con `dt`.

## Convenciones

- Indentación 2 espacios, comillas simples, punto y coma obligatorio.
- Comentarios en español; separadores de sección `// ── Etiqueta ─────`.
- Sin paso de build: los cambios en `game.js` se ven al recargar.

## Precauciones

- Tamaño del canvas fijado en dos sitios: `const W = 800; const H = 600;` en `game.js` y `width`/`height` del `<canvas>` en `index.html`. Deben coincidir.
- `pressed()` es lectura destructiva: limpia la tecla; llamarlo como máximo una vez por frame y tecla.
- `dt` limitado a 50 ms (`Math.min((ts - lastTime) / 1000, 0.05)`).

Más detalle en [README.md](./README.md).
