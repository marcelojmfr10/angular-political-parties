# AGENTS.md — 02-political-parties

Cliente Angular de votación en tiempo real de partidos con gráfica (Chart.js) sobre WebSocket.

## Stack

- Angular 21.2.0
- TypeScript 5.9.2
- RxJS 7.8.0
- Chart.js 4.5.1
- Vitest 4.0.8

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/live-chart/` | Página, BarChart y formularios |
| `src/app/web-sockets/` | Servicio de conexión y tipos de mensajes |
| `src/app/types/` | Tipos de dominio |

## Arquitectura

- `WebSocketConnectionService` mantiene la conexión y reparte mensajes; el estado de la UI se actualiza con cada evento.
- Chart.js se registra en `main.ts`.

## Convenciones

- Angular 21 standalone: archivos sin sufijo `.component` (`chart-page.ts`, clase `ChartPage`).
- Tests con Vitest (`ng test`), formato con Prettier (`.prettierrc`).
- Rutas en `app.routes.ts`.

## Precauciones

- Requiere `Bun-Servers/02-political-parties` corriendo en `localhost:3200`.

Más detalle en [README.md](./README.md).
