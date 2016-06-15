### Requirements

* [Poedit](https://poedit.net/) or other PO/POT editor.
  * _This is likely to be in your distribution's repositories._
* GitHub account and a fork of this repository.

---------
### Template Files
Inside the `locales` folder, there are POT files containing the translation templates:

* `polychromatic-controller.pot` = Main Controller Application
* `polychromatic-tray-applet` = Tray Applet

-----------
## Using Poedit
Opening the desired pot file in Poedit. Click the **Create New Translation** button.

![screenshot at 2016-06-15 21-28-41](https://cloud.githubusercontent.com/assets/13032135/16097011/793c2aee-3343-11e6-93f1-fc261bf5a45b.png)

Choose your desired language for translating.

![screenshot at 2016-06-15 21-28-51](https://cloud.githubusercontent.com/assets/13032135/16097015/803ff636-3343-11e6-8d00-f98cea5f1fa9.png)

Start translating!

![screenshot at 2016-06-15 21-54-43](https://cloud.githubusercontent.com/assets/13032135/16097074/cca22044-3343-11e6-9bb1-bdf571a32c30.png)

----------------
### Saving
**This is the most important part.** PO files must be saved in this structure:

* locale/**`<locale code>`**/LC_MESSAGES/**`<name of POT file>`**

For example:

* locale/**en_GB**/LC_MESSAGES/**polychromatic-controller.po**
* locale/**en_GB**/LC_MESSAGES/**polychromatic-tray-applet.po**

This folder structure will need to be created if it doesn't exist.

Poedit also compiles **`mo`** files which are used by the application.

When you're happy with your translation, commit and push your changes to your fork, then [send a pull request](https://github.com/lah7/polychromatic/pulls).

---------------
### Updating Translations
When new or old strings come and go, the PO file will need to be updated. This can be done from the **Catalogue** → **Update from POT file...** menu.

![screenshot at 2016-06-15 22-02-51](https://cloud.githubusercontent.com/assets/13032135/16097285/ff551be4-3344-11e6-89ac-8b18bd385717.png)

If the templates are outdated, run `scripts/generate-pots.sh` first.
