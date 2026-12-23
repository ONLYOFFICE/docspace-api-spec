# CreateKnowledgeBaseFromRoomRequest
The parameters of a knowledge base made from a room.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **title** | **String** | The name of the knowledge base to create. The title of the source room is not reused, so pass it here to keep  it; a blank value is rejected. | [required] [example: `Contracts`] [minLength: 0] [maxLength: 170] [nullable] |
| **confirmProtected** | **Boolean** | Confirms that the knowledge base may be made from a room that protects its content, as `protected` of  `GET api/2.0/files/rooms/{id}/knowledgebase/summary` shows. True starts the job for such a room; false or no  value makes the call refuse it. The value is ignored for a room that is not protected. | [optional] [example: `false`] |
