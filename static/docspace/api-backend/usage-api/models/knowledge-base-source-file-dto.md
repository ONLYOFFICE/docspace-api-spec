# KnowledgeBaseSourceFileDto
A file of the source room and whether a knowledge base made from the room would take it.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **id** | **Integer** (int32) | The ID of the file in the room. | [required] [example: `10245`] |
| **title** | **String** | The title of the file, with its extension. | [required] [example: `Annual report 2025.pdf`] [nullable] |
| **reason** | [**KnowledgeBaseSkipReason**](knowledge-base-skip-reason.md) | `None` when the knowledge base would take the file; otherwise the one reason it would leave the file out,  the first that applies in this order: `NoAccess` (the calling account may read it but may not copy or download  files of the room), `UnsupportedFormat` (a knowledge base does not index the format), `TooLarge` (over the size  limit of a knowledge base). | [required] [enum: `0`, `1`, `2`, `3`] |
