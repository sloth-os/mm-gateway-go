# VoiceDesignParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Language** | Pointer to **NullableString** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] 
**Name** | **string** |  | 
**PreviewText** | Pointer to **NullableString** | What the designed voice reads in its preview. MiniMax (up to 500 characters) and DashScope (15-200) require it, ElevenLabs takes 100-1,000 and Fish Audio up to 150 or writes its own, and Gemini writes its own and accepts none. | [optional] 

## Methods

### NewVoiceDesignParameters

`func NewVoiceDesignParameters(name string, ) *VoiceDesignParameters`

NewVoiceDesignParameters instantiates a new VoiceDesignParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVoiceDesignParametersWithDefaults

`func NewVoiceDesignParametersWithDefaults() *VoiceDesignParameters`

NewVoiceDesignParametersWithDefaults instantiates a new VoiceDesignParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLanguage

`func (o *VoiceDesignParameters) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *VoiceDesignParameters) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *VoiceDesignParameters) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *VoiceDesignParameters) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *VoiceDesignParameters) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *VoiceDesignParameters) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetName

`func (o *VoiceDesignParameters) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *VoiceDesignParameters) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *VoiceDesignParameters) SetName(v string)`

SetName sets Name field to given value.


### GetPreviewText

`func (o *VoiceDesignParameters) GetPreviewText() string`

GetPreviewText returns the PreviewText field if non-nil, zero value otherwise.

### GetPreviewTextOk

`func (o *VoiceDesignParameters) GetPreviewTextOk() (*string, bool)`

GetPreviewTextOk returns a tuple with the PreviewText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewText

`func (o *VoiceDesignParameters) SetPreviewText(v string)`

SetPreviewText sets PreviewText field to given value.

### HasPreviewText

`func (o *VoiceDesignParameters) HasPreviewText() bool`

HasPreviewText returns a boolean if a field has been set.

### SetPreviewTextNil

`func (o *VoiceDesignParameters) SetPreviewTextNil(b bool)`

 SetPreviewTextNil sets the value for PreviewText to be an explicit nil

### UnsetPreviewText
`func (o *VoiceDesignParameters) UnsetPreviewText()`

UnsetPreviewText ensures that no value is present for PreviewText, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


