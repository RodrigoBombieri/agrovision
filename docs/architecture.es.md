# AgroVisión Entre Ríos — Documento de diseño

[![en](https://img.shields.io/badge/lang-en-red.svg)](architecture.md) [![es](https://img.shields.io/badge/lang-es-yellow.svg)](architecture.es.md)

> Documento vivo: se actualiza al final de cada etapa.
> Última actualización: Etapa 0.

## Problema

Los productores de Entre Ríos no tienen una forma simple de seguir cómo evoluciona cada lote durante la campaña. Los datos satelitales son gratuitos, pero es difícil bajarlos, procesarlos e interpretarlos sin conocimientos técnicos. Por eso, problemas como el anegamiento, una mala emergencia del cultivo o las malezas muchas veces se detectan tarde, cuando arreglarlos cuesta más, y lo que se espera del rinde se basa en la intuición y no en datos.

## Alcance

**Incluye:**
- Monitoreo de la vegetación de lotes individuales con imágenes Sentinel-2 (NDVI y su evolución en una campaña).
- Estimación del rinde por departamento con índices de vegetación y datos climáticos.
- Detección de zonas problemáticas dentro de un lote (anegamiento, baja cobertura, malezas).
- Un informe en lenguaje claro para el productor, en el que cada número se puede rastrear hasta los datos.
- Un asistente que responde preguntas sobre un lote usando las herramientas del sistema.

**No incluye:**
- Recomendaciones agronómicas (dosis, productos, mapas de aplicación).
- Monitoreo en tiempo real: el satélite vuelve a pasar cada 5 días aproximadamente, y las nubes pueden alargar ese plazo.
- Predicción del rinde por lote (no hay datos públicos de rinde a nivel de lote).
- Datos personales de productores o propietarios.

## Requisitos

**Funcionales:**
- Bajar y recortar imágenes Sentinel-2 de un lote a partir de su contorno.
- Calcular el NDVI de cada fecha y graficar su evolución en una campaña.
- Enmascarar nubes y sombras para que no distorsionen el índice.
- Generar un informe con salida estructurada y sin números inventados.

**No funcionales:**
- Costo: USD 0, usando solo planes gratuitos y datos abiertos.
- Privacidad: solo datos públicos; los lotes se identifican por coordenadas, nunca por su dueño.
- Reproducibilidad: semillas aleatorias fijas y versiones de datos documentadas.
- Usabilidad: la demo final tiene que funcionar desde el celular.

## Arquitectura

```mermaid
flowchart LR
    S2[Sentinel-2<br/>Copernicus] --> ING
    WX[Clima<br/>SMN / Open-Meteo] --> ING
    AG[Estimaciones agrícolas<br/>datos abiertos del Ministerio] --> ING

    subgraph ML["ml/ (Python)"]
        ING[Ingesta de datos] --> FEAT[Variables<br/>NDVI, clima]
        FEAT --> MOD[Modelos<br/>rinde, zonas problemáticas]
        MOD --> REP[Generador de informes<br/>LLM]
        REP --> AGT[Agente]
        MOD --> PYAPI[FastAPI]
        AGT --> PYAPI
    end

    PYAPI --> NET["API .NET<br/>api/"]
    NET --> WEB["Panel Angular<br/>web/"]
```

| Componente | Responsabilidad | Etapa |
|---|---|---|
| Ingesta de datos | Bajar y recortar imágenes y datos climáticos de un lote | 0 |
| Variables | NDVI y otros índices, resúmenes climáticos | 0–1 |
| Modelo de rinde | Estimar el rinde por departamento con NDVI y clima | 1 |
| Modelo de zonas problemáticas | Segmentar anegamiento, baja cobertura y malezas | 2 |
| Generador de informes | Informe estructurado en lenguaje claro, sin números inventados | 3 |
| Agente | Responder preguntas del productor usando las herramientas del sistema | 4 |
| FastAPI | Exponer los modelos al resto del sistema | 4–5 |
| API .NET | Lógica de negocio, lotes, usuarios y control de acceso | 4 |
| Panel Angular | Mapas, gráficos e informes para el productor | 5 |

## Datos

| Fuente | Qué | Licencia | Volumen |
|---|---|---|---|
| Copernicus Data Space | Imágenes Sentinel-2 L2A (bandas de 10 m) | Libre y abierta (términos de Copernicus) | Una escena pesa cerca de 1 GB; recortada a un lote, unos pocos MB |
| Open-Meteo / SMN | Clima diario (lluvia, temperatura) | CC BY 4.0 (Open-Meteo) | Chico (CSV) |
| Ministerio de Agricultura | Estimaciones históricas de rinde por departamento | Datos abiertos (revisar cada dataset) | Chico (CSV) |

- Las imágenes y los datasets van en `data/` y nunca se suben al repo (ver `.gitignore`).
- No se usan datos personales. Los lotes se identifican solo por su geometría.

## Evaluación

| Etapa | Qué se mide | Línea de base |
|---|---|---|
| 0 | El NDVI queda entre -1 y 1, y la curva de la campaña coincide con el calendario del cultivo (bajo en la siembra, máximo en la floración, cae en la cosecha) | Calendario esperado del cultivo en la región |
| 1 | Error absoluto medio del rinde por departamento | Promedio histórico del departamento |
| 2 | IoU de las zonas problemáticas detectadas | Umbral simple sobre el NDVI |
| 3 | Números de los informes que no están en los datos de origen (meta: 0) | — |

## Riesgos y preguntas abiertas

- **Nubes:** las nubes de verano pueden dejar huecos largos en la serie. Mitigación: usar la capa de clasificación de escena (SCL) para enmascarar nubes y descartar las fechas nubladas.
- **Contornos de los lotes:** no hay un registro público de contornos de lotes; hay que dibujarlos a mano.
- **Detalle de los datos de rinde:** los datos públicos de rinde están solo por departamento, lo que limita la etapa 1.
- **Imágenes de dron (etapa 7):** depende de conseguir acceso a un dron; puede que no se dé.
- **Planes gratuitos:** los límites de las APIs pueden cambiar.
- **Pregunta abierta:** TODO — ¿qué lote y qué cultivo y campaña van a ser el caso de referencia?

## Caso de referencia (Etapa 0)

- Lote: departamento y localidad más cercana, por ejemplo Gualeguaychú department, near Urdinarrain.
- Cultivo y campaña: el cultivo que creés que es y 2024/25. Si no estás seguro del cultivo, poné to be confirmed with the NDVI curve / a confirmar con la curva de NDVI.
- Fechas analizadas: 2024-10-01 to 2025-05-31 / del 01/10/2024 al 31/05/2025.
- Resultado: 23 de 51 fechas usables (≥ 80 % despejado); NDVI medio máximo de 0,84 el 02-04-2025. El NDVI quedó entre -1 y 1 y la curva sigue el calendario esperado del cultivo.