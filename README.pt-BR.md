# Cartografia e desenho de mapas · Guia de prática de campo · ARA 3694

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja uma rotina leve de prática de campo para folhas de mapa: sessões, pontos, revisão e meta de 4 semanas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja uma rotina leve de prática de campo para folhas de mapa: sessões, pontos, revisão e meta de 4 semanas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Sessões curtas repetidas vencem sessões heroicas puladas.
- É na revisão que a memória de mapa se constrói: redesenhe a rota de memória.
- Conte pontos achados e conferidos, não horas estimadas.
- Termine cada sessão escolhendo o primeiro ponto de amanhã.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:36940> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Sessões de prática por semana** = `3.0`
- **Minutos por sessão** = `65.0`
- **Pontos por sessão** = `8.0`
- **Parcela de revisão (%)** = `25.0`

Saídas:

- **Horas de prática por semana**: `3.25`
- **Pontos por semana**: `24.0`
- **Minutos de revisão por semana**: `48.75`
- **Meta de sessões em 4 semanas**: `12.0`

```console
$ ./bin/ara3694 demo
Cartography & Map Making Field Practice Coach
{"agent": "ara3694", "name": "Cartography & Map Making Field Practice Coach", "inputs": [3.0, 65.0, 8.0, 25.0], "result": [3.25, 24.0, 48.75, 12.0]}
$ ./bin/ara3694 calculate 3.0 65.0 8.0 25.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3694","port":36940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não navegação: este agente não tem mapa externo, GPS nem dados ao vivo - cada distância, escala, deslocamento e declinação é um número que você digita do seu mapa ou plano. A matemática de rota, rumo e esforço é exata para o modelo declarado (deslocamentos locais planos, esforço tipo Naismith), mas terreno real, clima, interdições e sua condição decidem o dia. Leve sempre mapa e bússola reais e confira fontes oficiais antes de ir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
