# fillForm

> FileOperationWrapper fillForm(FillFormRequestDto)

`POST /api/2.0/docs/fillform`

Fill a form

Queues the fill of a PDF form with field values. The fill saves a new version or submits the form. The form can  lie in My documents, a form filling room or a virtual data room. Requires the right to fill the form, or  ownership of a form in My documents. Other callers get 403. Only the fields in `fields` change. Without  `submit`, the portal saves the values as a new version. Required fields may then stay empty. With `submit`, the  portal then submits the form as the Submit button of the editor does. The document service signs the completed  PDF. In a form filling room, the portal fills your draft of the form. It creates the draft in In progress when  you have none. Name the form or your draft. A submission adds a completed form to the room. The portal then  deletes the draft when it is not open in the editor. In a virtual data room with roles, only the role whose turn  it is can fill. It fills only its own fields. The submission of the last role completes the form. A submission  of a form with roles needs document service 10.0.5 or later. With an earlier version, `error` reports error -3.  A submission that completes the form also needs a signing key store in the document service. Without one,  `error` reports error -3 too.  A caller runs one fill or builder script at a time. Poll `GET api/2.0/files/fileops` with the returned `id` until `finished`  is true. Then `files` holds the filled form, or `error` gives the reason. The fill fails for an unknown key, a  field of another role, or a value that does not fit. A value for a button or a read-only field also fails it.  The fill also fails if the form is moved, saved or renamed, or opens in the editor meanwhile. A change of the turn of  the roles meanwhile also fails it. Do not repeat a submission that succeeded. A PDF from another editor has no  roles, and its keys are the full names of its fields. Text field length limits count UTF-16 code units. Only a form stored in the portal can be filled. A form in  a connected third-party storage has a text id, which `fileId` does not take. The call returns 400 for empty or  too long `fields`, more than 1000 values, or a blank key. It also returns 400 for a file that is not a PDF. A  submitted form in Done or a filled-out form also returns 400. A submission in My documents also returns 400.  The call returns 403 if filling has not started or was stopped. It also returns 403 when another role has the  turn. A form in the trash, in a private room or outside the three places above also returns 403. A locked or  edited form, an obsolete draft or a draft not yours also returns 403. Another fill or script of yours still  running also returns 403. It returns 404 for an unknown file.  Raises the `file.updated` webhook when the queued fill saves the values without `submit`, or before a submission in a virtual data room that does not complete the form. Raises the `form.submit` webhook when the queued fill submits the form with `submit`. Raises the `form.filled.out` webhook when the last role of a form in a virtual data room submits it with `submit`.

## Parameters

|Name | In | Type | Description | Notes |
|------------- | ------------- | ------------- | ------------- | -------------|
| **FillFormRequestDto** | body | [**FillFormRequestDto**](../models/fill-form-request-dto.md) |  | [optional] |

## Example

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs groupId="api-example" queryString>
<TabItem value="curl" label="cURL">

```bash
curl -X POST "https://yourportal.onlyoffice.com/api/2.0/docs/fillform" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fileId": 1234,
    "fields": {
      "applicant": "Robert Brown",
      "start": "2026-10-01",
      "kind": "Paid",
      "approved": "true"
    }
  }'
```

</TabItem>
<TabItem value="javascript" label="JavaScript">

```javascript
const myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");
myHeaders.append("Authorization", "Bearer YOUR_API_KEY");

const raw = JSON.stringify({
  "fileId": 1234,
  "fields": {
    "applicant": "Robert Brown",
    "start": "2026-10-01",
    "kind": "Paid",
    "approved": "true"
  }
});

const requestOptions = {
  method: "POST",
  headers: myHeaders,
  body: raw,
  redirect: "follow"
};

fetch("https://yourportal.onlyoffice.com/api/2.0/docs/fillform", requestOptions)
  .then((response) => response.text())
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using DocSpace.API.SDK.Api.Docs;
using DocSpace.API.SDK.Client;
using DocSpace.API.SDK.Model;

var config = new Configuration
{
    BasePath = "https://yourportal.onlyoffice.com",
    AccessToken = "YOUR_API_KEY"
};

var api = new DocsApi(config);

var body = new FillFormRequestDto(
    fileId: 1234,
    fields: new Dictionary<string, string> { ["applicant"] = "Robert Brown", ["start"] = "2026-10-01", ["kind"] = "Paid", ["approved"] = "true" });

var result = await api.FillFormAsync(fillFormRequestDto: body);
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

	body := docspace_api_sdk.NewFillFormRequestDto(
		1234,
		map[string]*string{"applicant": docspace_api_sdk.PtrString("Robert Brown"), "start": docspace_api_sdk.PtrString("2026-10-01"), "kind": docspace_api_sdk.PtrString("Paid"), "approved": docspace_api_sdk.PtrString("true")},
	)

	result, _, err := client.DocsAPI.
		FillForm(ctx).
		FillFormRequestDto(*body).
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
from docspace_api_sdk.api.docs.docs_api import DocsApi
from docspace_api_sdk.models import FillFormRequestDto

configuration = Configuration(
    host="https://yourportal.onlyoffice.com",
    access_token="YOUR_API_KEY",
)

with ApiClient(configuration) as api_client:
    api = DocsApi(api_client)

    body = FillFormRequestDto(
        file_id=1234,
        fields={"applicant": "Robert Brown", "start": "2026-10-01", "kind": "Paid", "approved": "true"},
    )

    result = api.fill_form(fill_form_request_dto=body)
    print(result)
```

</TabItem>
<TabItem value="java" label="Java">

```java
import org.openapitools.client.ApiClient;
import org.openapitools.client.Configuration;
import org.openapitools.client.api.Docs.DocsApi;
import org.openapitools.client.auth.HttpBearerAuth;
import org.openapitools.client.model.*;

public class Example {
    public static void main(String[] args) throws Exception {
        ApiClient apiClient = Configuration.getDefaultApiClient();
        apiClient.setBasePath("https://yourportal.onlyoffice.com");

        HttpBearerAuth bearer = (HttpBearerAuth) apiClient.getAuthentication("Bearer");
        bearer.setBearerToken("YOUR_API_KEY");

        DocsApi api = new DocsApi(apiClient);

        FillFormRequestDto body = new FillFormRequestDto()
                .fileId(1234)
                .putFieldsItem("applicant", "Robert Brown")
                .putFieldsItem("start", "2026-10-01")
                .putFieldsItem("kind", "Paid")
                .putFieldsItem("approved", "true");

        FileOperationWrapper result = api.fillForm(body);
        System.out.println(result);
    }
}
```

</TabItem>
<TabItem value="kotlin" label="Kotlin">

```kotlin
import onlyoffice.docspace.api.sdk.apis.Docs.DocsApi
import onlyoffice.docspace.api.sdk.infrastructure.ApiClient
import onlyoffice.docspace.api.sdk.models.FillFormRequestDto

import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val apiClient = ApiClient(
        baseUrl = "https://yourportal.onlyoffice.com",
        authName = "Bearer",
        bearerToken = "YOUR_API_KEY"
    )

    val api = apiClient.createService(DocsApi::class.java)

    val body = FillFormRequestDto(
        fileId = 1234,
        fields = mapOf("applicant" to "Robert Brown", "start" to "2026-10-01", "kind" to "Paid", "approved" to "true")
    )

    val response = api.fillForm(fillFormRequestDto = body)
    println(response.body())
}
```

</TabItem>
<TabItem value="php" label="PHP">

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use OpenAPI\Client\Api\Docs\DocsApi;
use OpenAPI\Client\Configuration;
use OpenAPI\Client\Model\FillFormRequestDto;

$config = Configuration::getDefaultConfiguration();
$config->setHost("https://yourportal.onlyoffice.com");
$config->setAccessToken("YOUR_API_KEY");

$api = new DocsApi(null, $config);

$body = (new FillFormRequestDto())
    ->setFileId(1234)
    ->setFields(["applicant" => "Robert Brown", "start" => "2026-10-01", "kind" => "Paid", "approved" => "true"]);

$result = $api->fillForm(fill_form_request_dto: $body);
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

api = DocspaceApiSdk::Docs::DocsApi.new

body = DocspaceApiSdk::FillFormRequestDto.new(
  file_id: 1234,
  fields: { 'applicant' => 'Robert Brown', 'start' => '2026-10-01', 'kind' => 'Paid', 'approved' => 'true' }
)

result = api.fill_form(fill_form_request_dto: body)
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

let body = FillFormRequestDto(
    fileId: 1234,
    fields: ["applicant": "Robert Brown", "start": "2026-10-01", "kind": "Paid", "approved": "true"]
)

let result = try await DocsApi.fillForm(
    fillFormRequestDto: body,
    apiConfiguration: config
)
print(result)
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import {
    Configuration,
    DocsApi,
    FillFormRequestDto,
} from "@onlyoffice/docspace-api-sdk";

async function main() {
    const config = new Configuration({
        basePath: "https://yourportal.onlyoffice.com",
        accessToken: "YOUR_API_KEY",
    });

    const api = new DocsApi(config);

    const body: FillFormRequestDto = {
        fileId: 1234,
        fields: { "applicant": "Robert Brown", "start": "2026-10-01", "kind": "Paid", "approved": "true" },
    };

    const response = await api.fillForm({ fillFormRequestDto: body });
    console.log(response.data);
}

main();
```

</TabItem>
</Tabs>

## Responses

| Status code | Description | Type | Response headers |
|------------- | ------------- | ------------- | -------------|
| **200** | The queued form filling operation to poll | [**FileOperationWrapper**](../models/file-operation-wrapper.md) | `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` |
| **400** | `fields` is empty or too long, has more than 1000 values or a blank key; the file is not a PDF; the form is submitted to Done or filled out already; or a form in My documents is to be submitted | - | - |
| **403** | You cannot fill the form, filling has not started or was stopped, another role has the turn, the form is in the trash, in a private room or outside My documents, a form filling room and a virtual data room, locked or being edited, the draft is obsolete or not yours, or another fill or script of yours is still queued or running | - | - |
| **404** | The form does not exist | - | - |
| **401** | Unauthorized | [**ErrorApiResponse**](../models/error-api-response.md) | - |
| **429** | Too Many Requests. | [**ErrorApiResponse**](../models/error-api-response.md) | `Retry-After` |
| **500** | Internal Server Error. | [**ErrorApiResponse**](../models/error-api-response.md) | - |
| **502** | Bad Gateway. Returned by the server when a service it depends on fails, or by the reverse proxy; a response from the proxy may have an HTML body and not JSON. | - | - |
| **503** | Service Unavailable. Returned by the server, with a Retry-After header, when another request holds the same data, or by the reverse proxy; a response from the proxy may have an HTML body and not JSON. | - | - |

## Return type

[**FileOperationWrapper**](../models/file-operation-wrapper.md)

## Authorization

[Basic](docs.md#basic), [OAuth2](docs.md#oauth2) (scopes: read, write), [ApiKeyBearer](docs.md#apikeybearer), [asc_auth_key](docs.md#asc_auth_key), [Bearer](docs.md#bearer), [OpenId](docs.md#openid)

## HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json
