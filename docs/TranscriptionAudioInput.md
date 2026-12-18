# TranscriptionAudioInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DurationSeconds** | Pointer to **NullableFloat32** | The recording&#39;s length in seconds, when known. The gateway measures inline WAV, MP3, FLAC, Ogg and MP4/M4A recordings itself. The length rules out models whose limit it exceeds and prices the estimate; the provider&#39;s reported length settles the cost. | [optional] 
**Type** | **string** |  | 
**Uri** | **string** | The recording: an HTTP(S) URL, or a base64 audio (or video) data URI of up to 100 MiB. | 

## Methods

### NewTranscriptionAudioInput

`func NewTranscriptionAudioInput(type_ string, uri string, ) *TranscriptionAudioInput`

NewTranscriptionAudioInput instantiates a new TranscriptionAudioInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranscriptionAudioInputWithDefaults

`func NewTranscriptionAudioInputWithDefaults() *TranscriptionAudioInput`

NewTranscriptionAudioInputWithDefaults instantiates a new TranscriptionAudioInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDurationSeconds

`func (o *TranscriptionAudioInput) GetDurationSeconds() float32`

GetDurationSeconds returns the DurationSeconds field if non-nil, zero value otherwise.

### GetDurationSecondsOk

`func (o *TranscriptionAudioInput) GetDurationSecondsOk() (*float32, bool)`

GetDurationSecondsOk returns a tuple with the DurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSeconds

`func (o *TranscriptionAudioInput) SetDurationSeconds(v float32)`

SetDurationSeconds sets DurationSeconds field to given value.

### HasDurationSeconds

`func (o *TranscriptionAudioInput) HasDurationSeconds() bool`

HasDurationSeconds returns a boolean if a field has been set.

### SetDurationSecondsNil

`func (o *TranscriptionAudioInput) SetDurationSecondsNil(b bool)`

 SetDurationSecondsNil sets the value for DurationSeconds to be an explicit nil

### UnsetDurationSeconds
`func (o *TranscriptionAudioInput) UnsetDurationSeconds()`

UnsetDurationSeconds ensures that no value is present for DurationSeconds, not even an explicit nil
### GetType

`func (o *TranscriptionAudioInput) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *TranscriptionAudioInput) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *TranscriptionAudioInput) SetType(v string)`

SetType sets Type field to given value.


### GetUri

`func (o *TranscriptionAudioInput) GetUri() string`

GetUri returns the Uri field if non-nil, zero value otherwise.

### GetUriOk

`func (o *TranscriptionAudioInput) GetUriOk() (*string, bool)`

GetUriOk returns a tuple with the Uri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUri

`func (o *TranscriptionAudioInput) SetUri(v string)`

SetUri sets Uri field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


