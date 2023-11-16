# API
Limitations regarding using the current v2 api directly without creating a proxy

## Response to large
If the Api returns an response that is to large for the model to process in one go it will return this error message:
```json
{
  "response_data": "ResponseTooLargeError"
}
```