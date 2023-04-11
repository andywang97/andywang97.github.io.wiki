To add a new page, you need to create either a html file or a markdown file under `_pages` directory. To use the theme, make sure you include a front matter (enclosed by three dashes) at the very beginning

```
---
layout: single # recommend to use single, but you can use a different layout in `_layout` folder
classes: wide  # make sure classes variable is `wide` so that there is no huge white space on the right side
permalink: /news # relative link of the page (relative to the home page)

author_profile: false # make sure turn this off

# if you want to add table of content in the page, add the following toc content in your front matter
toc: true # turn table of content on
toc_label: "Science" # title of the toc
toc_icon: "cog" # icon near the label
toc_sticky: false # whether toc will move when you scroll up and down
---
```

You can add more content below the front matter. You can use markdown or html to add content, or use liquid to save your time copy and paste similar codes again and again...