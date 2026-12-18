# TranscriptionParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Diarization** | Pointer to **NullableBool** | Label each segment (and word) with its speaker (&#x60;speaker_0&#x60;, &#x60;speaker_1&#x60;, ...). | [optional] 
**Keyterms** | Pointer to **[]string** | Words and phrases to recognize: names, products, jargon. | [optional] 
**Language** | Pointer to **NullableString** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] 
**MaxSpeakers** | Pointer to **NullableInt32** | The most speakers to tell apart; needs &#x60;diarization&#x60;. | [optional] 
**Prompt** | Pointer to **NullableString** | Context for the transcript: the topic, names and their spelling, or the style to follow. | [optional] 
**Timestamps** | Pointer to **NullableString** | &#x60;segment&#x60;: the transcript in timed segments; &#x60;word&#x60;: timed segments and words. | [optional] 

## Methods

### NewTranscriptionParameters

`func NewTranscriptionParameters() *TranscriptionParameters`

NewTranscriptionParameters instantiates a new TranscriptionParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranscriptionParametersWithDefaults

`func NewTranscriptionParametersWithDefaults() *TranscriptionParameters`

NewTranscriptionParametersWithDefaults instantiates a new TranscriptionParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDiarization

`func (o *TranscriptionParameters) GetDiarization() bool`

GetDiarization returns the Diarization field if non-nil, zero value otherwise.

### GetDiarizationOk

`func (o *TranscriptionParameters) GetDiarizationOk() (*bool, bool)`

GetDiarizationOk returns a tuple with the Diarization field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiarization

`func (o *TranscriptionParameters) SetDiarization(v bool)`

SetDiarization sets Diarization field to given value.

### HasDiarization

`func (o *TranscriptionParameters) HasDiarization() bool`

HasDiarization returns a boolean if a field has been set.

### SetDiarizationNil

`func (o *TranscriptionParameters) SetDiarizationNil(b bool)`

 SetDiarizationNil sets the value for Diarization to be an explicit nil

### UnsetDiarization
`func (o *TranscriptionParameters) UnsetDiarization()`

UnsetDiarization ensures that no value is present for Diarization, not even an explicit nil
### GetKeyterms

`func (o *TranscriptionParameters) GetKeyterms() []string`

GetKeyterms returns the Keyterms field if non-nil, zero value otherwise.

### GetKeytermsOk

`func (o *TranscriptionParameters) GetKeytermsOk() (*[]string, bool)`

GetKeytermsOk returns a tuple with the Keyterms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyterms

`func (o *TranscriptionParameters) SetKeyterms(v []string)`

SetKeyterms sets Keyterms field to given value.

### HasKeyterms

`func (o *TranscriptionParameters) HasKeyterms() bool`

HasKeyterms returns a boolean if a field has been set.

### SetKeytermsNil

`func (o *TranscriptionParameters) SetKeytermsNil(b bool)`

 SetKeytermsNil sets the value for Keyterms to be an explicit nil

### UnsetKeyterms
`func (o *TranscriptionParameters) UnsetKeyterms()`

UnsetKeyterms ensures that no value is present for Keyterms, not even an explicit nil
### GetLanguage

`func (o *TranscriptionParameters) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *TranscriptionParameters) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *TranscriptionParameters) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *TranscriptionParameters) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *TranscriptionParameters) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *TranscriptionParameters) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetMaxSpeakers

`func (o *TranscriptionParameters) GetMaxSpeakers() int32`

GetMaxSpeakers returns the MaxSpeakers field if non-nil, zero value otherwise.

### GetMaxSpeakersOk

`func (o *TranscriptionParameters) GetMaxSpeakersOk() (*int32, bool)`

GetMaxSpeakersOk returns a tuple with the MaxSpeakers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxSpeakers

`func (o *TranscriptionParameters) SetMaxSpeakers(v int32)`

SetMaxSpeakers sets MaxSpeakers field to given value.

### HasMaxSpeakers

`func (o *TranscriptionParameters) HasMaxSpeakers() bool`

HasMaxSpeakers returns a boolean if a field has been set.

### SetMaxSpeakersNil

`func (o *TranscriptionParameters) SetMaxSpeakersNil(b bool)`

 SetMaxSpeakersNil sets the value for MaxSpeakers to be an explicit nil

### UnsetMaxSpeakers
`func (o *TranscriptionParameters) UnsetMaxSpeakers()`

UnsetMaxSpeakers ensures that no value is present for MaxSpeakers, not even an explicit nil
### GetPrompt

`func (o *TranscriptionParameters) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *TranscriptionParameters) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *TranscriptionParameters) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.

### HasPrompt

`func (o *TranscriptionParameters) HasPrompt() bool`

HasPrompt returns a boolean if a field has been set.

### SetPromptNil

`func (o *TranscriptionParameters) SetPromptNil(b bool)`

 SetPromptNil sets the value for Prompt to be an explicit nil

### UnsetPrompt
`func (o *TranscriptionParameters) UnsetPrompt()`

UnsetPrompt ensures that no value is present for Prompt, not even an explicit nil
### GetTimestamps

`func (o *TranscriptionParameters) GetTimestamps() string`

GetTimestamps returns the Timestamps field if non-nil, zero value otherwise.

### GetTimestampsOk

`func (o *TranscriptionParameters) GetTimestampsOk() (*string, bool)`

GetTimestampsOk returns a tuple with the Timestamps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamps

`func (o *TranscriptionParameters) SetTimestamps(v string)`

SetTimestamps sets Timestamps field to given value.

### HasTimestamps

`func (o *TranscriptionParameters) HasTimestamps() bool`

HasTimestamps returns a boolean if a field has been set.

### SetTimestampsNil

`func (o *TranscriptionParameters) SetTimestampsNil(b bool)`

 SetTimestampsNil sets the value for Timestamps to be an explicit nil

### UnsetTimestamps
`func (o *TranscriptionParameters) UnsetTimestamps()`

UnsetTimestamps ensures that no value is present for Timestamps, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


