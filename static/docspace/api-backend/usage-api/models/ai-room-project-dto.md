# AiRoomProjectDto
An AI agent that uses a knowledge base or a skill set as a source.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **id** | **Integer** (int32) | ID of the agent, the `id` that the AI agent calls take, such as `GET api/2.0/files/rooms/{id}/sources`. | [required] [example: `17040`] |
| **title** | **String** | Agent title. | [required] [example: `Website relaunch`] [nullable] |
| **logo** | [**LogoDto**](logo-dto.md) | The addresses of the agent logo in four sizes, together with the colour and the built-in cover that are  drawn when no logo was uploaded. An agent without a logo answers with four empty addresses rather than with  null. | [optional] |
