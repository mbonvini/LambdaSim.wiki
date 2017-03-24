# λ-Sim API

This document describes the methods that are available for
an API created by LambdaSim.

#### URL structure

LambdaSim uses ApiGateway to create a public API.
ApiGateway builds URLs that have the following structure

```
https://API_ID.execute-api.AWS_REGION.amazonaws.com/prod/FUNCTION_NAME
```

where

- `API_ID` is the ID of the AWS ApiGateway REST API,
- `AWS_REGION` is the specifier of the AWS region where the API is deployed,
- `FUNCTION_NAME` is the name of lambda function exposed through the REST API.

In the following sections to simplify the notation we'll reference to a
generic URL with `https://<...>/FUNCTION_NAME`.

#### `GET Model description (XML)`

LambdaSim uses models that are exported using the Functional Mockup
Interface standard [FMI](https://www.fmi-standard.org). Such models,
also known as Functional Mockup Units (FMUs) contain an XML
model description file.
The API allows to retrieve this file with

`GET https://<...>/FUNCTION_NAME`

In case of success the server replies with a status code 200
and the body of the response is the XML model description file.
In case the file is missing the server replies with a status code
404.

#### `GET API config (JSON)`

#### `GET dashboard (JSON)`

#### `POST simulation request (JSON)`
