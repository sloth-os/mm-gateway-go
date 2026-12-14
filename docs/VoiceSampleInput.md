# VoiceSampleInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Role** | Pointer to **string** | &#x60;sample&#x60;: a recording of the speaker to clone. &#x60;prompt&#x60;: one short extra clip of the same speaker, with its &#x60;transcript&#x60;, that steers similarity and stability (MiniMax: under 8 s). | [optional] [default to "sample"]
**Transcript** | Pointer to **NullableString** | What the clip says. On a &#x60;sample&#x60;, providers that check it (MiniMax: up to 200 characters) reject a recording whose speech does not match; a &#x60;prompt&#x60; clip requires it. | [optional] 
**Type** | **string** |  | 
**Uri** | **string** | Absolute media URI. Inline media uses a base64 data URI. | 

## Methods

### NewVoiceSampleInput

`func NewVoiceSampleInput(type_ string, uri string, ) *VoiceSampleInput`

NewVoiceSampleInput instantiates a new VoiceSampleInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVoiceSampleInputWithDefaults

`func NewVoiceSampleInputWithDefaults() *VoiceSampleInput`

NewVoiceSampleInputWithDefaults instantiates a new VoiceSampleInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRole

`func (o *VoiceSampleInput) GetRole() string`

GetRole returns the Role field if non-nil, zero value otherwise.

### GetRoleOk

`func (o *VoiceSampleInput) GetRoleOk() (*string, bool)`

GetRoleOk returns a tuple with the Role field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRole

`func (o *VoiceSampleInput) SetRole(v string)`

SetRole sets Role field to given value.

### HasRole

`func (o *VoiceSampleInput) HasRole() bool`

HasRole returns a boolean if a field has been set.

### GetTranscript

`func (o *VoiceSampleInput) GetTranscript() string`

GetTranscript returns the Transcript field if non-nil, zero value otherwise.

### GetTranscriptOk

`func (o *VoiceSampleInput) GetTranscriptOk() (*string, bool)`

GetTranscriptOk returns a tuple with the Transcript field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranscript

`func (o *VoiceSampleInput) SetTranscript(v string)`

SetTranscript sets Transcript field to given value.

### HasTranscript

`func (o *VoiceSampleInput) HasTranscript() bool`

HasTranscript returns a boolean if a field has been set.

### SetTranscriptNil

`func (o *VoiceSampleInput) SetTranscriptNil(b bool)`

 SetTranscriptNil sets the value for Transcript to be an explicit nil

### UnsetTranscript
`func (o *VoiceSampleInput) UnsetTranscript()`

UnsetTranscript ensures that no value is present for Transcript, not even an explicit nil
### GetType

`func (o *VoiceSampleInput) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *VoiceSampleInput) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *VoiceSampleInput) SetType(v string)`

SetType sets Type field to given value.


### GetUri

`func (o *VoiceSampleInput) GetUri() string`

GetUri returns the Uri field if non-nil, zero value otherwise.

### GetUriOk

`func (o *VoiceSampleInput) GetUriOk() (*string, bool)`

GetUriOk returns a tuple with the Uri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUri

`func (o *VoiceSampleInput) SetUri(v string)`

SetUri sets Uri field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


