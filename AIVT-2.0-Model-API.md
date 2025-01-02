# Model API
If the user environment has a server that host Machine Learning models as a API service, the Model API allows users to describe the APIs to connect to this server. The model API configuration can then be passed to algorithms during test execution, which will call the API endpoint with each row(s) for test data, and retrieve the prediction output for the data sent.

## Model API JSON Schema
Model API Schema. See https://github.com/aiverify-foundation/aiverify/blob/v2.x/common/schemas/aiverify.modelapi.schema.json
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "/aiverify.modelapi.schema.json",
  "title": "Model API Schema",
  "description": "Model API schema",
  "type": "object",
  "properties": {
    "requestConfig": {
      "$ref": "#/$defs/ModelAPIRequestConfigType",
      "description": "Request configuration for the API."
    },
    "response": {
      "$ref": "#/$defs/OpenAPIResponseType",
      "description": "Response configuration for the API."
    },
    "openapiSchema": {
      "type": "object",
      "description": "Contains the openapi schema"
    },
    "requestBody": {
      "type": "object",
      "description": "Parameter mapping for request body"
    },
    "parameters": {
      "type": "object",
      "description": "Parameter mapping for path parameters"
    }
  },
  "required": [
    "response",
    "openapiSchema"
  ],
  "$defs": {
    "ModelAPIRequestConfigType": {
      "type": "object",
      "properties": {
        "sslVerify": {
          "default": true,
          "description": "Indicates whether to verify the SSL certificate.",
          "type": "boolean"
        },
        "connectionTimeout": {
          "default": -1,
          "description": "Timeout for connecting to the server, in seconds.",
          "minimum": -1,
          "type": "integer"
        },
        "rateLimit": {
          "default": -1,
          "description": "Maximum number of requests allowed per second.",
          "minimum": -1,
          "type": "integer"
        },
        "rateLimitTimeout": {
          "default": -1,
          "description": "Timeout when rate limiting is applied, in seconds.",
          "minimum": -1,
          "type": "integer"
        },
        "batchLimit": {
          "default": -1,
          "description": "Maximum number of requests in a batch.",
          "minimum": -1,
          "type": "integer"
        },
        "connectionRetries": {
          "default": 3,
          "description": "Number of retries for connecting to the server.",
          "minimum": -1,
          "type": "integer"
        },
        "maxConnections": {
          "default": -1,
          "description": "Maximum number of concurrent connections allowed.",
          "minimum": -1,
          "type": "integer"
        },
        "batchStrategy": {
          "description": "Batching strategy for requests.",
          "type": "string",
          "enum": [
            "none",
            "multipart"
          ]
        }
      },
      "required": [
        "batchStrategy"
      ]
    },
    "OpenAPIResponseType": {
      "type": "object",
      "properties": {
        "statusCode": {
          "type": "integer",
          "description": "HTTP status code of the response.",
          "maximum": 299,
          "minimum": 200
        },
        "mediaType": {
          "type": "string",
          "description": "Media type of the response."
        },
        "schema": {
          "type": "object",
          "description": "Schema of the response in JSON format.",
          "title": "Schema"
        }
      },
      "required": [
        "statusCode",
        "mediaType",
        "schema"
      ]
    }
  }
}
```

## Examples
Example configuration for POST request with bearer authentication.
```
{
  "requestConfig": {
    "sslVerify": false,
    "connectionTimeout": -1,
    "rateLimit": -1,
    "rateLimitTimeout": -1,
    "batchLimit": -1,
    "connectionRetries": 3,
    "maxConnections": -1,
    "batchStrategy": "none"
  },
  "response": {
    "statusCode": 200,
    "mediaType": "text/plain",
    "schema": {
      "type": "integer"
    }
  },
  "openapiSchema": {
    "openapi": "3.0.3",
    "info": {
      "title": "API-Based Testing",
      "version": "1.0.0"
    },
    "paths": {
      "/predict": {
        "post": {
          "parameters": [],
          "responses": {
            "200": {
              "description": "successful operation",
              "content": {
                "text/plain": {
                  "schema": {
                    "type": "integer"
                  }
                }
              }
            }
          },
          "security": [
            {
              "myAuth": []
            }
          ],
          "requestBody": {
            "required": true,
            "content": {
              "application/x-www-form-urlencoded": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "age": {
                      "type": "integer"
                    },
                    "gender": {
                      "type": "integer"
                    },
                    "race": {
                      "type": "integer"
                    },
                    "income": {
                      "type": "integer"
                    },
                    "employment": {
                      "type": "integer"
                    },
                    "employment_length": {
                      "type": "integer"
                    },
                    "total_donated": {
                      "type": "integer"
                    },
                    "num_donation": {
                      "type": "integer"
                    }
                  },
                  "required": [
                    "age",
                    "gender",
                    "race",
                    "income",
                    "employment",
                    "employment_length",
                    "total_donated",
                    "num_donation"
                  ]
                }
              }
            }
          }
        }
      }
    },
    "servers": [
      {
        "url": "https://localhost:5000"
      }
    ],
    "components": {
      "securitySchemes": {
        "myAuth": {
          "type": "http",
          "scheme": "bearer"
        }
      }
    }
  },
  "requestBody": {
    "age": "age",
    "gender": "gender",
    "race": "race",
    "income": "income",
    "employment": "employment",
    "employment_length": "employment_length",
    "total_donated": "total_donated_amount",
    "num_donation": "number_of_donation"
  }
}
```

Example configuration for GET request with query parameters.
```
{
  "requestConfig": {
    "sslVerify": false,
    "connectionTimeout": -1,
    "rateLimit": -1,
    "rateLimitTimeout": -1,
    "batchLimit": -1,
    "connectionRetries": 3,
    "maxConnections": -1,
    "batchStrategy": "none"
  },
  "response": {
    "statusCode": 200,
    "mediaType": "text/plain",
    "schema": {
      "type": "integer"
    }
  },
  "openapiSchema": {
    "openapi": "3.0.3",
    "info": {
      "title": "API-Based Testing",
      "version": "1.0.0"
    },
    "paths": {
      "/predict/tc005": {
        "get": {
          "parameters": [
            {
              "in": "query",
              "name": "age",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "gender",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "race",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "income",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "employment",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "employment_length",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "total_donated",
              "required": true,
              "schema": {
                "type": "integer"
              }
            },
            {
              "in": "query",
              "name": "num_donation",
              "required": true,
              "schema": {
                "type": "integer"
              }
            }
          ],
          "responses": {
            "200": {
              "description": "successful operation",
              "content": {
                "text/plain": {
                  "schema": {
                    "type": "integer"
                  }
                }
              }
            }
          }
        }
      }
    },
    "servers": [
      {
        "url": "https://localhost:5000"
      }
    ]
  },
  "parameters": {
    "age": "age",
    "gender": "gender",
    "race": "race",
    "income": "income",
    "employment": "employment",
    "employment_length": "employment_length",
    "total_donated": "total_donated_amount",
    "num_donation": "number_of_donation"
  }
}
```