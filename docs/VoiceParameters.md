# VoiceParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **NullableString** |  | [optional] 
**Language** | Pointer to **NullableString** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] 
**Name** | **string** |  | 
**NormalizeVolume** | Pointer to **NullableBool** | Level the sample&#39;s loudness before cloning. | [optional] 
**PreviewText** | Pointer to **NullableString** | Text the new voice reads once, returned as the voice&#39;s &#x60;preview&#x60; (billed as speech). | [optional] 
**RemoveBackgroundNoise** | Pointer to **NullableBool** |  | [optional] 

## Methods

### NewVoiceParameters

`func NewVoiceParameters(name string, ) *VoiceParameters`

NewVoiceParameters instantiates a new VoiceParameters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewVoiceParametersWithDefaults

`func NewVoiceParametersWithDefaults() *VoiceParameters`

NewVoiceParametersWithDefaults instantiates a new VoiceParameters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *VoiceParameters) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *VoiceParameters) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *VoiceParameters) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *VoiceParameters) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *VoiceParameters) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *VoiceParameters) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetLanguage

`func (o *VoiceParameters) GetLanguage() string`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *VoiceParameters) GetLanguageOk() (*string, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *VoiceParameters) SetLanguage(v string)`

SetLanguage sets Language field to given value.

### HasLanguage

`func (o *VoiceParameters) HasLanguage() bool`

HasLanguage returns a boolean if a field has been set.

### SetLanguageNil

`func (o *VoiceParameters) SetLanguageNil(b bool)`

 SetLanguageNil sets the value for Language to be an explicit nil

### UnsetLanguage
`func (o *VoiceParameters) UnsetLanguage()`

UnsetLanguage ensures that no value is present for Language, not even an explicit nil
### GetName

`func (o *VoiceParameters) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *VoiceParameters) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *VoiceParameters) SetName(v string)`

SetName sets Name field to given value.


### GetNormalizeVolume

`func (o *VoiceParameters) GetNormalizeVolume() bool`

GetNormalizeVolume returns the NormalizeVolume field if non-nil, zero value otherwise.

### GetNormalizeVolumeOk

`func (o *VoiceParameters) GetNormalizeVolumeOk() (*bool, bool)`

GetNormalizeVolumeOk returns a tuple with the NormalizeVolume field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNormalizeVolume

`func (o *VoiceParameters) SetNormalizeVolume(v bool)`

SetNormalizeVolume sets NormalizeVolume field to given value.

### HasNormalizeVolume

`func (o *VoiceParameters) HasNormalizeVolume() bool`

HasNormalizeVolume returns a boolean if a field has been set.

### SetNormalizeVolumeNil

`func (o *VoiceParameters) SetNormalizeVolumeNil(b bool)`

 SetNormalizeVolumeNil sets the value for NormalizeVolume to be an explicit nil

### UnsetNormalizeVolume
`func (o *VoiceParameters) UnsetNormalizeVolume()`

UnsetNormalizeVolume ensures that no value is present for NormalizeVolume, not even an explicit nil
### GetPreviewText

`func (o *VoiceParameters) GetPreviewText() string`

GetPreviewText returns the PreviewText field if non-nil, zero value otherwise.

### GetPreviewTextOk

`func (o *VoiceParameters) GetPreviewTextOk() (*string, bool)`

GetPreviewTextOk returns a tuple with the PreviewText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviewText

`func (o *VoiceParameters) SetPreviewText(v string)`

SetPreviewText sets PreviewText field to given value.

### HasPreviewText

`func (o *VoiceParameters) HasPreviewText() bool`

HasPreviewText returns a boolean if a field has been set.

### SetPreviewTextNil

`func (o *VoiceParameters) SetPreviewTextNil(b bool)`

 SetPreviewTextNil sets the value for PreviewText to be an explicit nil

### UnsetPreviewText
`func (o *VoiceParameters) UnsetPreviewText()`

UnsetPreviewText ensures that no value is present for PreviewText, not even an explicit nil
### GetRemoveBackgroundNoise

`func (o *VoiceParameters) GetRemoveBackgroundNoise() bool`

GetRemoveBackgroundNoise returns the RemoveBackgroundNoise field if non-nil, zero value otherwise.

### GetRemoveBackgroundNoiseOk

`func (o *VoiceParameters) GetRemoveBackgroundNoiseOk() (*bool, bool)`

GetRemoveBackgroundNoiseOk returns a tuple with the RemoveBackgroundNoise field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoveBackgroundNoise

`func (o *VoiceParameters) SetRemoveBackgroundNoise(v bool)`

SetRemoveBackgroundNoise sets RemoveBackgroundNoise field to given value.

### HasRemoveBackgroundNoise

`func (o *VoiceParameters) HasRemoveBackgroundNoise() bool`

HasRemoveBackgroundNoise returns a boolean if a field has been set.

### SetRemoveBackgroundNoiseNil

`func (o *VoiceParameters) SetRemoveBackgroundNoiseNil(b bool)`

 SetRemoveBackgroundNoiseNil sets the value for RemoveBackgroundNoise to be an explicit nil

### UnsetRemoveBackgroundNoise
`func (o *VoiceParameters) UnsetRemoveBackgroundNoise()`

UnsetRemoveBackgroundNoise ensures that no value is present for RemoveBackgroundNoise, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


