# KnowledgeBaseSourceSummaryDto
What a knowledge base made from a room would take from it and what it would leave out.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **eligibleCount** | **Integer** (int32) | The number of files the knowledge base would take, at any depth of the room. Zero with `complete` true means  that the knowledge base cannot be made from this room. | [required] [example: `42`] |
| **eligibleSize** | **Long** (int64) | The total size of the files the knowledge base would take, in bytes. | [required] [example: `10485760`] |
| **skipped** | [**KnowledgeBaseSkippedFilesDto**](knowledge-base-skipped-files-dto.md) | The files the knowledge base would leave out, counted by the reason. A file with several reasons is counted  once. | [required] |
| **protected** | **Boolean** | Whether the room protects its content with a watermark, a download restriction or the Virtual Data Room type.  The knowledge base keeps none of them, so `POST api/2.0/files/rooms/{id}/knowledgebase` asks for  `confirmProtected` when this is true. | [required] [example: `false`] |
| **files** | [**List**](knowledge-base-source-file-dto.md) | The counted files, at any depth of the room, each with the decision for it. It holds at most 1000 of them, those  with the lowest IDs. | [required] [example: `[{id=10245, title=Annual report 2025.pdf, reason=None}, {id=10246, title=Site plan.png, reason=UnsupportedFormat}]`] [nullable] |
| **complete** | **Boolean** | Whether the counts cover every file of the room. False when the call stopped before the last file. | [required] [example: `true`] |
