# CreateFileRequest
The parameters of a file that the portal creates from a template or a blank document.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **title** | **String** | The title of the new file. The extension in it decides the format, and one of a known text, spreadsheet or  presentation format is rewritten to the DOCX, XLSX or PPTX of the portal unless `enableExternalExt` says  otherwise; a title with no extension gets DOCX added. | [required] [example: `New Document.docx`] [minLength: 0] [maxLength: 165] [nullable] |
| **templateId** | [**CreateFileRequest_templateId**](create-file-request-template-id.md) |  | [optional] [example: `1`] |
| **enableExternalExt** | **Boolean** | Whether the extension of the title is kept as it is: `true` stores the title verbatim, `false` rewrites a  known foreign format to the format the portal edits itself. | [optional] [example: `false`] |
| **formUrl** | **String** | The absolute address of a template file of the template gallery of the installation. It comes from the  gallery's catalog, which names it when a template is picked there. | [optional] [example: `https://static-oforms.onlyoffice.com/files/en/pdf/83312.pdf?v=4.pdf`] [minLength: 0] [maxLength: 2048] [nullable] |
| **formId** | **Integer** (int32) | Not used: the id of a template of the template gallery, which older versions took. A value other than 0  returns 400; send the address of the template file in `formUrl` instead. | [optional] [example: `0`] |
