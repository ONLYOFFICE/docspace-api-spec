# getFormFields

> FormFieldsWrapper getFormFields(fileId, mine)

`GET /api/2.0/docs/formfields/{fileId}`

Get form fields

Returns the fields of a PDF form, described the way `POST api/2.0/docs/fillForm` takes their values. Call it  before a fill to learn the keys. With `mine`, the call returns only the fields you are to fill. In a virtual  data room whose role of yours has the turn, these are the fields of that role. With no turn of yours, they are  the fields of all your roles. Elsewhere, every field is yours. The `canFill` field says whether a save without  `submit` would be accepted now. Requires read access to the form. Other callers get 403. Without the right to  copy the file, every `value` is null. A form in a room with a watermark also returns no values. The call is  read-only, and you can repeat it. The document service gets at most 2 minutes to read the form while the call  waits. Of your calls that read a form, one runs at a time. Another such call waits, and returns 429 if the wait  runs out. Another listing of the same form makes the call wait. The wait lasts up to 3 minutes. If that  listing read the same version, the call returns its fields. In a form filling room, name your draft to see  your own values. Only a form stored in the  portal is listed. A form in a connected third-party storage has a text id, which `fileId` does not take. A PDF  from another editor has no ONLYOFFICE form layer. A form signed on its final submission loses it too. Such a PDF  lists its fields by their full names, with no roles and no date format. The call returns 400 for a file that is  not a PDF or that the document service cannot open. It returns 403 for a form in a private room. It returns 404  for an unknown file. If the document service fails or answers too late, the call returns 502.

## Parameters

|Name | In | Type | Description | Notes |
|------------- | ------------- | ------------- | ------------- | -------------|
| **fileId** | path | **Integer** (int32) | The id of the form, as reported by a listing of its folder such as `GET api/2.0/files/{folderId}`. | [required] [example: `1234`] |
| **mine** | query | **Boolean** | True lists only the fields the caller is to fill; false lists every field of the form. | [optional] [example: `true`] |

## Example

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs groupId="api-example" queryString>
<TabItem value="curl" label="cURL">

```bash
curl "https://yourportal.onlyoffice.com/api/2.0/docs/formfields/1234" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

</TabItem>
<TabItem value="javascript" label="JavaScript">

```javascript
const myHeaders = new Headers();
myHeaders.append("Authorization", "Bearer YOUR_API_KEY");

const requestOptions = {
  method: "GET",
  headers: myHeaders,
  redirect: "follow"
};

fetch("https://yourportal.onlyoffice.com/api/2.0/docs/formfields/1234", requestOptions)
  .then((response) => response.text())
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

</TabItem>
<TabItem value="csharp" label="C#">

```csharp
using DocSpace.API.SDK.Api.Docs;
using DocSpace.API.SDK.Client;

var config = new Configuration
{
    BasePath = "https://yourportal.onlyoffice.com",
    AccessToken = "YOUR_API_KEY"
};

var api = new DocsApi(config);

var result = await api.GetFormFieldsAsync(fileId: 1234);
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

	result, _, err := client.DocsAPI.GetFormFields(ctx, 1234).Execute()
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

configuration = Configuration(
    host="https://yourportal.onlyoffice.com",
    access_token="YOUR_API_KEY",
)

with ApiClient(configuration) as api_client:
    api = DocsApi(api_client)

    result = api.get_form_fields(file_id=1234)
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

        FormFieldsWrapper result = api.getFormFields(
                1234, // fileId
                null // mine
        );
        System.out.println(result);
    }
}
```

</TabItem>
<TabItem value="kotlin" label="Kotlin">

```kotlin
import onlyoffice.docspace.api.sdk.apis.Docs.DocsApi
import onlyoffice.docspace.api.sdk.infrastructure.ApiClient

import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val apiClient = ApiClient(
        baseUrl = "https://yourportal.onlyoffice.com",
        authName = "Bearer",
        bearerToken = "YOUR_API_KEY"
    )

    val api = apiClient.createService(DocsApi::class.java)

    val response = api.getFormFields(fileId = 1234)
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

$config = Configuration::getDefaultConfiguration();
$config->setHost("https://yourportal.onlyoffice.com");
$config->setAccessToken("YOUR_API_KEY");

$api = new DocsApi(null, $config);

$result = $api->getFormFields(file_id: 1234);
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

result = api.get_form_fields(1234)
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

let result = try await DocsApi.getFormFields(fileId: 1234, apiConfiguration: config)
print(result)
```

</TabItem>
<TabItem value="typescript" label="TypeScript">

```typescript
import { Configuration, DocsApi } from "@onlyoffice/docspace-api-sdk";

async function main() {
    const config = new Configuration({
        basePath: "https://yourportal.onlyoffice.com",
        accessToken: "YOUR_API_KEY",
    });

    const api = new DocsApi(config);

    const response = await api.getFormFields({ fileId: 1234 });
    console.log(response.data);
}

main();
```

</TabItem>
</Tabs>

## Responses

| Status code | Description | Type | Response headers |
|------------- | ------------- | ------------- | -------------|
| **200** | The fields of the form, your roles and whether you can fill it now | [**FormFieldsWrapper**](../models/form-fields-wrapper.md) | `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` |
| **400** | The file is not a PDF, or the document service cannot open it | - | - |
| **403** | You cannot read the file, or it lies in a private room | - | - |
| **404** | The file does not exist | - | - |
| **429** | Another listing of form fields of yours, or of the same form, did not end while the call waited | [**ErrorApiResponse**](../models/error-api-response.md) | `Retry-After` |
| **502** | The document service failed to read the form or did not read it within 2 minutes | - | - |
| **401** | Unauthorized | [**ErrorApiResponse**](../models/error-api-response.md) | - |
| **500** | Internal Server Error. | [**ErrorApiResponse**](../models/error-api-response.md) | - |
| **503** | Service Unavailable. Returned by the server, with a Retry-After header, when another request holds the same data, or by the reverse proxy; a response from the proxy may have an HTML body and not JSON. | - | - |

## Return type

[**FormFieldsWrapper**](../models/form-fields-wrapper.md)

## Authorization

[Basic](docs.md#basic), [OAuth2](docs.md#oauth2) (scopes: read, write), [ApiKeyBearer](docs.md#apikeybearer), [asc_auth_key](docs.md#asc_auth_key), [Bearer](docs.md#bearer), [OpenId](docs.md#openid)

## HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json
