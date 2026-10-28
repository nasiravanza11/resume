---
title: 'Home'
date: 2023-10-24
type: landing

# Note: `username` refers to the user's folder name in `content/authors/`

# Page sections
sections:
  - block: biography
    content:
      username: me
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download Résumé
        url: uploads/resume.pdf
    design:
      show_status: false
      spacing:
        padding: ['0', '0', '6rem', '0']
      banner:
        filename: kalen-emsley-Bkci_8qcdvQ-unsplash.jpg
      biography:
        style: 'text-align: justify; font-size: 0.8em;'
      avatar:
        size: large
        shape: rounded
  - block: experience
    content:
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false
  - block: collection
    content:
      title: Projects
      collection: projects
      count: 4
    design:
      view: card
  - block: skills
    content:
      title: Core Skills
      username: me
  - block: awards
    content:
      title: Certifications
      username: me
---
