# Airtellecta

**Tablero de análisis de tabaquismo y vapeo en México** · Proyecto académico del Tecnológico de Monterrey, 2026

Airtellecta ayuda a explorar datos de salud pública sobre el consumo de tabaco y el uso de cigarrillos electrónicos. El tablero presenta gráficas interactivas y filtros para comparar tendencias entre periodos y consultar los datos disponibles para cada selección.

## Qué construimos

- **Tablero web.** Visualizaciones interactivas con React, TypeScript y Recharts. [Código del tablero](https://github.com/IntellectaLab/front-airtellecta)
- **API de datos.** Servicio REST en Java con Quarkus que alimenta las visualizaciones. [Código de la API](https://github.com/IntellectaLab/BackAirtellecta)
- **Validación.** Pruebas de API con Postman y pruebas de extremo a extremo automatizadas por el equipo con Cypress.

## Pruebas y hallazgos

José Eduardo Pérez Abundiz implementó gráficas interactivas, las conectó a la API y las validó con datos reales, distintos filtros y periodos sin registros. Las pruebas incluyeron dos situaciones que el tablero debe distinguir: una consulta válida sin datos para el periodo seleccionado y una respuesta de error de la API. También se verificaron respuestas exitosas en Postman.

## English

**Analytics dashboard for tobacco use and vaping in Mexico** · Tecnológico de Monterrey academic project, 2026

Airtellecta helps users explore public health data on tobacco use and vaping. Interactive React, TypeScript, and Recharts visualizations use data from a Java REST API built with Quarkus. Filters let users compare trends across periods and see what data is available for each selection. [Dashboard source](https://github.com/IntellectaLab/front-airtellecta) · [API source](https://github.com/IntellectaLab/BackAirtellecta)

José Eduardo Pérez Abundiz built interactive charts, connected them to the API, and tested them with real data, different filters, and periods with no records. Testing covered two cases the dashboard needs to distinguish: a valid query with no records for the selected period and an API error. He checked successful and error responses in Postman. The team automated end-to-end tests with Cypress.
