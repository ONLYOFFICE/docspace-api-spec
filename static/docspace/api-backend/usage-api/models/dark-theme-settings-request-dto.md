# DarkThemeSettingsRequestDto
The theme settings request parameters.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **theme** | [**DarkThemeSettingsType**](dark-theme-settings-type.md) | The portal theme settings type. | [required] [enum: `Base`, `Dark`, `System`] |
| **pluginTheme** | **String** | The plugin theme to draw over `theme`, as the web client writes it: the plugin name and the key of one of its  themes joined by a colon. | [optional] [example: `sepia-theme:sepia`] [minLength: 0] [maxLength: 255] [nullable] |
