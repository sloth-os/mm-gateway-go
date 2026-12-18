# TranscriptWord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Confidence** | Pointer to **NullableFloat32** | 0-1, where the provider reports it. | [optional] 
**EndSeconds** | Pointer to **NullableFloat32** |  | [optional] 
**Speaker** | Pointer to **NullableString** |  | [optional] 
**StartSeconds** | Pointer to **NullableFloat32** |  | [optional] 
**Text** | **string** |  | 

## Methods

### NewTranscriptWord

`func NewTranscriptWord(text string, ) *TranscriptWord`

NewTranscriptWord instantiates a new TranscriptWord object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranscriptWordWithDefaults

`func NewTranscriptWordWithDefaults() *TranscriptWord`

NewTranscriptWordWithDefaults instantiates a new TranscriptWord object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetConfidence

`func (o *TranscriptWord) GetConfidence() float32`

GetConfidence returns the Confidence field if non-nil, zero value otherwise.

### GetConfidenceOk

`func (o *TranscriptWord) GetConfidenceOk() (*float32, bool)`

GetConfidenceOk returns a tuple with the Confidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidence

`func (o *TranscriptWord) SetConfidence(v float32)`

SetConfidence sets Confidence field to given value.

### HasConfidence

`func (o *TranscriptWord) HasConfidence() bool`

HasConfidence returns a boolean if a field has been set.

### SetConfidenceNil

`func (o *TranscriptWord) SetConfidenceNil(b bool)`

 SetConfidenceNil sets the value for Confidence to be an explicit nil

### UnsetConfidence
`func (o *TranscriptWord) UnsetConfidence()`

UnsetConfidence ensures that no value is present for Confidence, not even an explicit nil
### GetEndSeconds

`func (o *TranscriptWord) GetEndSeconds() float32`

GetEndSeconds returns the EndSeconds field if non-nil, zero value otherwise.

### GetEndSecondsOk

`func (o *TranscriptWord) GetEndSecondsOk() (*float32, bool)`

GetEndSecondsOk returns a tuple with the EndSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndSeconds

`func (o *TranscriptWord) SetEndSeconds(v float32)`

SetEndSeconds sets EndSeconds field to given value.

### HasEndSeconds

`func (o *TranscriptWord) HasEndSeconds() bool`

HasEndSeconds returns a boolean if a field has been set.

### SetEndSecondsNil

`func (o *TranscriptWord) SetEndSecondsNil(b bool)`

 SetEndSecondsNil sets the value for EndSeconds to be an explicit nil

### UnsetEndSeconds
`func (o *TranscriptWord) UnsetEndSeconds()`

UnsetEndSeconds ensures that no value is present for EndSeconds, not even an explicit nil
### GetSpeaker

`func (o *TranscriptWord) GetSpeaker() string`

GetSpeaker returns the Speaker field if non-nil, zero value otherwise.

### GetSpeakerOk

`func (o *TranscriptWord) GetSpeakerOk() (*string, bool)`

GetSpeakerOk returns a tuple with the Speaker field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpeaker

`func (o *TranscriptWord) SetSpeaker(v string)`

SetSpeaker sets Speaker field to given value.

### HasSpeaker

`func (o *TranscriptWord) HasSpeaker() bool`

HasSpeaker returns a boolean if a field has been set.

### SetSpeakerNil

`func (o *TranscriptWord) SetSpeakerNil(b bool)`

 SetSpeakerNil sets the value for Speaker to be an explicit nil

### UnsetSpeaker
`func (o *TranscriptWord) UnsetSpeaker()`

UnsetSpeaker ensures that no value is present for Speaker, not even an explicit nil
### GetStartSeconds

`func (o *TranscriptWord) GetStartSeconds() float32`

GetStartSeconds returns the StartSeconds field if non-nil, zero value otherwise.

### GetStartSecondsOk

`func (o *TranscriptWord) GetStartSecondsOk() (*float32, bool)`

GetStartSecondsOk returns a tuple with the StartSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartSeconds

`func (o *TranscriptWord) SetStartSeconds(v float32)`

SetStartSeconds sets StartSeconds field to given value.

### HasStartSeconds

`func (o *TranscriptWord) HasStartSeconds() bool`

HasStartSeconds returns a boolean if a field has been set.

### SetStartSecondsNil

`func (o *TranscriptWord) SetStartSecondsNil(b bool)`

 SetStartSecondsNil sets the value for StartSeconds to be an explicit nil

### UnsetStartSeconds
`func (o *TranscriptWord) UnsetStartSeconds()`

UnsetStartSeconds ensures that no value is present for StartSeconds, not even an explicit nil
### GetText

`func (o *TranscriptWord) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *TranscriptWord) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *TranscriptWord) SetText(v string)`

SetText sets Text field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


