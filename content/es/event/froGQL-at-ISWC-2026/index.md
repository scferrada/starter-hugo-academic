---
# Versión en español de content/event/froGQL-at-ISWC-2026/index.md.
title: "froGQL: Worst-Case Optimal Joins and Type-Driven Optimization for Lightweight GQL"

event: "25th International Semantic Web Conference (ISWC 2026), Resources Track"
event_url: "https://iswc2026.semanticweb.org/"

location: "Bari, Italia"

abstract: "Presentamos froGQL, una base de datos de grafos de código abierto que guarda un grafo de propiedades, su esquema y sus índices en un único archivo y corre dentro de la aplicación que la usa, al estilo de SQLite, implementando el estándar ISO GQL. froGQL hace dos contribuciones. Primero, su motor evalúa consultas de múltiples patrones con Leapfrog Triejoin, un algoritmo óptimo en el peor caso cuyo costo está acotado por el mayor resultado que la consulta podría producir, aplicado directamente sobre una disposición de adyacencia ordenada, de modo que no se construyen resultados intermedios. En consultas que parten de un nodo identificado por una propiedad indexada y luego siguen varias aristas, froGQL es el más rápido de los tres sistemas que medimos en el LDBC Social Network Benchmark: 13 ms en IC2 frente a 19 ms de Kùzu y 21 ms de GraphQLite, y 1,1 ms en IC11 frente a los 4,8 ms de Kùzu. Ese margen se gana resolviendo el filtro de igualdad sobre el nodo inicial antes de que empiece la búsqueda: sin eso, IC11 toma 4,6 s. Segundo, un sistema de tipos estático rechaza, antes de leer cualquier parte del grafo, las consultas que no pueden devolver resultados. La verificación cuesta 0,1 ms en una consulta de cuatro saltos que, de otro modo, el motor pasaría 132 s enumerando, y se mantiene bajo el 1 % del tiempo de consulta en 26 de los 36 casos válidos medidos; no depende del runtime de froGQL y puede ponerse delante de cualquier motor GQL que cumpla el estándar. froGQL tiene licencia MIT y está disponible en https://github.com/pleiad/frogql, con paquetes para Rust, Python, Node.js y el navegador."

# Talk start and end times.
#   End time can optionally be hidden by prefixing the line with `#`.
date: '2026-10-28T15:30:00Z'
date_end: '2026-10-28T17:45:00Z'
all_day: false

# Schedule page publish date (NOT talk date).
publishDate: '2026-09-29T00:00:00Z'

authors: [admin]
tags: ['froGQL', 'GQL', 'Bases de Datos de Grafos']

# Is this a featured talk? (true/false)
featured: false

links:
  - icon: twitter
    icon_pack: fab
    name: Seguir
    url: https://twitter.com/ferradest
  - name: Artículo
    url: es/publication/2026-iswc-avendano-frogql/
#url_code: ''
#url_pdf: ''
url_slides: 'pdf/froGQL-ISWC2026.pdf'
url_video: ''

slides: ""
---
