Preferences can be changed within the controller program by clicking ![Preferences](https://cloud.githubusercontent.com/assets/13032135/16785685/486a1bc0-4887-11e6-9f61-41d551eac443.png)

Below is a reference of the format used by the controller and tray applet.

-----------
#### preferences.json

Group | Item | Type | Default | Description
--- | --- | --- | --- | ---
**editor** | config_version | integer |   | Version of the configuration file.
 | live_switch | boolean | true | Activate profiles as soon as they are selected.
 | live_preview | boolean | true | Show profiles on keyboard while editing.
 | activate_on_save | boolean | true | Send profile to keyboard as soon as it is saved.
**tray_applet** | icon_type | string | system | "system", "logo" or "custom".
 | icon_path | string |  | ID or pathname for a custom applet icon.
**startup** | enabled | boolean | disabled | Automatically set preferences when tray applet starts?
 | start_effect | string | | Automatically set effect to X. ( 'spectrum', 'reactive', etc] or 'disabled' for no change.
 | start_profile | string |  | Automatically set to profile X. ('start_effect' must be set to 'profile')
 | start_brightness | integer |  | Automatically set brightness to X. Set to '0' for no change.
 | start_macro | boolean  |  | Automatically activate macro keys.
**primary_colors** | red  | integer | 0 | Default primary RED colour.
 | green | integer | 255 | Default primary GREEN colour.
 | blue | integer | 0 | Default primary BLUE colour.
**secondary_colors** | red | integer | 255 | Default secondary RED colour.
 | green | integer | 0 | Default secondary GREEN colour.
 | blue | integer | 0 | Default secondary BLUE colour.
