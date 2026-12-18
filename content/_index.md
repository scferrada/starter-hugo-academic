---
# Leave the homepage title empty to use the site title
# The Spanish home page is content/es/_index.md. Blocks and their order must
# match in both files: a block added or moved here has to be repeated there.
title: Sebastián Ferrada
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Biography
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: collection
    id: featured
    content:
      title: Featured Publications
      filters:
        folders:
          - publication
        featured_only: true
    design:
      columns: '2'
      view: card
  - block: collection
    content:
      title: Recent Publications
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
      title: Projects
      filters:
        folders:
          - project
    design:
      columns: '2'
      view: compact
  - block: collection
    id: promotion
    content:
      title: Self-promotion
      filters:
        folders:
          - promotion
    design:
      columns: '2'
      view: compact
  - block: news
    id: news
    content:
      title: Latest News
    design:
      columns: "1"
  - block: press
    id: press
    content:
      title: In the Media
    design:
      columns: "1"
  - block: collection
    id: talks
    content:
      title: Recent & Upcoming Talks
      filters:
        folders:
          - event
    design:
      columns: '2'
      view: list
  - block: collection
    id: posts
    content:
      title: Recent Posts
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
      title: Contact
      subtitle:
      text:
      # Contact (add or remove contact options as necessary)
      email: sebastian dot ferrada at uchile dot cl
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
          name: DM Me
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