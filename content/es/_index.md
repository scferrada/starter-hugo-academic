---
# Versión en español de content/_index.md. Los bloques y su orden tienen
# que ser los mismos en los dos archivos: si se agrega o se mueve un bloque
# en uno, hay que repetirlo en el otro.
title: Sebastián Ferrada
# Descripción de la portada para buscadores y redes sociales.
summary: 'Sebastián Ferrada, Profesor Asistente de la Universidad de Chile. Investigo sobre grafos de conocimiento: su extracción, su gestión y su uso para consultas, navegación y aplicaciones de inteligencia artificial.'
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Biografía
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: collection
    id: featured
    content:
      title: Publicaciones destacadas
      filters:
        folders:
          - publication
        featured_only: true
    design:
      columns: '2'
      view: card
  - block: collection
    content:
      title: Publicaciones recientes
      text:
      count: 10
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      columns: '2'
      view: citation
  - block: collection
    id: project
    content:
      title: Proyectos
      filters:
        folders:
          - project
    design:
      columns: '2'
      view: card
  - block: collection
    id: promotion
    content:
      title: Autopromoción
      filters:
        folders:
          - promotion
    design:
      columns: '2'
      view: compact
  - block: news
    id: news
    content:
      title: Últimas noticias
    design:
      columns: "1"
  - block: press
    id: press
    content:
      title: En los medios
    design:
      columns: "1"
  - block: collection
    id: talks
    content:
      title: Charlas recientes y próximas
      filters:
        folders:
          - event
    design:
      columns: '2'
      view: list
  - block: collection
    id: posts
    content:
      title: Entradas recientes
      subtitle: ''
      text: ''
      # Choose how many pages you would like to display (0 = all pages)
      count: 5
      # Filter on criteria
      filters:
        folders:
          - post
        author: ""
        category: ""
        tag: ""
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ""
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      # Choose a layout view
      view: compact
      columns: '2'
  - block: contact
    id: contact
    content:
      title: Contacto
      subtitle:
      text:
      # Contact (add or remove contact options as necessary)
      email: sebastian punto ferrada arroba uchile punto cl
      # phone: 888 888 88 88
      # appointment_url: 'https://calendly.com'
      address:
        street: Beauchef 851, Of. BPO 518, Santiago, Chile
        # city: Stanford
        # region: CA
        # postcode: '94305'
        # country: United States
        # country_code: US
      # directions: Enter Building 1 and take the stairs to Office 200 on Floor 2
      #office_hours:
      #  - 'Monday 10:00 to 13:00'
      #  - 'Wednesday 09:00 to 10:00'
      contact_links:
        - icon: twitter
          icon_pack: fab
          name: Escríbeme por DM
          link: 'https://twitter.com/ferradest'
      # Automatically link email and phone or display as text?
      autolink: true
      # Email form provider
      #form:
      #  provider: netlify
      #  formspree:
      #    id:
      #  netlify:
          # Enable CAPTCHA challenge to reduce spam?
      #    captcha: false
    design:
      columns: '2'
---