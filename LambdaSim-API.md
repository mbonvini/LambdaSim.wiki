# λ-Sim API

This document describes the methods that are available for
an API created by LambdaSim.

### URL structure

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

#### `GET API config (JSON)`

#### `GET dashboard (JSON)`

#### `POST simulation request (JSON)`
