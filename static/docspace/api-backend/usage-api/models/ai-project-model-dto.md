# AiProjectModelDto
The AI model selected for an AI agent's chat.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **profileId** | **UUID** (uuid) | ID of the AI model profile selected for the agent, as listed by `GET api/2.0/ai/profiles/list`. Null when no model has been selected for the agent, or the selected profile no longer exists. | [optional] [example: `0198c3f4-6a2e-7c41-9b8d-2f5e7a1c3d90`] [nullable] |
