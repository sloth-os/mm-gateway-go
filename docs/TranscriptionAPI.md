# \TranscriptionAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateTranscription**](TranscriptionAPI.md#CreateTranscription) | **Post** /v1/transcriptions | Create a transcription task
[**EstimateTranscription**](TranscriptionAPI.md#EstimateTranscription) | **Post** /v1/transcriptions/estimate | Estimate a transcription request
[**GetTranscription**](TranscriptionAPI.md#GetTranscription) | **Get** /v1/transcriptions/{transcription_id} | Retrieve a transcription task



## CreateTranscription

> TranscriptionTaskResponse CreateTranscription(ctx).TranscriptionRequest(transcriptionRequest).IdempotencyKey(idempotencyKey).Execute()

Create a transcription task

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/sloth-os/mm-gateway-go"
)

func main() {
	transcriptionRequest := *openapiclient.NewTranscriptionRequest([]openapiclient.TranscriptionAudioInput{*openapiclient.NewTranscriptionAudioInput("Type_example", "Uri_example")}) // TranscriptionRequest | 
	idempotencyKey := "idempotencyKey_example" // string | Client-generated key used to safely retry this create request. Reuse with a different body returns 409. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TranscriptionAPI.CreateTranscription(context.Background()).TranscriptionRequest(transcriptionRequest).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TranscriptionAPI.CreateTranscription``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateTranscription`: TranscriptionTaskResponse
	fmt.Fprintf(os.Stdout, "Response from `TranscriptionAPI.CreateTranscription`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTranscriptionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcriptionRequest** | [**TranscriptionRequest**](TranscriptionRequest.md) |  | 
 **idempotencyKey** | **string** | Client-generated key used to safely retry this create request. Reuse with a different body returns 409. | 

### Return type

[**TranscriptionTaskResponse**](TranscriptionTaskResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EstimateTranscription

> EstimateResponse EstimateTranscription(ctx).TranscriptionRequest(transcriptionRequest).Execute()

Estimate a transcription request

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/sloth-os/mm-gateway-go"
)

func main() {
	transcriptionRequest := *openapiclient.NewTranscriptionRequest([]openapiclient.TranscriptionAudioInput{*openapiclient.NewTranscriptionAudioInput("Type_example", "Uri_example")}) // TranscriptionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TranscriptionAPI.EstimateTranscription(context.Background()).TranscriptionRequest(transcriptionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TranscriptionAPI.EstimateTranscription``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EstimateTranscription`: EstimateResponse
	fmt.Fprintf(os.Stdout, "Response from `TranscriptionAPI.EstimateTranscription`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiEstimateTranscriptionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transcriptionRequest** | [**TranscriptionRequest**](TranscriptionRequest.md) |  | 

### Return type

[**EstimateResponse**](EstimateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTranscription

> TranscriptionTaskResponse GetTranscription(ctx, transcriptionId).IfNoneMatch(ifNoneMatch).Execute()

Retrieve a transcription task

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/sloth-os/mm-gateway-go"
)

func main() {
	transcriptionId := "transcriptionId_example" // string | Opaque transcription id.
	ifNoneMatch := "ifNoneMatch_example" // string | Previously returned ETag; unchanged resources return 304. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.TranscriptionAPI.GetTranscription(context.Background(), transcriptionId).IfNoneMatch(ifNoneMatch).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TranscriptionAPI.GetTranscription``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTranscription`: TranscriptionTaskResponse
	fmt.Fprintf(os.Stdout, "Response from `TranscriptionAPI.GetTranscription`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**transcriptionId** | **string** | Opaque transcription id. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTranscriptionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **ifNoneMatch** | **string** | Previously returned ETag; unchanged resources return 304. | 

### Return type

[**TranscriptionTaskResponse**](TranscriptionTaskResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

