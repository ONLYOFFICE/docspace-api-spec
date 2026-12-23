# AiSummaryModelDto
The chat model chosen for an AI project.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **profileId** | **UUID** (uuid) | ID of the AI profile of the model, the one `GET api/2.0/files/rooms/{id}/model` reports for the project. | [optional] [example: `0198b6a2-6c1e-7f3a-9d42-5e8c1b7a2f10`] |
| **name** | **String** | The display name of the model. Null when the list of available models could not be read, because of an error  or no answer within the wait; the profile ID is reported all the same. | [optional] [example: `GPT-4.1`] [nullable] |
