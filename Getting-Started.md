For development, you will need some sort of local development environment. Personally, I recommend [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV) but any LAMP/LEMP stack will suffice.

After you have your environment provisioned, clone this repo into your `/wp-content/themes/` directory.

If you're on OSX, you can use [CodeKit](https://incident57.com/codekit/) as a build tool for `SCSS` and `JS` minification/concatenation. If you aren't using CodeKit, be sure to **omit your build dependencies** in commits.

All `SCSS` should compile to `style.css` in the themes root directory so functions like `get_stylesheet_uri()` still work as expected in WordPress.