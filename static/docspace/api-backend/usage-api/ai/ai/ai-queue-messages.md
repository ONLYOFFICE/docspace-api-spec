# aiQueueMessages

> aiQueueMessages_200_response aiQueueMessages(AiQueueMessagesRequest)

`POST /api/2.0/ai/ai/queue-messages`

Queue messages for a running reply

Hands messages the user wrote while a reply runs to the round of that reply. The round is the one whose request carried the same `queueId` - `POST api/2.0/ai/ai/send-with-stream`, `approve-tool-call` or `deny-tool-call` - sent by the same user, and it takes messages from the moment the service's checks of its request have passed until its response ends. Each message is a user message like the round's own `userMessage`, with text or an attachment, and carries a client `id`: a message whose `id` the round already holds - from the `queuedMessages` of its request, from an earlier call or from an earlier message of this call - is taken once. The round stores a message where it next reads its queue: right after its user message when a send has not got past that yet, else once every tool call of an answer has its result. Its stream then yields `user-message-stored` with that `id` as `clientMessageId`, and the model answers the message in the same reply. A round that reads no more - its answer ends without a tool call, pauses for approval or is stopped - ends without storing what it took, so a message with no such event is the caller's to send again, in a later round. The answer is 409 when no round of this `queueId` and caller is open - the round's request is still being checked, the round has ended, opened no queue, or took its last message more than an hour ago - and when taking the messages would give the round more than 50 messages or more than 512 KiB of JSON from this route (the `queuedMessages` of its request not counted), in which case none of them is taken.

## Parameters

|Name | In | Type | Description | Notes |
|------------- | ------------- | ------------- | ------------- | -------------|
| **AiQueueMessagesRequest** | body | [**AiQueueMessagesRequest**](../../models/ai-queue-messages-request.md) | The `queueId` the round's request carried, and the messages queued since that request left, oldest first, each with its client `id`. | [required] |

## Example

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs groupId="api-example" queryString>
<TabItem value="curl" label="cURL">

```bash
curl -X POST "https://yourportal.onlyoffice.com/api/2.0/ai/ai/queue-messages" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "queueId": "YOUR_QUEUE_ID",
    "messages": [
      {
        "id": "YOUR_ID",
        "content": {}
      }
    ]
  }'
```

</TabItem>
<TabItem value="javascript" label="JavaScript">

```javascript
const myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");
myHeaders.append("Authorization", "Bearer YOUR_API_KEY");

const raw = JSON.stringify({
  "queueId": "YOUR_QUEUE_ID",
  "messages": [
    {
      "id": "YOUR_ID",
      "content": {}
    }
  ]
});

const requestOptions = {
  method: "POST",
  headers: myHeaders,
  body: raw,
  redirect: "follow"
};

fetch("https://yourportal.onlyoffice.com/api/2.0/ai/ai/queue-messages", requestOptions)
  .then((response) => response.text())
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using DocSpace.API.SDK.Api.AI;
using DocSpace.API.SDK.Client;
using DocSpace.API.SDK.Model;

var config = new Configuration
{
    BasePath = "https://yourportal.onlyoffice.com",
    AccessToken = "YOUR_API_KEY"
};

var api = new AIApi(config);

var body = new AiQueueMessagesRequest(
    queueId: "YOUR_QUEUE_ID",
    messages: new List<AiQueueMessagesRequestMessagesInner> { new AiQueueMessagesRequestMessagesInner(id: "YOUR_ID", content: new Dictionary<string, object>()) });

var result = await api.AiQueueMessagesAsync(aiQueueMessagesRequest: body);
Console.WriteLine(result);
```

</TabItem>
<TabItem value="go" label="Go">

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"

	docspace_api_sdk "github.com/ONLYOFFICE/docspace-api-sdk-go/v4"
)

func main() {
	cfg := docspace_api_sdk.NewConfiguration()
	cfg.Servers = docspace_api_sdk.ServerConfigurations{
		{URL: "https://yourportal.onlyoffice.com"},
	}

	client := docspace_api_sdk.NewAPIClient(cfg)
	ctx := context.WithValue(context.Background(), docspace_api_sdk.ContextAccessToken, "YOUR_API_KEY")

	body := docspace_api_sdk.NewAiQueueMessagesRequest(
		"YOUR_QUEUE_ID",
		[]docspace_api_sdk.AiQueueMessagesRequestMessagesInner{*docspace_api_sdk.NewAiQueueMessagesRequestMessagesInner("YOUR_ID", map[string]interface{}{})},
	)

	result, _, err := client.AIAIAPI.
		AiQueueMessages(ctx).
		AiQueueMessagesRequest(*body).
		Execute()
	if err != nil {
		log.Fatal(err)
	}

	out, err := json.MarshalIndent(result, "", "  ")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println(string(out))
}
```

</TabItem>
<TabItem value="python" label="Python">

```python
from docspace_api_sdk import ApiClient, Configuration
from docspace_api_sdk.api.ai.ai_api import AIApi
from docspace_api_sdk.models import (
    AiQueueMessagesRequest,
    AiQueueMessagesRequestMessagesInner,
)

configuration = Configuration(
    host="https://yourportal.onlyoffice.com",
    access_token="YOUR_API_KEY",
)

with ApiClient(configuration) as api_client:
    api = AIApi(api_client)

    body = AiQueueMessagesRequest(
        queue_id="YOUR_QUEUE_ID",
        messages=[AiQueueMessagesRequestMessagesInner(id="YOUR_ID", content={})],
    )

    result = api.ai_queue_messages(ai_queue_messages_request=body)
    print(result)
```

</TabItem>
<TabItem value="java" label="Java">

```java
import org.openapitools.client.ApiClient;
import org.openapitools.client.Configuration;
import org.openapitools.client.api.AI.AIApi;
import org.openapitools.client.auth.HttpBearerAuth;
import org.openapitools.client.model.*;

import java.util.Arrays;
import java.util.HashMap;

public class Example {
    public static void main(String[] args) throws Exception {
        ApiClient apiClient = Configuration.getDefaultApiClient();
        apiClient.setBasePath("https://yourportal.onlyoffice.com");

        HttpBearerAuth bearer = (HttpBearerAuth) apiClient.getAuthentication("bearerAuth");
        bearer.setBearerToken("YOUR_API_KEY");

        AIApi api = new AIApi(apiClient);

        AiQueueMessagesRequest body = new AiQueueMessagesRequest()
                .queueId("YOUR_QUEUE_ID")
                .messages(Arrays.asList(new AiQueueMessagesRequestMessagesInner().id("YOUR_ID").content(new HashMap<>())));

        AiQueueMessages200Response result = api.aiQueueMessages(body);
        System.out.println(result);
    }
}
```

</TabItem>
<TabItem value="kotlin" label="Kotlin">

```kotlin
import onlyoffice.docspace.api.sdk.apis.AI.AIAIApi
import onlyoffice.docspace.api.sdk.infrastructure.ApiClient
import onlyoffice.docspace.api.sdk.models.AiQueueMessagesRequest
import onlyoffice.docspace.api.sdk.models.AiQueueMessagesRequestMessagesInner

import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val apiClient = ApiClient(
        baseUrl = "https://yourportal.onlyoffice.com",
        authName = "bearerAuth",
        bearerToken = "YOUR_API_KEY"
    )

    val api = apiClient.createService(AIAIApi::class.java)

    val body = AiQueueMessagesRequest(
        queueId = "YOUR_QUEUE_ID",
        messages = listOf(AiQueueMessagesRequestMessagesInner(id = "YOUR_ID", content = emptyMap<String, Any>()))
    )

    val response = api.aiQueueMessages(aiQueueMessagesRequest = body)
    println(response.body())
}
```

</TabItem>
<TabItem value="php" label="PHP">

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use OpenAPI\Client\Api\AI\AIApi;
use OpenAPI\Client\Configuration;
use OpenAPI\Client\Model\AiQueueMessagesRequest;
use OpenAPI\Client\Model\AiQueueMessagesRequestMessagesInner;

$config = Configuration::getDefaultConfiguration();
$config->setHost("https://yourportal.onlyoffice.com");
$config->setAccessToken("YOUR_API_KEY");

$api = new AIApi(null, $config);

$body = (new AiQueueMessagesRequest())
    ->setQueueId("YOUR_QUEUE_ID")
    ->setMessages([(new AiQueueMessagesRequestMessagesInner())->setId("YOUR_ID")->setContent(new stdClass())]);

$result = $api->aiQueueMessages(ai_queue_messages_request: $body);
print_r($result);
```

</TabItem>
<TabItem value="ruby" label="Ruby">

```ruby
require 'docspace-api-sdk'

DocspaceApiSdk.configure do |config|
  config.scheme = 'https'
  config.host = 'yourportal.onlyoffice.com'
  config.access_token = 'YOUR_API_KEY'
end

api = DocspaceApiSdk::AI::AIApi.new

body = DocspaceApiSdk::AiQueueMessagesRequest.new(
  queue_id: 'YOUR_QUEUE_ID',
  messages: [DocspaceApiSdk::AiQueueMessagesRequestMessagesInner.new(id: 'YOUR_ID', content: {})]
)

result = api.ai_queue_messages(body)
p result
```

</TabItem>
<TabItem value="swift" label="Swift">

```swift
import OpenAPIClient

let config = OpenAPIClientAPIConfiguration(
    basePath: "https://yourportal.onlyoffice.com",
    customHeaders: ["Authorization": "Bearer YOUR_API_KEY"]
)

let body = AiQueueMessagesRequest(
    queueId: "YOUR_QUEUE_ID",
    messages: [AiQueueMessagesRequestMessagesInner(id: "YOUR_ID", content: [:])]
)

let result = try await AIApi.aiQueueMessages(
    aiQueueMessagesRequest: body,
    apiConfiguration: config
)
print(result)
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import {
    AIApi,
    AiQueueMessagesRequest,
    Configuration,
} from "@onlyoffice/docspace-api-sdk";

async function main() {
    const config = new Configuration({
        basePath: "https://yourportal.onlyoffice.com",
        accessToken: "YOUR_API_KEY",
    });

    const api = new AIApi(config);

    const body: AiQueueMessagesRequest = {
        queueId: "YOUR_QUEUE_ID",
        messages: [{ id: "YOUR_ID", content: {} }],
    };

    const response = await api.aiQueueMessages({ aiQueueMessagesRequest: body });
    console.log(response.data);
}

main();
```

</TabItem>
</Tabs>

## Responses

| Status code | Description | Type | Response headers |
|------------- | ------------- | ------------- | -------------|
| **200** | The round took the messages. It stores each one where it next reads its queue, and none if its answer ends without a tool call, pauses for approval or is stopped before that. | [**aiQueueMessages_200_response**](../../models/ai-queue-messages-200-response.md) | - |
| **400** | The body is not an object, `queueId` is missing or not a string of 1 to 64 letters, digits, `-` or `_`, `messages` is not a non-empty array of at most 20 messages, or a message has no `id` of that form, carries neither text nor an attachment, or carries more attachments than the limit allows. A body that is not valid JSON is refused with 400 as well. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |
| **401** | Missing `asc_auth_key` cookie or `Authorization` header. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |
| **403** | AI is disabled for this portal, or the caller is a guest. Relayed from the DocSpace AI service. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |
| **409** | No round of this `queueId` and caller is open: its request is still being checked, it has ended, it opened no queue (an OpenAI-framed round, for instance), or its queue ran out an hour after it opened or last took a message. Or taking the messages would give the round more than 50 messages or more than 512 KiB from this route; none of them is taken then. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |
| **413** | The request body is larger than 100 KB, the JSON parser's limit on this route. | **String** | - |
| **500** | Unhandled failure. The reason is logged server-side and never echoed back. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |
| **502** | The DocSpace AI service answered the access check with a body this service cannot read. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |
| **503** | The DocSpace AI service is unavailable; its status is relayed as it came. | [**AiErrorResponse**](../../models/ai-error-response.md) | - |

## Return type

[**aiQueueMessages_200_response**](../../models/ai-queue-messages-200-response.md)

## Authorization

[cookieAuth](../ai.md#cookieauth), [bearerAuth](../ai.md#bearerauth)

## HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, text/plain
