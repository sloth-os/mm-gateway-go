# TranscriptionOutput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DurationSeconds** | Pointer to **NullableFloat32** | The recording&#39;s length. | [optional] 
**Language** | Pointer to **NullableString** | The language spoken, as the provider detected or was told. | [optional] 
**Segments** | Pointer to [**[]TranscriptSegment**](TranscriptSegment.md) | With &#x60;timestamps&#x60; or &#x60;diarization&#x60;: the transcript in timed segments. | [optional] 
**Text** | **string** | The whole transcript. | 
**Words** | Pointer to [**[]TranscriptWord**](TranscriptWord.md) | With &#x60;timestamps: word&#x60;: each word, timed. | [optional] 

## Methods

### NewTranscriptionOutput

`func NewTranscriptionOutput(text string, ) *TranscriptionOutput`

NewTranscriptionOutput instantiates a new TranscriptionOutput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranscriptionOutputWithDefaults

`func NewTranscriptionOutputWithDefaults() *TranscriptionOutput`

NewTranscriptionOutputWithDefaults instantiates a new TranscriptionOutput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDurationSeconds

`func (o *TranscriptionOutput) GetDurationSeconds() float32`

GetDurationSeconds returns the DurationSeconds field if non-nil, zero value otherwise.

### GetDurationSecondsOk

`func (o *TranscriptionOutput) GetDurationSecondsOk() (*float32, bool)`

GetDurationSecondsOk returns a tuple with the DurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSeconds

`func (o *TranscriptionOutput) SetDurationSeconds(v float32)`

SetDurationSeconds sets DurationSeconds field to given value.

### HasDurationSeconds

`func (o *TranscriptionOutput) HasDurationSeconds() bool`

HasDurationSeconds returns a boolean if a field has been set.

### SetDurationSecondsNil

`func (o *TranscriptionOutput) SetDurationSecondsNil(b bool)`

 SetDurationSecondsNil sets the value for DurationSeconds to be an explicit nil

### UnsetDurationSeconds
`func (o *TranscriptionOutput) UnsetDurationSeconds()`

UnsetDurationSeconds ensures that no value is present for DurationSeconds, not even an explicit nil
### GetLanguage

`func (o *TranscriptionOutput) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *TranscriptionOutput) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *TranscriptionOutput) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *TranscriptionOutput) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *TranscriptionOutput) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *TranscriptionOutput) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetSegments

`func (o *TranscriptionOutput) GetSegments() []TranscriptSegment`

GetSegments returns the Segments field if non-nil, zero value otherwise.

### GetSegmentsOk

`func (o *TranscriptionOutput) GetSegmentsOk() (*[]TranscriptSegment, bool)`

GetSegmentsOk returns a tuple with the Segments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSegments

`func (o *TranscriptionOutput) SetSegments(v []TranscriptSegment)`

SetSegments sets Segments field to given value.

### HasSegments

`func (o *TranscriptionOutput) HasSegments() bool`

HasSegments returns a boolean if a field has been set.

### SetSegmentsNil

`func (o *TranscriptionOutput) SetSegmentsNil(b bool)`

 SetSegmentsNil sets the value for Segments to be an explicit nil

### UnsetSegments
`func (o *TranscriptionOutput) UnsetSegments()`

UnsetSegments ensures that no value is present for Segments, not even an explicit nil
### GetText

`func (o *TranscriptionOutput) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *TranscriptionOutput) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *TranscriptionOutput) SetText(v string)`

SetText sets Text field to given value.


### GetWords

`func (o *TranscriptionOutput) GetWords() []TranscriptWord`

GetWords returns the Words field if non-nil, zero value otherwise.

### GetWordsOk

`func (o *TranscriptionOutput) GetWordsOk() (*[]TranscriptWord, bool)`

GetWordsOk returns a tuple with the Words field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWords

`func (o *TranscriptionOutput) SetWords(v []TranscriptWord)`

SetWords sets Words field to given value.

### HasWords

`func (o *TranscriptionOutput) HasWords() bool`

HasWords returns a boolean if a field has been set.

### SetWordsNil

`func (o *TranscriptionOutput) SetWordsNil(b bool)`

 SetWordsNil sets the value for Words to be an explicit nil

### UnsetWords
`func (o *TranscriptionOutput) UnsetWords()`

UnsetWords ensures that no value is present for Words, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


