---
title: "RPA: A Recursive Path Algebra for Evaluating Regular Path Queries"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Roberto García
  - Renzo Angles
  - admin

# Author notes (optional)
#author_notes:
#  - 'Equal contribution'
#  - 'Equal contribution'

# Same day as the other three AMW 2026 papers, written one hour "earlier" (+01:00)
# on purpose: the lists sort by date, newest first, and break ties by title, so
# this is what keeps this paper fourth among the AMW 2026 ones.
date: '2026-11-11T00:00:00+01:00'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2026-12-14T00:00:00Z'

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ['1']

# Publication name and optional abbreviated publication name.
publication: "In *17th Alberto Mendelzon International Workshop on Foundations of Data Management*"
publication_short: "In *AMW 2026*"

abstract: "Regular Path Queries (RPQs) are widely used to express navigational patterns over graph-structured data. While RPQs are supported in several graph query languages, their evaluation typically relies on automaton-based techniques, which limit query optimization. This paper introduces RPA, a recursive path algebra for RPQ evaluation consisting of four operators: selection, join, union, and recursive join. RPA is structured in two layers: a basic algebra that is equivalent to regular path queries, and an extension with path semantics (Walk, Trail, Acyclic, Simple) that matches the distinct path behaviors required by modern graph query languages such as GQL and SQL/PGQ. The main characteristic of RPA is that it operates over sets of paths, allowing query composition and paths as query outputs. We formalize the syntax and semantics of each operator across both layers and present the compositional rules for constructing and evaluating RPA expressions. We analyze algebraic properties that enable query rewriting and optimization for both the basic and extended algebra, and establish a bijective translation between regular expressions and the basic RPA fragment."

# Summary. An optional shortened abstract.
#summary: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis posuere tellus ac convallis placerat. Proin tincidunt magna sed ex sollicitudin condimentum.

tags: 
  - Graph Databases
  - Regular Path Queries
  - Path Algebra
  - GQL

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

# No PDF yet: it gets added (as 2026-amw-garcia-rpa.pdf in this folder) once the
# proceedings are out on CEUR.
url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
#image:
#  caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/pLCdAaMFLTE)'
#  focal_point: ''
#  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: [u-inicia, fondecyt-iniciacion]

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
#slides: example
---
