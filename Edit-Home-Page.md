`index.html` is the file used for compiling home page

## Header Image

Modify `header_title` block in the front matter to change the header image

```
header_title: Commensal Real-time ASKAP Fast Transients Survey # main title in the header image
excerpt: Exploring the transient radio sky in millisecond timescale # sub title in the header image
header:
    overlay_image: "assets/images/home/ASKAP_night_cut.jpg" # path to the header image
    caption: "Antennas of CSIRO's Australian SKA Pathfinder (ASKAP) radio telescope. Credit: CSIRO/Alex Cherney" # credit information
    show_overlay_excerpt: true # whether show caption on the image
```

## Feature Rows

`feature_row` is the utility in minimal mistake to show image, caption, and link button in a more elegant way.

Put a list of figures in the front matter, and then include the feature in the content
```
feature_home: # name of the image list (used when including them)
  - image_path: assets/images/home/ASKAP_square.jpg # path to the image
    image_caption: "Credit: CSIRO" # caption on the image (usually used for credit etc.)
    url: "/science#askap" # url for the button
    excerpt: "CSIRO's Australian Square Kilometre Array Pathfinder (ASKAP) telescope" # caption not on the image (usually with larger text)
    btn_label: "Read More >> " # text displayed on the button
    btn_class: "btn--primary" # class of the button in css
```
By default, three images will be put in one row, with caption and button below the image. If you want to put the image on the left/right,
use `type` argument when including feature rows.

```{% include feature_row id="<your feature row name, in this case, `feature_home`> type="left/right/etc." %}"```

If you want to add more features, you can add content with normal html. To add user defined css, please modify `main.scss` file under `assets/css` folder.