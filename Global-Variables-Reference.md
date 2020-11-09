# Nunjucks Globals Reference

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
If you would like to deliver updates for this theme via the GitHub Updater plugin, provide it's GitHub URL. Otherwise, set to false. _(default: false)_