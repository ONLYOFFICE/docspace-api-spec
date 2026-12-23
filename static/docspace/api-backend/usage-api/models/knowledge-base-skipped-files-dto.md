# KnowledgeBaseSkippedFilesDto
The files of a room that a knowledge base would leave out, by the reason.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **unsupportedFormat** | **Integer** (int32) | The number of files in a format that a knowledge base does not index. | [required] [example: `5`] |
| **tooLarge** | **Integer** (int32) | The number of files in an indexed format that are over the size limit of a knowledge base. | [required] [example: `1`] |
| **noAccess** | **Integer** (int32) | The number of files the calling account may read in a room whose files it may not copy or download. They are  counted here whatever their format and size. A file the account may not read is not counted anywhere. | [required] [example: `0`] |
