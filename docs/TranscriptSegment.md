# TranscriptSegment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndSeconds** | Pointer to **NullableFloat32** |  | [optional] 
**Speaker** | Pointer to **NullableString** |  | [optional] 
**StartSeconds** | Pointer to **NullableFloat32** |  | [optional] 
**Text** | **string** |  | 

## Methods

### NewTranscriptSegment

`func NewTranscriptSegment(text string, ) *TranscriptSegment`

NewTranscriptSegment instantiates a new TranscriptSegment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranscriptSegmentWithDefaults

`func NewTranscriptSegmentWithDefaults() *TranscriptSegment`

NewTranscriptSegmentWithDefaults instantiates a new TranscriptSegment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEndSeconds

`func (o *TranscriptSegment) GetEndSeconds() float32`

GetEndSeconds returns the EndSeconds field if non-nil, zero value otherwise.

### GetEndSecondsOk

`func (o *TranscriptSegment) GetEndSecondsOk() (*float32, bool)`

GetEndSecondsOk returns a tuple with the EndSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndSeconds

`func (o *TranscriptSegment) SetEndSeconds(v float32)`

SetEndSeconds sets EndSeconds field to given value.

### HasEndSeconds

`func (o *TranscriptSegment) HasEndSeconds() bool`

HasEndSeconds returns a boolean if a field has been set.

### SetEndSecondsNil

`func (o *TranscriptSegment) SetEndSecondsNil(b bool)`

 SetEndSecondsNil sets the value for EndSeconds to be an explicit nil

### UnsetEndSeconds
`func (o *TranscriptSegment) UnsetEndSeconds()`

UnsetEndSeconds ensures that no value is present for EndSeconds, not even an explicit nil
### GetSpeaker

`func (o *TranscriptSegment) GetSpeaker() string`

GetSpeaker returns the Speaker field if non-nil, zero value otherwise.

### GetSpeakerOk

`func (o *TranscriptSegment) GetSpeakerOk() (*string, bool)`

GetSpeakerOk returns a tuple with the Speaker field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpeaker

`func (o *TranscriptSegment) SetSpeaker(v string)`

SetSpeaker sets Speaker field to given value.

### HasSpeaker

`func (o *TranscriptSegment) HasSpeaker() bool`

HasSpeaker returns a boolean if a field has been set.

### SetSpeakerNil

`func (o *TranscriptSegment) SetSpeakerNil(b bool)`

 SetSpeakerNil sets the value for Speaker to be an explicit nil

### UnsetSpeaker
`func (o *TranscriptSegment) UnsetSpeaker()`

UnsetSpeaker ensures that no value is present for Speaker, not even an explicit nil
### GetStartSeconds

`func (o *TranscriptSegment) GetStartSeconds() float32`

GetStartSeconds returns the StartSeconds field if non-nil, zero value otherwise.

### GetStartSecondsOk

`func (o *TranscriptSegment) GetStartSecondsOk() (*float32, bool)`

GetStartSecondsOk returns a tuple with the StartSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartSeconds

`func (o *TranscriptSegment) SetStartSeconds(v float32)`

SetStartSeconds sets StartSeconds field to given value.

### HasStartSeconds

`func (o *TranscriptSegment) HasStartSeconds() bool`

HasStartSeconds returns a boolean if a field has been set.

### SetStartSecondsNil

`func (o *TranscriptSegment) SetStartSecondsNil(b bool)`

 SetStartSecondsNil sets the value for StartSeconds to be an explicit nil

### UnsetStartSeconds
`func (o *TranscriptSegment) UnsetStartSeconds()`

UnsetStartSeconds ensures that no value is present for StartSeconds, not even an explicit nil
### GetText

`func (o *TranscriptSegment) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *TranscriptSegment) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *TranscriptSegment) SetText(v string)`

SetText sets Text field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


