## Overview

In APIM 3.0.0 onwards, the format of defining REST API examples is changed. Instead of using inline samples using `x-wso2-request`, `x-wso2-response` elements, the examples are decomposed from the main swagger and added as separate files. The files are linked to the OpenAPI definition with `x-examples` extension with the relative path of the example files.

The approach has below advantages:

1. Avoid making the REST API definition unnecessarily longer due to examples.
2. Supporting multiple examples per operation.
3. Reuse examples in the test cases (for mocking API calls).

### Example File Structure 

```
- title: [ title of the 1st example ]
  id: [ id of the 1st example.]
  request:
    method: [ request method ]
    url: [ request url ]
    headers: |
      [ request headers ]
  response:
    status:
      code: [ response status code ]
      msg: [ response status message ]
    headers: |
      [ response headers ]
    body:
      [ response body ]

- title: [ title of the 2nd example ]
  id: [ id of the 2nd example.]
  request:
    method: ...
    url: ...
    headers: |
      ...
  response:
      ...
```

**Note:** 

* Every example is an array item. Note the starting `-`.
* `headers` element is a multiline string. Not an array.
* Use a unique `id` to represent the example. It needs to be unique with the examples defined in the same file. `id` can be used to retrieve the example when writing React unit tests. For more information see: [Mocking REST APIs for React Unit Tests](https://github.com/wso2/carbon-apimgt/wiki/Mocking-REST-APIs-for-React-Unit-Tests)

### Example File Location

**Publisher:**
`carbon-apimgt/components/apimgt/org.wso2.carbon.apimgt.rest.api.publisher.v1/src/main/resources/docs/examples`

**Store:**
`carbon-apimgt/components/apimgt/org.wso2.carbon.apimgt.rest.api.store.v1/src/main/resources/docs/examples`

## How to add an example

Let's say you need to add a sample for `GET /apis` request. 

1. Create the example file

Add a file (with a folder if necessary) to include the examples.
Eg: `apis/apis_get.yaml`

![image](https://user-images.githubusercontent.com/1591316/61422053-8d3e4d80-a927-11e9-997d-8073d59db1d5.png)

```
- title: Get All APIs
  id: getAllAPIsSimple
  request:
    method: GET
    url: https://localhost:9443/api/am/publisher/v1.0/apis
    headers: |
      Authorization: Bearer ae4eae22-3f65-387b-a171-d37eaa366fa8
  response:
    status:
      code: 200
      msg: OK
    headers: |
      Content-Type: application/json
    body:
      {
        "count": 1,
        "list": [
        {
          "id": "ae4eae22-3f65-387b-2323-d37eaa366fa8",
          "name": "CalculatorAPI",
          "description": "A calculator API that supports basic operations",
          "context": "CalculatorAPI",
          "version": "1.0.0",
          "provider": "admin",
          "lifeCycleStatus": "CREATED",
          "workflowStatus": "APPROVED",
          "hasThumbnail": true,
          "securityScheme": [
            "oauth2"
          ]
        }
        ],
        "pagination": {
          "offset": 0,
          "limit": 1,
          "total": 1,
          "next": "",
          "previous": ""
        }
      }
```

2. Link the sample to the OpenAPI definition

Use the relative path of the example file with `x-examples` extension.

```
      x-examples:
        $ref: docs/examples/apis/apis_get.yaml
```

![image](https://user-images.githubusercontent.com/1591316/61422811-f7a4bd00-a92a-11e9-9ee0-d908108bf9cd.png)

3. Build the REST API component to generate documentation

Do an `mvn clean install` in the REST API component. This will generate documentation in the `docs` folder in the `carbon-apimgt` root location with the new example you added.


## Adding Raw Examples

There are some cases that we cannot add requests and responses in the structured format. For example, let's say you need to add examples for an API which does a `multipart/form-data` request. In such cases, we can add examples in raw format using `rawRequest` and `rawResponse` fields. Also, make sure add `curl` element with a sample request. 

**Note:** In the earlier case, we did not add the `curl` element as the curl can be automatically generated from the structured `request` element. But we can always add a `curl` element there too if we need to override it. Those generated fields are available in the generated REST API documentation.

### Example:

```
- title: Using a Valid OpenAPI Definition
  rawRequest: |
    POST https://localhost:9443/api/am/publisher/v1.0/apis/validate-openapi?returnContent=true HTTP/1.1
    Content-Type: multipart/form-data; boundary="----=_Part_0_771605626.1563876237955"
    Authorization: Bearer 031cf7d6-4f49-3089-a164-5289b171203a
    Content-Length: 1504
    ------=_Part_0_771605626.1563876237955
    Content-Type: application/octet-stream; name=swagger2-sample.1.0.0.yaml
    Content-Transfer-Encoding: binary
    Content-Disposition: form-data; name="file"; filename="swagger2-sample.1.0.0.yaml"
    paths:
      /menu:
        patch:
          x-auth-type: "Application & Application User"
          responses:
            200:
              description: "OK"
          x-throttling-tier: "Unlimited"
        post:
          x-auth-type: "Application & Application User"
          responses:
            200:
              description: "OK"
          x-throttling-tier: "Unlimited"
        get:
          x-auth-type: "Application & Application User"
          responses:
            200:
              description: "OK"
          x-throttling-tier: "Unlimited"
        delete:
          x-auth-type: "Application & Application User"
          responses:
            200:
              description: "OK"
          x-throttling-tier: "Unlimited"
        put:
          x-auth-type: "Application & Application User"
          responses:
            200:
              description: "OK"
          x-throttling-tier: "Unlimited"
    securityDefinitions:
      default:
        tokenUrl: "https://test.com"
        type: "oauth2"
        flow: "password"
    swagger: "2.0"
    x-wso2-security:
      apim:
        x-wso2-scopes: []
    info:
      title: "sample"
      version: "1.0.0"
    ------=_Part_0_771605626.1563876237955--
  curl: |
    curl -k -H "Authorization: Bearer 031cf7d6-4f49-3089-a164-5289b171203a" -F file=@petstore.v3.yaml  -X POST https://localhost:9443/api/am/publisher/v1.0/apis/validate-openapi?returnContent=true
  rawResponse: |
    HTTP/1.1 200 OK
    Date: Tue, 23 Jul 2019 10:04:01 GMT
    Content-Type: application/json
    Transfer-Encoding: chunked
    {
      "isValid" : true,
      "content" : "  paths: \n    /menu: \n      patch: \n        x-auth-type: \"Application & Application User\"\n        responses: \n          200: \n            description: \"OK\"\n        x-throttling-tier: \"Unlimited\"\n      post: \n        x-auth-type: \"Application & Application User\"\n        responses: \n          200: \n            description: \"OK\"\n        x-throttling-tier: \"Unlimited\"\n      get: \n        x-auth-type: \"Application & Application User\"\n        responses: \n          200: \n            description: \"OK\"\n        x-throttling-tier: \"Unlimited\"\n      delete: \n        x-auth-type: \"Application & Application User\"\n        responses: \n          200: \n            description: \"OK\"\n        x-throttling-tier: \"Unlimited\"\n      put: \n        x-auth-type: \"Application & Application User\"\n        responses: \n          200: \n            description: \"OK\"\n        x-throttling-tier: \"Unlimited\"\n  securityDefinitions: \n    default: \n      tokenUrl: \"https://test.com\"\n      type: \"oauth2\"\n      flow: \"password\"\n  swagger: \"2.0\"\n  x-wso2-security: \n    apim: \n      x-wso2-scopes: []\n  info: \n    title: \"sample\"\n    version: \"1.0.0\"\n",
      "errors" : [ ]
    }

```


**Summary**

- Use `rawRequest` and `rawResponse` for cases like `multipart/form-data` that are hard to express in structured format.
- You may optionally include `curl` even in structured examples if you want to override the generated command.


