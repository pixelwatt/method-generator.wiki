**Please note: this page is currently out of date. Check back soon for an updated reference.**

Below is an overview of options contained within `njk/templates/_globals-defaults.html`

***
## Theme Information
Variables in this section are primarily used to generate the contents of the theme's style.css file.
* **theme_name** _(string)_  
The formatted name of the theme. This is the name that will appear in the WordPress admin. _(default: "Method")_
* **theme_name** _(url)_  
The URL, if available, that users should visit for information about this theme. _(default: "https://github.com/pixelwatt/method")_
* **theme_description** _(string)_  
A description of the theme to show in the WordPress admin. _(default: "A barebones foundation for custom theme development.")_
* **theme_version** _(string)_  
The version of the theme. This value is written to style.css, package.json, and some script/style enqueues in functions.php. _(defaults to the version number of the most recent Method tag)_
* **theme_author** _(string)_  
The name of the theme author. _(default: "Rob Clark")_
* **theme_author_uri** _(url)_  
The url, if available, for the author's website. _(default: "https://robclark.io/")_
* **theme_tags** _(string)_  
Tags, separated by commas, that describe the theme. These will be displayed in the WordPress admin. _(default: "cmb2, bootstrap")_
* **github_theme_uri** _(url or boolean)_  
If you would like to deliver updates for this theme via the GitHub Updater plugin, provide it's GitHub URL. Otherwise, set to false. For more information about GitHub Updater, visit https://github.com/afragen/github-updater. _(default: false)_

***
## Theme Support
Variables in this section are used to declare support for various WordPress features.
* **theme_support_html5** _(boolean)_  
Whether or not this theme supports HTML5 markup. If set to true, HTML5 markup will be used for built-in search forms, comment forms, comment lists, galleries, captions, script tags, and style tags. _(default: true)_
* **theme_support_titletag** _(boolean)_  
Whether or not this theme supports a WordPress-generated title tag. _(default: true)_
* **theme_support_thumbnails** _(boolean)_  
Whether or not this theme supports featured images. _(default: true)_

***
## Nav Menus
In this section, set up navigation menu locations available for targeting in the built-in menu editor.
* **nav_menus** _(array)_  
An array of nav menu locations and labels. _(default: `[{ label: "Primary", location: "primary" }]`)_

***
## Custom Image Sizes
In this section, register custom image sizes that will be generated on upload.
* **image_sizes** _(array)_  
An array of custom image sizes names, widths, heights, and cropping options. _(default: `[{ name: "header_bg", width: 1400, height: 600, cropped: true }]`)_

***
## Required Plugins
In this section, choose which plugins will be set as required plugins via TGM Plugin Activation.
* **require_cmb2** _(boolean)_  
Whether or not to set CMB2 as a required plugin. Method is built around a CMB2 workflow, and is required if you wish to use Method's Theme Options page, so it is recommended. _(default: true)_
* **require_classic_editor** _(boolean)_  
Whether or not to set the Classic Editor plugin as a required plugin (will disable Gutenberg). _(default: false)_
* **require_classic_editor** _(boolean)_  
Whether or not to set the GitHub Updater plugin as a required plugin (useful if using plugins from GitHub or planning on using GitHub for shipping theme updates). _(default: false)_
* **require_cmb2_roadway_segments** _(boolean)_  
Whether or not to set the CMB2 Roadway Segments plugin as a required plugin (adds a Google Maps field-type to CMB2). _(default: false)_

***
## Code
Variables in this section are primarily used to write function names and the correct text domains to functions.php.
* **code_textdomain** _(string)_  
The text domain to use across functions.php. _(default: "method")_
* **code_prefix** _(string)_  
The prefix to use for all of the theme's functions. Generally the textdomain with an underscore added. _(default: "method\_")_
* **code_layoutclass** _(string)_  
The name of the theme's frontend layout class. This will be written to functions.php and all applicable template files. _(default: "MethodLayout")_

***
## Other
Variables in this section deal with third-party libraries.
* **jquery_version** _(string)_  
The version of jQuery to load from Google's CDN (minified). _(default: "3.5.1")_
* **googlefonts_css_url** _(url)_  
The URL to a stylesheet provided by Google Fonts. If set, the stylesheet will be enqueued with a null version number to prevent a broken URL. _(default: "")_
* **fontawesome_kit_url** _(url)_  
The URL to a JS kit created and hosted on FontAwesome _(default: "")_