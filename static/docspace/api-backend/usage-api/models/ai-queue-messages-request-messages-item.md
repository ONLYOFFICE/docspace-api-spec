# AiQueueMessagesRequest.messages item

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **id** | **String** | The client id of the message: a message is taken once per id, and its `user-message-stored` event carries it as `clientMessageId`. | [required] [pattern: `/^[A-Za-z0-9_-]{1,64}$/`] |
| **content** | **oas_any_type_not_mapped** |  | [required] [nullable] |
