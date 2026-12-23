# AiQueueMessagesRequest

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **queueId** | **String** | The `queueId` of the running round's request: `send-with-stream`, `approve-tool-call` or `deny-tool-call`. | [required] [pattern: `/^[A-Za-z0-9_-]{1,64}$/`] |
| **messages** | [**List**](ai-queue-messages-request-messages-item.md) | The messages queued since the round's request left, oldest first. Each is a user message with text or an attachment, at most 5 file and 5 image parts. | [required] |
