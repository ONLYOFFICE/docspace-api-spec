# DarkThemeSettingsDto
The interface theme the calling account has chosen.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **theme** | [**DarkThemeSettingsType**](dark-theme-settings-type.md) | The theme type. | [optional] [enum: `Base`, `Dark`, `System`] |
| **pluginTheme** | **String** | The plugin theme drawn over `theme`, as the web client writes it: the plugin name and the key of one of its  themes joined by a colon. Null when the account uses `theme` alone. | [optional] [example: `sepia-theme:sepia`] [nullable] |
| **lastModified** | **Date** (date-time) | The last modified date. | [optional] [example: `2020-01-15T00:00:00Z`] |
