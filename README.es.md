# AgroVisión Entre Ríos

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md) [![es](https://img.shields.io/badge/lang-es-yellow.svg)](README.es.md)

Monitoreo de lotes agrícolas de Entre Ríos, Argentina, con imágenes satelitales, datos climáticos y aprendizaje automático.

> 🚧 En desarrollo. Este proyecto crece etapa por etapa como parte de mi formación en ingeniería de IA.

## Problema

Los productores no tienen una forma simple de ver cómo evoluciona cada lote durante la campaña, qué zonas tienen problemas y qué esperar de la cosecha.

## Solución (planificada)

Una plataforma que analiza el estado de los lotes agrícolas con imágenes satelitales Sentinel-2 y datos climáticos (y, más adelante, imágenes de dron), y le genera al productor un informe en lenguaje claro.

## Hoja de ruta

| Etapa | Avance | Estado |
|---|---|---|
| 0 | Imágenes satelitales de un lote real, NDVI con NumPy y su evolución en una campaña | ✅ Terminada |
| 1 | Modelo que estima el rinde por departamento con NDVI y clima | ⬜ |
| 2 | Modelo de visión que marca zonas problemáticas (anegamiento, baja cobertura, malezas) | ⬜ |
| 3 | Generador de informes con salida estructurada y sin números inventados | ⬜ |
| 4 | Agente que responde preguntas del productor usando las herramientas del sistema | ⬜ |
| 5 | Sistema completo desplegado con demo pública, evaluaciones en CI y trazas | ⬜ |
| 6 | Validación de entradas, permisos mínimos, pruebas de inyección de prompts, SECURITY.md | ⬜ |
| 7 | Ajuste fino con imágenes propias de dron (si se consiguen) | ⬜ |

## Resultados de la etapa 0

Evolución del NDVI de un lote de referencia del departamento Gualeguaychú (Entre Ríos) durante la campaña 2024/25, calculado con imágenes Sentinel-2, sin nubes ni sombras.

![NDVI medio durante la campaña 2024/25](docs/images/ndvi_2024_25.png)

- **Fechas usables:** 23 de 51 (con al menos el 80 % del lote sin nubes ni sombras).
- **NDVI máximo:** 0,84 el <FECHA DEL PICO>, coherente con el cultivo en plena cobertura.
- Análisis completo: [`ml/notebooks/01_ndvi.ipynb`](ml/notebooks/01_ndvi.ipynb)

## Cómo reproducirlo

Requisitos: [uv](https://docs.astral.sh/uv/) y una cuenta gratuita de [Copernicus Data Space](https://dataspace.copernicus.eu).

```bash
git clone https://github.com/RodrigoBombieri/agrovision.git
cd agrovision/ml
uv sync
uv run python src/agrovision/data/download_sentinel2.py
```

Después abrí `ml/notebooks/01_ndvi.ipynb` y corré todas las celdas.

## Tecnologías

- **ML y datos:** Python, NumPy, pandas, PyTorch, FastAPI
- **API de backend:** .NET
- **Panel web:** Angular
- **Infraestructura:** Docker, GitHub Actions

## Fuentes de datos

Todos los datos son públicos:

- Imágenes Sentinel-2: Copernicus Data Space
- Clima: SMN (Servicio Meteorológico Nacional) / Open-Meteo
- Estimaciones agrícolas: datos abiertos del Ministerio de Agricultura de la Nación

Las imágenes y los datasets no se guardan en este repositorio.

## Licencia

MIT. Ver [LICENSE](LICENSE).