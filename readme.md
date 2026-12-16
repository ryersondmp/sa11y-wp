# Sa11y on WordPress
This is the development environment for [Sa11y](https://github.com/ryersondmp/sa11y).

## How to report bugs
Report bugs by creating a new issue. If you do not have a GitHub account, please submit your issue using this [Google Form.](https://forms.gle/sjzK9XykETaoqZv99)

## Updating the WordPress plugin
- Run `wp i18n make-pot . languages/sa11y-i18n.pot --domain=sa11y-i18n` to update the pot file.
- Run `./get.sh` to update `/assets/src/` with the latest Sa11y assets from the main repository.

## Authors
Created and maintained by [Adam Chaboryk](https://github.com/adamchaboryk).

**Contact:** [adam.chaboryk@torontomu.ca](mailto:adam.chaboryk@torontomu.ca)

## Changelog

### 1.3.0
* Upgrade to Sa11y 5.2.2

### 1.2.9
* Upgrade to Sa11y 5.0.9

### 1.2.8
* Upgrade to Sa11y 5.0.5

### 1.2.7
* Upgrade to Sa11y 4.4.0

### 1.2.6
* Upgrade to Sa11y 4.3.2

### 1.2.5
* Upgrade to Sa11y 4.3.1

### 1.2.4
* Upgrade to Sa11y 4.2.1

### 1.2.3
* Provided a default configuration for PressBooks to make setup more turnkey.
* Upgrade to Sa11y 4.1.8

### 1.2.2
* Upgrade to Sa11y 4.1.6

### 1.2.1
* Update plugin short description.

### 1.2.0
* Upgrade to Sa11y 4.1.1
* Simplified admin settings page. Removal of "Panel Position" option and embedded content sources.
* Content authors can now change the panel position through Sa11y's settings panel.
* Enhanced "Extra Props" section. Admins can customize or turn off any check programatically via props.
* New experimental setting! Show "Edit" links in Images panel: Enabling this option adds an "Edit" link to each image in the Images panel if it's uploaded to the Media Library, allowing content authors to quickly add alt text.

### 1.1.9
* Fixed a bug affecting WordPress versions 6.6 and earlier.

### 1.1.8
* Upgrade to Sa11y 4!
* New: Improved contrast checking tools, simplified settings panel, new content checks, and more!
* Check out the [latest release notes for Sa11y 4.](https://github.com/ryersondmp/sa11y/releases/tag/4.0.0)

### 1.1.7
* Upgrade to Sa11y 3.2.1
* New: The Images tab makes it easy to review all images and their corresponding alt text within a page for accuracy and quality.
* Check out the [latest release notes for Sa11y.](https://github.com/ryersondmp/sa11y/releases)

### 1.1.6
* Upgrade to Sa11y 3.0.8
* Minor bug fixes.
* Check out the [latest release notes for Sa11y.](https://github.com/ryersondmp/sa11y/releases)

### 1.1.5
* Upgrade to Sa11y 3.0.6
* Added new Export Results prop (default off)
* New machine translations: Bulgarian, Hungarian, Korean, Slovak
* Check out the [latest release notes for Sa11y.](https://github.com/ryersondmp/sa11y/releases)

### 1.1.4
* Upgrade to Sa11y 3.0.6
* Added new Export Results prop.
* New machine translations: Bulgarian, Hungarian, Korean, Slovak
* Check out the [latest release notes for Sa11y.](https://github.com/ryersondmp/sa11y/releases)

### 1.1.3
* Upgrade to Sa11y 3.0.3
* Added Spanish and several machine translations.
* New ruleset to flag non-descript DOI (digital object identifier) links.
* Check out the [latest release notes for Sa11y 3.0.3!](https://github.com/ryersondmp/sa11y/releases/tag/3.0.3)

### 1.1.2
* Bug fixes.

### 1.1.1
* Upgrade to Sa11y 3!
* Content editors now have the ability to temporarily dismiss warnings, preview pages with various colour filters, and new admin settings.
* German translation added.
* Multisite support added. Multisite admins can create global exclusions and provide custom defaults.
* Check out the [latest release notes for Sa11y 3.0!](https://github.com/ryersondmp/sa11y/releases/tag/3.0.0)

### 1.1.0
* Improved Page Outline panel.
* Various bug fixes.
* Upgrade to Sa11y 2.3.5
* View [latest release notes for Sa11y](https://github.com/ryersondmp/sa11y/releases/)

### 1.0.9
* List of headings in the Page Outline panel are now clickable.
* Swedish translation added.
* View [full release notes for Sa11y 2.3.3.](https://github.com/ryersondmp/sa11y/releases/tag/2.3.3)
* Fixed undefined variable `$allowed_html`

### 1.0.8
* Tested with WordPress 6.0
* Upgrade to Sa11y 2.2.4
* Refactoring. Sa11y's main panel is created after the page has fully loaded to avoid conflicting JavaScript.

### 1.0.7
* Upgrade to Sa11y 2.2.3
* Sa11y's main panel is now 33% smaller.
* Added skip to previous issue shortcut: `alt + w` or `alt + <`

### 1.0.6
* Upgrade to Sa11y 2.2.2
* Added Polish, Ukrainian, and French (Canadian) translations. This does not include the "Advanced Settings" page at this time. The language will automatically change based on the page language.
* Name change: Ryerson University is now Toronto Metropolitan University!

### 1.0.5
* Minor fixes.

### 1.0.4
* Upgrade to Sa11y 2.1.9

### 1.0.3
* Upgrade to Sa11y 2.1.8

### 1.0.2
* Configured Sa11y's `doNotRun` prop.

### 1.0.1
* Bug fix.

### 1.0.0
* Initial release