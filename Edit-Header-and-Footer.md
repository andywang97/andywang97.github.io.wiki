Header and footer for all pages are the same. To modify the header and the footer, you can either edit `masthead.html` and `footer.html` template in the `_includes` folder, or edit `single.html` layout in the `_layouts` folder.

## Header

### Site Logo
Modify `logo` variable in `_config.yml` to change the logo in the top left corner

### Site Title
Modify `title` variable in `_config.yml` to change the website title next to the logo

### Navigation
Modify `navigation.yml` in the `_data` folder to add/remove navigation tabs (in the top right corner)

(note: to enable dropdown menu, you need to customize the theme, check [this issue](https://github.com/mmistakes/minimal-mistakes/issues/1301) for more details)

## Footer

Modify `footer.html` under `_includes` folder, or `custom.html` under `_includes/footer` folder to change footer.