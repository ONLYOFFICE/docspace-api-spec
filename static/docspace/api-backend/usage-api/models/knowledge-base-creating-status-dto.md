# KnowledgeBaseCreatingStatusDto
The progress of the job that makes a knowledge base from a room.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **id** | **String** | The ID of the job. Pass it as `id` to `GET api/2.0/files/rooms/knowledgebase/status` to read this job only. | [required] [example: `3f2a9c1e5b7d4e8fa0c6b1d2e3f4a5b6`] [nullable] |
| **sourceRoomId** | **Integer** (int32) | The ID of the room the job takes the files from. | [required] [example: `1234`] |
| **roomId** | **Integer** (int32) | The ID of the knowledge base the job creates, or -1 when there is no such room. | [required] [example: `456`] |
| **progress** | **Double** (double) | How far the job has got, in percent. It grows with every file handled and reaches 100 only after a  successful job. | [required] [example: `75.5`] |
| **error** | **String** | Why the job failed or stopped, as a text you can show to the user. Null while the job runs and after a  successful one. | [optional] [example: `No file of the room could be copied into the knowledge base`] [nullable] |
| **isCompleted** | **Boolean** | Whether the job has ended. True after a success and after a failure alike, so `error` tells the two apart. | [required] [example: `false`] |
| **copiedCount** | **Integer** (int32) | The number of files copied into the knowledge base so far. | [required] [example: `42`] |
| **skippedCount** | **Integer** (int32) | The number of files of the room left out so far: those a knowledge base does not accept, those the caller  may not copy, and those whose copy failed. | [required] [example: `6`] |
