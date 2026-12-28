# ☀️ ARA 5882 · Cronista · Relojes de Sol y Sombras

[![CI](https://github.com/allyxzs/ara5882/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5882/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5882/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5882/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5882/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Relojes de Sol y Sombras** en el rol de **Cronista**. **Función:** Diario de sombras a lo largo del día. Registra sesiones, momentos, bocetos y retrospectivas.

- ☀️ Diario de sombras a lo largo del día
- ☀️ Relojes de Sol y Sombras: escribe el momento mientras está fresco
- ☀️ Revisa antes fecha, lugar, fase de la Luna y condiciones del cielo
- ☀️ Deja que tus ojos se adapten a la oscuridad por 20 minutos

## Captura
![ARA 5882 screenshot](docs/screenshot.png)

## Demostración
![ARA 5882 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5882.cr` with specs in `spec/ara5882_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
