# createKnowledgeBaseFromRoom

> KnowledgeBaseCreatingStatusWrapper createKnowledgeBaseFromRoom(id, CreateKnowledgeBaseFromRoomRequest)

`POST /api/2.0/files/rooms/{id}/knowledgebase`

Create knowledge base from a room

Starts a job that makes a knowledge base from a room and returns the progress record of the job.  Requires `security.CreateKnowledgeBase` of the room to be true for the caller. Other callers get 403.  The call queues work. The knowledge base does not exist yet when the response arrives.  Pass `id` of the answer to `GET api/2.0/files/rooms/knowledgebase/status` and repeat it until `isCompleted` is true.  A non-null `error` means that the job failed or stopped. A failed job deletes its copies and the knowledge base.  It keeps the knowledge base if it holds a folder or a file the job did not copy.  The job fails if the room has no eligible file when it runs. It then creates no knowledge base.  The job copies the current version of every eligible file into the root of the knowledge base.  Folders are not kept. A copy whose name is taken gets a free name.  The source room is not changed. Its members, links, tags, logo, and settings are not carried over.  The job skips a file that it cannot copy and counts it in `skippedCount`.  Each copied file is queued for indexing.  Each call starts a new job, even while other jobs of yours are queued or running.  The job checks the AI agent limit again when it creates the knowledge base. Past the limit, it ends with an `error`.  The call returns 400 if the body cannot be read, or if `title` is missing, blank or too long.  It also returns 400 for a protected room without `confirmProtected`.  Call `GET api/2.0/files/rooms/{id}/knowledgebase/summary` first to see whether the room is protected and has eligible files.  It returns 402 if the portal reached the AI agent limit of its plan.  It also returns 402 if the tariff of the portal is restricted.  It also returns 403 if AI features are turned off on the portal.  If no room has this id, the call returns 404.  Raises the `knowledgeBase.created` webhook once the queued job creates the knowledge base. Raises the `file.copied` webhook for each file the queued job copies. Raises the `file.deleted` webhook for each copy a failed job deletes from a knowledge base it keeps. Raises the `knowledgeBase.deleted` webhook when a failed job deletes the knowledge base it created.

## Parameters

|Name | In | Type | Description | Notes |
|------------- | ------------- | ------------- | ------------- | -------------|
| **id** | path | **Integer** (int32) | ID of the room to take the files from, as `GET api/2.0/files/rooms` lists it. | [required] [example: `1234`] |
| **CreateKnowledgeBaseFromRoomRequest** | body | [**CreateKnowledgeBaseFromRoomRequest**](../../models/create-knowledge-base-from-room-request.md) | The parameters of the knowledge base. | [required] |

## Example

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs groupId="api-example" queryString>
<TabItem value="curl" label="cURL">

```bash
curl -X POST "https://yourportal.onlyoffice.com/api/2.0/files/rooms/1234/knowledgebase" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Contracts"
  }'
```

</TabItem>
<TabItem value="javascript" label="JavaScript">

```javascript
const myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");
myHeaders.append("Authorization", "Bearer YOUR_API_KEY");

const raw = JSON.stringify({
  "title": "Contracts"
});

const requestOptions = {
  method: "POST",
  headers: myHeaders,
  body: raw,
  redirect: "follow"
};

fetch("https://yourportal.onlyoffice.com/api/2.0/files/rooms/1234/knowledgebase", requestOptions)
  .then((response) => response.text())
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using DocSpace.API.SDK.Api.Rooms;
using DocSpace.API.SDK.Client;
using DocSpace.API.SDK.Model;

var config = new Configuration
{
    BasePath = "https://yourportal.onlyoffice.com",
    AccessToken = "YOUR_API_KEY"
};

var api = new AIApi(config);

var body = new CreateKnowledgeBaseFromRoomRequest(title: "Contracts");

var result = await api.CreateKnowledgeBaseFromRoomAsync(id: 1234, createKnowledgeBaseFromRoomRequest: body);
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

	body := docspace_api_sdk.NewCreateKnowledgeBaseFromRoomRequest(
		*docspace_api_sdk.NewNullableString(docspace_api_sdk.PtrString("Contracts")),
	)

	result, _, err := client.RoomsAIAPI.
		CreateKnowledgeBaseFromRoom(ctx, 1234).
		CreateKnowledgeBaseFromRoomRequest(*body).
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
from docspace_api_sdk.api.rooms.ai_api import AIApi
from docspace_api_sdk.models import CreateKnowledgeBaseFromRoomRequest

configuration = Configuration(
    host="https://yourportal.onlyoffice.com",
    access_token="YOUR_API_KEY",
)

with ApiClient(configuration) as api_client:
    api = AIApi(api_client)

    body = CreateKnowledgeBaseFromRoomRequest(title="Contracts")

    result = api.create_knowledge_base_from_room(id=1234, create_knowledge_base_from_room_request=body)
    print(result)
```

</TabItem>
<TabItem value="java" label="Java">

```java
import org.openapitools.client.ApiClient;
import org.openapitools.client.Configuration;
import org.openapitools.client.api.Rooms.AIApi;
import org.openapitools.client.auth.HttpBearerAuth;
import org.openapitools.client.model.*;

public class Example {
    public static void main(String[] args) throws Exception {
        ApiClient apiClient = Configuration.getDefaultApiClient();
        apiClient.setBasePath("https://yourportal.onlyoffice.com");

        HttpBearerAuth bearer = (HttpBearerAuth) apiClient.getAuthentication("Bearer");
        bearer.setBearerToken("YOUR_API_KEY");

        AIApi api = new AIApi(apiClient);

        CreateKnowledgeBaseFromRoomRequest body = new CreateKnowledgeBaseFromRoomRequest().title("Contracts");

        KnowledgeBaseCreatingStatusWrapper result = api.createKnowledgeBaseFromRoom(1234, body);
        System.out.println(result);
    }
}
```

</TabItem>
<TabItem value="kotlin" label="Kotlin">

```kotlin
import onlyoffice.docspace.api.sdk.apis.Rooms.AIApi
import onlyoffice.docspace.api.sdk.infrastructure.ApiClient
import onlyoffice.docspace.api.sdk.models.CreateKnowledgeBaseFromRoomRequest

import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val apiClient = ApiClient(
        baseUrl = "https://yourportal.onlyoffice.com",
        authName = "Bearer",
        bearerToken = "YOUR_API_KEY"
    )

    val api = apiClient.createService(AIApi::class.java)

    val body = CreateKnowledgeBaseFromRoomRequest(title = "Contracts")

    val response = api.createKnowledgeBaseFromRoom(id = 1234, createKnowledgeBaseFromRoomRequest = body)
    println(response.body())
}
```

</TabItem>
<TabItem value="php" label="PHP">

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use OpenAPI\Client\Api\Rooms\AIApi;
use OpenAPI\Client\Configuration;
use OpenAPI\Client\Model\CreateKnowledgeBaseFromRoomRequest;

$config = Configuration::getDefaultConfiguration();
$config->setHost("https://yourportal.onlyoffice.com");
$config->setAccessToken("YOUR_API_KEY");

$api = new AIApi(null, $config);

$body = (new CreateKnowledgeBaseFromRoomRequest())
    ->setTitle("Contracts");

$result = $api->createKnowledgeBaseFromRoom(id: 1234, create_knowledge_base_from_room_request: $body);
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

api = DocspaceApiSdk::Rooms::AIApi.new

body = DocspaceApiSdk::CreateKnowledgeBaseFromRoomRequest.new(title: 'Contracts')

result = api.create_knowledge_base_from_room(1234, body)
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

let body = CreateKnowledgeBaseFromRoomRequest(title: "Contracts")

let result = try await RoomsAIApi.createKnowledgeBaseFromRoom(
    id: 1234,
    createKnowledgeBaseFromRoomRequest: body,
    apiConfiguration: config
)
print(result)
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import {
    Configuration,
    CreateKnowledgeBaseFromRoomRequest,
    RoomsAIApi,
} from "@onlyoffice/docspace-api-sdk";

async function main() {
    const config = new Configuration({
        basePath: "https://yourportal.onlyoffice.com",
        accessToken: "YOUR_API_KEY",
    });

    const api = new RoomsAIApi(config);

    const body: CreateKnowledgeBaseFromRoomRequest = { title: "Contracts" };

    const response = await api.createKnowledgeBaseFromRoom({
        id: 1234,
        createKnowledgeBaseFromRoomRequest: body,
    });
    console.log(response.data);
}

main();
```

</TabItem>
</Tabs>

## Responses

| Status code | Description | Type | Response headers |
|------------- | ------------- | ------------- | -------------|
| **200** | The progress record of the new job | [**KnowledgeBaseCreatingStatusWrapper**](../../models/knowledge-base-creating-status-wrapper.md) | `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` |
| **400** | The request body cannot be read or has no `title`, `title` is blank or longer than 170 characters, or the room is protected and `confirmProtected` is not true | - | - |
| **402** | The portal has reached the AI agent limit of its pricing plan, or its tariff is restricted, as `restricted` of `GET api/2.0/portal/tariff` shows | - | - |
| **403** | `security.CreateKnowledgeBase` of the room is false for the caller, or the AI features are turned off on the portal | - | - |
| **404** | No room has this id | - | - |
| **401** | Unauthorized | [**ErrorApiResponse**](../../models/error-api-response.md) | - |
| **429** | Too Many Requests. | [**ErrorApiResponse**](../../models/error-api-response.md) | `Retry-After` |
| **500** | Internal Server Error. | [**ErrorApiResponse**](../../models/error-api-response.md) | - |
| **502** | Bad Gateway. Returned by the server when a service it depends on fails, or by the reverse proxy; a response from the proxy may have an HTML body and not JSON. | - | - |
| **503** | Service Unavailable. Returned by the server, with a Retry-After header, when another request holds the same data, or by the reverse proxy; a response from the proxy may have an HTML body and not JSON. | - | - |

## Return type

[**KnowledgeBaseCreatingStatusWrapper**](../../models/knowledge-base-creating-status-wrapper.md)

## Authorization

[Basic](../rooms.md#basic), [OAuth2](../rooms.md#oauth2) (scopes: read, write), [ApiKeyBearer](../rooms.md#apikeybearer), [asc_auth_key](../rooms.md#asc_auth_key), [Bearer](../rooms.md#bearer), [OpenId](../rooms.md#openid)

## HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json
