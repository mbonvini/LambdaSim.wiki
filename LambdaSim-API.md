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

#### Overview

| Method | Parameter       | Data                                          | Response type  | Description                                                |
|--------|-----------------|-----------------------------------------------|----------------|-----------------------------------------------------------------|
| GET    |                 |                                               |  XML           | Get the model description file of the model                      |
| GET    |`config=true`    |                                               |  JSON          | Get the configuration file used to deploy the API            |
| GET    |`readme=true`    |                                               |  MARKDOWN      | Get a description of the model formatted in Markdown             |
| GET    |`dashboard=true` |                                               |  JSON          | Get a JSON document that describe how to build a dashboard |
| POST   |                 | [SimulationOptionsObject](#sim-options-object)|  JSON          | Request to run a simulation and returns the results           |

#### `GET https://<...>/FUNCTION_NAME`

**LambdaSim** uses models exported using the Functional Mockup
Interface standard [FMI](https://www.fmi-standard.org). Such models,
also known as Functional Mockup Units (FMUs) contain an XML
model description file. The API allows to retrieve this file,
for example using cURL

    curl -X GET https://<...>/FUNCTION_NAME

| Code  | Response type    | Description                                 |
|-------|------------------|---------------------------------------------|
| 200   | application/xml  | The model description file of the FMU model |
| 404   | application/json | Error in case of missing file on the server |

#### `GET https://<...>/FUNCTION_NAME?config=true`

**LambdaSim** uses a configuration file to specify how to build the API.
Examples of such configuration files are available [here](https://github.com/mbonvini/LambdaSim/blob/master/apps/hello_world/config.json) and
[here](https://github.com/mbonvini/LambdaSim/blob/master/apps/simple_building/config.json).
The API itself provides this configuration file if the boolean query parameter
`config` is equal to true. For example using cURL

    curl -X GET https://<...>/FUNCTION_NAME?config=true

| Code  | Response type    | Description                                  |
|-------|------------------|----------------------------------------------|
| 200   | application/json | The configuration file used to build the API |
| 404   | application/json | Error in case of missing file on the server  |

#### `GET https://<...>/FUNCTION_NAME?dashboard=true`

#### `GET https://<...>/FUNCTION_NAME?readme=true`

#### `POST simulation request (JSON)`

#### <a name="sim-options-object"></a> Simulation options object

This is a parameter object