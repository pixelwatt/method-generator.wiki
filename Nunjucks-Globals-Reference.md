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