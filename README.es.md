# Cartografía y dibujo de mapas · Guía de práctica de campo · ARA 3694

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica una rutina leve de práctica de campo para hojas de mapa: sesiones, puntos, repaso y meta de 4 semanas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica una rutina leve de práctica de campo para hojas de mapa: sesiones, puntos, repaso y meta de 4 semanas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Las sesiones cortas repetidas vencen a las heroicas que se saltan.
- En el repaso se construye la memoria del mapa: redibuja la ruta de memoria.
- Cuenta puntos hallados y comprobados, no horas estimadas.
- Termina cada sesión eligiendo el primer punto de mañana.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:36940> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Sesiones de práctica por semana** = `3.0`
- **Minutos por sesión** = `65.0`
- **Puntos por sesión** = `8.0`
- **Parte de repaso (%)** = `25.0`

Salidas:

- **Horas de práctica por semana**: `3.25`
- **Puntos por semana**: `24.0`
- **Minutos de repaso por semana**: `48.75`
- **Meta de sesiones en 4 semanas**: `12.0`

```console
$ ./bin/ara3694 demo
Cartography & Map Making Field Practice Coach
{"agent": "ara3694", "name": "Cartography & Map Making Field Practice Coach", "inputs": [3.0, 65.0, 8.0, 25.0], "result": [3.25, 24.0, 48.75, 12.0]}
$ ./bin/ara3694 calculate 3.0 65.0 8.0 25.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3694","port":36940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no navegación: este agente no tiene mapa externo, GPS ni datos en vivo: cada distancia, escala, desplazamiento y declinación es un número que escribes de tu mapa o plan. La matemática de ruta, rumbo y esfuerzo es exacta para el modelo declarado (desplazamientos locales planos, esfuerzo tipo Naismith), pero el terreno real, el clima, los cierres y tu condición deciden el día. Lleva siempre mapa y brújula reales y revisa fuentes oficiales antes de ir.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
