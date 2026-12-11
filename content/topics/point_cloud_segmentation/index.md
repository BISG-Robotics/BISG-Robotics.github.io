---
title: Point Cloud Segmentation

event: "" #Wowchemy Conference
event_url: "" # https://example.org

location: University of Oulu
address:
  street: University of Oulu
  city: Oulu
  region: Oulu
  postcode: '90570'
  country: Finland

summary: "Point Cloud Segmentation"
abstract: Point cloud segmentation plays an important role in robotics.

# Talk start and end times.
#   End time can optionally be hidden by prefixing the line with `#`.
date: '2026-12-11T13:00:00Z'
date_end: '2026-12-11T15:00:00Z'
all_day: false

# Schedule page publish date (NOT talk date).
publishDate: '2026-12-11T00:00:00Z'

authors: []
tags: []

# Is this a featured talk? (true/false)
featured: false

image:
  caption: ""
  focal_point: Right

url_code: ''
url_pdf: ''
url_slides: ''
url_video: ''

# Markdown Slides (optional).
#   Associate this talk with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides:

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects:
---

<!-- Slides can be added in a few ways:

- **Create** slides using Wowchemy's [_Slides_](https://docs.hugoblox.com/managing-content/#create-slides) feature and link using `slides` parameter in the front matter of the talk file
- **Upload** an existing slide deck to `static/` and link using `url_slides` parameter in the front matter of the talk file
- **Embed** your slides (e.g. Google Slides) or presentation video on this page using [shortcodes](https://docs.hugoblox.com/writing-markdown-latex/).

Further event details, including page elements such as image galleries, can be added to the body of this page. -->

Point cloud segmentation is a core task in 3D scene understanding, which partitions unstructured sets of 3D points into semantically or geometrically consistent groups. It covers semantic segmentation, instance segmentation, and part segmentation, assigning category labels, individual object identities, or functional part labels to each point respectively. 

Driven by LiDAR and depth sensors, it underpins autonomous driving, robotics, digital mapping, and industrial inspection. Compared with regular 2D images, point clouds are unordered, sparse, noisy and unevenly sampled, creating unique difficulties for feature learning. Modern research spans projection-based, voxel-based, point-based, graph and Transformer-based models, alongside open challenges such as limited annotations, cross-domain generalization, real-time inference and robust processing of large-scale outdoor scenes

