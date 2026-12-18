# TranscriptionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Input** | [**[]TranscriptionAudioInput**](TranscriptionAudioInput.md) | The one recording to transcribe. | 
**Metadata** | Pointer to **map[string]interface{}** | Client-owned metadata returned unchanged with the task. | [optional] 
**Model** | Pointer to **NullableString** | Model id returned by GET /v1/models, or omit / set to &#x60;auto&#x60; to let the gateway auto-route to a backend whose limits fit the request&#39;s input (modalities, dimensions, duration, ...). | [optional] 
**Parameters** | Pointer to [**TranscriptionParameters**](TranscriptionParameters.md) |  | [optional] 
**Routing** | Pointer to [**NullableRoutingDirective**](RoutingDirective.md) |  | [optional] 

## Methods

### NewTranscriptionRequest

`func NewTranscriptionRequest(input []TranscriptionAudioInput, ) *TranscriptionRequest`

NewTranscriptionRequest instantiates a new TranscriptionRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranscriptionRequestWithDefaults

`func NewTranscriptionRequestWithDefaults() *TranscriptionRequest`

NewTranscriptionRequestWithDefaults instantiates a new TranscriptionRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInput

`func (o *TranscriptionRequest) GetInput() []TranscriptionAudioInput`

GetInput returns the Input field if non-nil, zero value otherwise.

### GetInputOk

`func (o *TranscriptionRequest) GetInputOk() (*[]TranscriptionAudioInput, bool)`

GetInputOk returns a tuple with the Input field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInput

`func (o *TranscriptionRequest) SetInput(v []TranscriptionAudioInput)`

SetInput sets Input field to given value.


### GetMetadata

`func (o *TranscriptionRequest) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *TranscriptionRequest) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *TranscriptionRequest) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *TranscriptionRequest) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetModel

`func (o *TranscriptionRequest) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *TranscriptionRequest) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *TranscriptionRequest) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *TranscriptionRequest) HasModel() bool`

HasModel returns a boolean if a field has been set.

### SetModelNil

`func (o *TranscriptionRequest) SetModelNil(b bool)`

 SetModelNil sets the value for Model to be an explicit nil

### UnsetModel
`func (o *TranscriptionRequest) UnsetModel()`

UnsetModel ensures that no value is present for Model, not even an explicit nil
### GetParameters

`func (o *TranscriptionRequest) GetParameters() TranscriptionParameters`

GetParameters returns the Parameters field if non-nil, zero value otherwise.

### GetParametersOk

`func (o *TranscriptionRequest) GetParametersOk() (*TranscriptionParameters, bool)`

GetParametersOk returns a tuple with the Parameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParameters

`func (o *TranscriptionRequest) SetParameters(v TranscriptionParameters)`

SetParameters sets Parameters field to given value.

### HasParameters

`func (o *TranscriptionRequest) HasParameters() bool`

HasParameters returns a boolean if a field has been set.

### GetRouting

`func (o *TranscriptionRequest) GetRouting() RoutingDirective`

GetRouting returns the Routing field if non-nil, zero value otherwise.

### GetRoutingOk

`func (o *TranscriptionRequest) GetRoutingOk() (*RoutingDirective, bool)`

GetRoutingOk returns a tuple with the Routing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouting

`func (o *TranscriptionRequest) SetRouting(v RoutingDirective)`

SetRouting sets Routing field to given value.

### HasRouting

`func (o *TranscriptionRequest) HasRouting() bool`

HasRouting returns a boolean if a field has been set.

### SetRoutingNil

`func (o *TranscriptionRequest) SetRoutingNil(b bool)`

 SetRoutingNil sets the value for Routing to be an explicit nil

### UnsetRouting
`func (o *TranscriptionRequest) UnsetRouting()`

UnsetRouting ensures that no value is present for Routing, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


