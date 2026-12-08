# Asteroids

Clon del clásico arcade **Asteroids** implementado en canvas HTML5 puro, sin dependencias ni bundler.

## Demo:

[Asteroids demo](https://klerith.github.io/claude-asteroids/)

## Descripción

Nave espacial en un campo de asteroides con envolvimiento de bordes (el espacio es toroidal). Destruye asteroides para sumar puntos: los grandes se parten en medianos, los medianos en pequeños. Incluye power-ups especiales y tipos de asteroides únicos como la estrella fugaz.

## Tecnologías

- **HTML5 Canvas** — renderizado 2D
- **JavaScript (ES6+)** — lógica del juego en un solo archivo `game.js`
- Sin frameworks, sin bundler, sin dependencias

## Cómo correr

Abre `index.html` directamente en el navegador (doble clic), o usa un servidor local:

```bash
npx serve .
```

Luego visita `http://localhost:3000`.

## Controles

| Tecla     | Acción     |
| --------- | ---------- |
| `←` `→`   | Rotar nave |
| `↑`       | Propulsar  |
| `Espacio` | Disparar   |

## Puntuación

| Asteroide | Puntos |
| --------- | ------ |
| Grande    | 20     |
| Mediano   | 50     |
| Pequeño   | 100    |

## Características

- 3 vidas con invencibilidad temporal al reaparecer (parpadeo)
- Asteroides se parten en fragmentos más pequeños al ser destruidos
- Partículas de explosión al destruir asteroides

<!-- docs:arquitectura -->

---

# Arquitectura del proyecto

## Stack

- HTML
- CSS
- JavaScript (sin dependencias)

## Arquitectura

- Clases ES6 por entidad (`Ship`, `Asteroid`, `Bullet`, `Particle`) y bucle `requestAnimationFrame` con `dt`.

### Estructura

| Ruta | Contenido |
|---|---|
| `index.html` | Canvas y carga del script |
| `game.js` | Entidades, bucle de juego e input |

## Puesta en marcha

- Servidor local (o abrir `index.html`): `npx serve .`

## Notas

- Tamaño del canvas fijado en dos sitios: `const W = 800; const H = 600;` en `game.js` y `width`/`height` del `<canvas>` en `index.html`. Deben coincidir.
- `pressed()` es lectura destructiva: limpia la tecla; llamarlo como máximo una vez por frame y tecla.
- `dt` limitado a 50 ms (`Math.min((ts - lastTime) / 1000, 0.05)`).
