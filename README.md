# Real Estate Intelligence Platform (REIP)

**Describe la casa que buscas y la plataforma interpreta el mercado.**

Buscar vivienda con filtros rígidos no dice si un anuncio está caro ni si la zona encaja con tu forma de vivir. REIP es una plataforma para Ciudad de Panamá que recibe la búsqueda en lenguaje natural, ordena las propiedades por compatibilidad y marca con un semáforo si el precio está bajo, en rango o sobre el mercado.

Proyecto semestral de la Universidad Tecnológica de Panamá, entregado en julio de 2026. La versión en vivo está pausada. Este repositorio es una vitrina: **no contiene el código fuente**.

![Página de inicio con el buscador en lenguaje natural](capturas/inicio.png)

![Los tres módulos de la plataforma](capturas/modulos.png)

## Datos

1,177 propiedades de 9 corregimientos, obtenidas de un portal inmobiliario y enriquecidas con datos externos de la zona (OpenStreetMap, transporte y lugares).

## Cómo funciona

```mermaid
flowchart LR
    S["Anuncios y<br/>datos de la zona"] --> D[("Base de datos")]
    D --> M1["M1 · Compatibilidad"]
    D --> M2["M2 · Valuación"]
    M1 --> M3["M3 · Interpretación<br/>en lenguaje natural"]
    M2 --> M3
    M3 --> W["Aplicación web"]
```

**Stack:** Python · scikit-learn · FastAPI · Next.js · MapLibre · Supabase (PostgreSQL, PostGIS, pgvector) · Gemini · Railway · Vercel

## Valuación: la decisión de modelo

| Modelo | Error medio (MAE) en prueba | Sobre el precio promedio | Papel |
|---|---|---|---|
| KNN | US$ 187,543 | 33.4 % | Semáforo en producción |
| Random Forest | US$ 149,270 | 26.6 % | Comparación |

Random Forest tuvo 20.4 % menos error. Se eligió KNN por explicabilidad: cada semáforo se justifica con propiedades comparables. El costo de esa decisión es precisión, y el margen de error de ambos modelos todavía es amplio.

Además, KMeans separa el mercado en dos segmentos: compacto o económico y grande o premium.

## Mi rol

**PM y Technical Lead** de un equipo de 4. Diseñé el flujo de datos de punta a punta, desde la extracción hasta el despliegue, elegí los algoritmos y trabajé el motor de valuación (KNN, Random Forest y KMeans). La lógica de la aplicación se programó con asistencia de IA.

## Equipo

Helio Castillo (PM, Technical Lead y valuación) · Juan Copri (recuperación semántica) · Ariel Montoya (calidad de anuncios y orquestación NLP) · Daniel Rivas (pipeline de datos e índice de zona)

---

**Helio Castillo** · [GitHub](https://github.com/hecastillosaenz) · [LinkedIn](https://linkedin.com/in/castillohelio)
