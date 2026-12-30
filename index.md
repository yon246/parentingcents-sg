---
layout: splash
title: "ParentingCents SG"
header:
  overlay_color: "#1b4332"
  actions:
    - label: "Explore Guides"
      url: "/categories/"
excerpt: "Practical money guides, government grant breakdowns, and honest parent insights for raising kids in Singapore."
feature_row:
  - title: "Grants & Reliefs"
    excerpt: "CDA optimisation, Child LifeSG Credits, and working parent tax reliefs explained simply."
    url: "/categories/#grants-and-reliefs"
    btn_label: "Read Guides"
    btn_class: "btn--primary"
  - title: "Preschool & Childcare"
    excerpt: "Real fee comparisons across infant care, anchor operators, and private preschools."
    url: "/categories/#preschool-and-childcare"
    btn_label: "Compare Costs"
    btn_class: "btn--primary"
  - title: "Lobangs & JB Runs"
    excerpt: "Honest SG vs. JB price comparisons on diapers, milk powder, and family essentials."
    url: "/categories/#lobangs-and-jb-runs"
    btn_label: "See Lobangs"
    btn_class: "btn--primary"
    - title: "Insurance Test"
    excerpt: "Shield plans, hospitalisation coverage, and endowment tips for kids."
    url: "/categories/#insurance-and-savings"
    btn_label: "Learn More"
    btn_class: "btn--primary"
---

{% include feature_row %}

## Latest Guides

{% for post in site.posts limit:5 %}
* **[{{ post.title }}]({{ post.url | relative_url }})** — *{{ post.date | date: "%b %-d, %Y" }}*
{% endfor %}
