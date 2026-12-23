# FormGalleryDto
Where the ready-made form templates are served from, for browsing them and for submitting new ones.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **path** | **String** | Not used: the portal creates a file from a gallery template by the file address the catalog gives, not  through a listing API under `domain`. It is empty unless the configuration still sets it, and is relayed as is. | [required] [example: `/forms/templates`] [nullable] |
| **domain** | **String** | The address of the gallery's catalog page, a service of the vendor rather than part of the portal. Every  field of this object is empty on an installation that configures no gallery, and a client should then not  offer the gallery at all. | [required] [example: `https://forms.example.com`] [nullable] |
| **ext** | **String** | The file extension the configuration names for the gallery, relayed as is; the portal does not use it. | [required] [example: `.docxf`] [nullable] |
| **uploadPath** | **String** | The path used for submitting a form of one's own to the gallery, the counterpart of `path` for the upload  side. The four `upload` fields are empty when the installation allows browsing but not submitting. | [required] [example: `/forms/upload`] [nullable] |
| **uploadDomain** | **String** | The address the submission is sent to, which may differ from `domain`. | [required] [example: `https://upload.forms.example.com`] [nullable] |
| **uploadExt** | **String** | The file extension a submitted form has to carry. | [required] [example: `.docxf`] [nullable] |
| **uploadDashboard** | **String** | The page a person is sent to in order to follow up on a submission, joined to `uploadDomain` the same way  as `uploadPath`. | [required] [example: `/dashboard/forms`] [nullable] |
