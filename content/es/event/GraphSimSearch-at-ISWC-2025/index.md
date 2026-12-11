---
# Versión en español de content/event/GraphSimSearch-at-ISWC-2025/index.md.
title: "Graph Querying or Similarity Search? Both!"

event: "24th International Semantic Web Conference (ISWC 2025), Research Track"
event_url: "https://iswc2025.semanticweb.org/"

location: "Nara, Japón"

abstract: "Extraer información desde grafos de conocimiento es un desafío algorítmico importante, sobre todo cuando se trata de grafos de conocimiento multimodales, que integran imágenes, texto y/o videos. Los sistemas actuales de gestión de grafos evalúan consultas de grafos de manera eficiente, pero tienen dificultades con los datos multimedia. Para abordarlo, los sistemas se apoyan en metadatos, como embeddings vectoriales, para la búsqueda por similitud. Si bien la evaluación de patrones de grafos y la búsqueda por similitud funcionan bien por separado, las aplicaciones reales suelen requerir su combinación para recuperar contenido multimedia según la estructura del grafo y, a la vez, según criterios de similitud específicos. Este artículo estudia el problema de consultar grafos de conocimiento multimodales combinando patrones de grafos con restricciones de similitud. Lo formalizamos como una tarea de extracción en la que algunos nodos del patrón de grafo se filtran por similitud y, luego, los resultados deben ordenarse según un puntaje de similitud. Aunque un enfoque directo es evaluar primero el patrón de grafo y después ordenar por similitud, presentamos algoritmos alternativos que evalúan ambas tareas en conjunto, aprovechando índices para calcular la similitud de manera eficiente. Nuestra implementación usa una versión aproximada de estos índices, y nuestros experimentos muestran que los sistemas de bases de datos de grafos pueden integrar eficientemente restricciones de similitud semántica en sus consultas."

# Talk start and end times.
#   End time can optionally be hidden by prefixing the line with `#`.
date: '2025-11-05T00:00:00Z'
#date_end: ''
all_day: true

# Schedule page publish date (NOT talk date).
publishDate: '2025-11-05T00:00:00Z'

authors: [admin]
tags: ['Búsqueda por Similitud', 'Grafos de Conocimiento Multimodales', 'MillenniumDB']

# Is this a featured talk? (true/false)
featured: false

links:
  - icon: twitter
    icon_pack: fab
    name: Seguir
    url: https://twitter.com/ferradest
  - name: Artículo
    url: es/publication/2025-iswc-calisto-gq+sim/
#url_code: ''
#url_pdf: ''
url_slides: 'pptx/GraphSimSearch-ISWC2025.pptx'
url_video: ''

slides: ""
---
