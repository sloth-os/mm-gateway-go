# Usage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cost** | Pointer to **NullableFloat32** |  | [optional] 
**CostSource** | Pointer to **NullableString** | &#x60;provider&#x60;: the provider reported the cost; &#x60;usage&#x60;: what the task reports it made (a video&#39;s seconds, and the seconds of input video it read) at the model&#39;s list price for its size; &#x60;estimate&#x60;: the routing estimate. | [optional] 
**Currency** | Pointer to **NullableString** |  | [optional] 
**DurationSeconds** | Pointer to **NullableFloat32** |  | [optional] 
**InputCharacters** | Pointer to **NullableInt32** |  | [optional] 
**InputDurationSeconds** | Pointer to **NullableFloat32** |  | [optional] 
**InputTokens** | Pointer to **NullableInt32** |  | [optional] 
**OutputCount** | Pointer to **NullableInt32** |  | [optional] 
**OutputTokens** | Pointer to **NullableInt32** |  | [optional] 
**TotalTokens** | Pointer to **NullableInt32** |  | [optional] 

## Methods

### NewUsage

`func NewUsage() *Usage`

NewUsage instantiates a new Usage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUsageWithDefaults

`func NewUsageWithDefaults() *Usage`

NewUsageWithDefaults instantiates a new Usage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCost

`func (o *Usage) GetCost() float32`

GetCost returns the Cost field if non-nil, zero value otherwise.

### GetCostOk

`func (o *Usage) GetCostOk() (*float32, bool)`

GetCostOk returns a tuple with the Cost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCost

`func (o *Usage) SetCost(v float32)`

SetCost sets Cost field to given value.

### HasCost

`func (o *Usage) HasCost() bool`

HasCost returns a boolean if a field has been set.

### SetCostNil

`func (o *Usage) SetCostNil(b bool)`

 SetCostNil sets the value for Cost to be an explicit nil

### UnsetCost
`func (o *Usage) UnsetCost()`

UnsetCost ensures that no value is present for Cost, not even an explicit nil
### GetCostSource

`func (o *Usage) GetCostSource() string`

GetCostSource returns the CostSource field if non-nil, zero value otherwise.

### GetCostSourceOk

`func (o *Usage) GetCostSourceOk() (*string, bool)`

GetCostSourceOk returns a tuple with the CostSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCostSource

`func (o *Usage) SetCostSource(v string)`

SetCostSource sets CostSource field to given value.

### HasCostSource

`func (o *Usage) HasCostSource() bool`

HasCostSource returns a boolean if a field has been set.

### SetCostSourceNil

`func (o *Usage) SetCostSourceNil(b bool)`

 SetCostSourceNil sets the value for CostSource to be an explicit nil

### UnsetCostSource
`func (o *Usage) UnsetCostSource()`

UnsetCostSource ensures that no value is present for CostSource, not even an explicit nil
### GetCurrency

`func (o *Usage) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *Usage) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *Usage) SetCurrency(v string)`

SetCurrency sets Currency field to given value.

### HasCurrency

`func (o *Usage) HasCurrency() bool`

HasCurrency returns a boolean if a field has been set.

### SetCurrencyNil

`func (o *Usage) SetCurrencyNil(b bool)`

 SetCurrencyNil sets the value for Currency to be an explicit nil

### UnsetCurrency
`func (o *Usage) UnsetCurrency()`

UnsetCurrency ensures that no value is present for Currency, not even an explicit nil
### GetDurationSeconds

`func (o *Usage) GetDurationSeconds() float32`

GetDurationSeconds returns the DurationSeconds field if non-nil, zero value otherwise.

### GetDurationSecondsOk

`func (o *Usage) GetDurationSecondsOk() (*float32, bool)`

GetDurationSecondsOk returns a tuple with the DurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSeconds

`func (o *Usage) SetDurationSeconds(v float32)`

SetDurationSeconds sets DurationSeconds field to given value.

### HasDurationSeconds

`func (o *Usage) HasDurationSeconds() bool`

HasDurationSeconds returns a boolean if a field has been set.

### SetDurationSecondsNil

`func (o *Usage) SetDurationSecondsNil(b bool)`

 SetDurationSecondsNil sets the value for DurationSeconds to be an explicit nil

### UnsetDurationSeconds
`func (o *Usage) UnsetDurationSeconds()`

UnsetDurationSeconds ensures that no value is present for DurationSeconds, not even an explicit nil
### GetInputCharacters

`func (o *Usage) GetInputCharacters() int32`

GetInputCharacters returns the InputCharacters field if non-nil, zero value otherwise.

### GetInputCharactersOk

`func (o *Usage) GetInputCharactersOk() (*int32, bool)`

GetInputCharactersOk returns a tuple with the InputCharacters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputCharacters

`func (o *Usage) SetInputCharacters(v int32)`

SetInputCharacters sets InputCharacters field to given value.

### HasInputCharacters

`func (o *Usage) HasInputCharacters() bool`

HasInputCharacters returns a boolean if a field has been set.

### SetInputCharactersNil

`func (o *Usage) SetInputCharactersNil(b bool)`

 SetInputCharactersNil sets the value for InputCharacters to be an explicit nil

### UnsetInputCharacters
`func (o *Usage) UnsetInputCharacters()`

UnsetInputCharacters ensures that no value is present for InputCharacters, not even an explicit nil
### GetInputDurationSeconds

`func (o *Usage) GetInputDurationSeconds() float32`

GetInputDurationSeconds returns the InputDurationSeconds field if non-nil, zero value otherwise.

### GetInputDurationSecondsOk

`func (o *Usage) GetInputDurationSecondsOk() (*float32, bool)`

GetInputDurationSecondsOk returns a tuple with the InputDurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputDurationSeconds

`func (o *Usage) SetInputDurationSeconds(v float32)`

SetInputDurationSeconds sets InputDurationSeconds field to given value.

### HasInputDurationSeconds

`func (o *Usage) HasInputDurationSeconds() bool`

HasInputDurationSeconds returns a boolean if a field has been set.

### SetInputDurationSecondsNil

`func (o *Usage) SetInputDurationSecondsNil(b bool)`

 SetInputDurationSecondsNil sets the value for InputDurationSeconds to be an explicit nil

### UnsetInputDurationSeconds
`func (o *Usage) UnsetInputDurationSeconds()`

UnsetInputDurationSeconds ensures that no value is present for InputDurationSeconds, not even an explicit nil
### GetInputTokens

`func (o *Usage) GetInputTokens() int32`

GetInputTokens returns the InputTokens field if non-nil, zero value otherwise.

### GetInputTokensOk

`func (o *Usage) GetInputTokensOk() (*int32, bool)`

GetInputTokensOk returns a tuple with the InputTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInputTokens

`func (o *Usage) SetInputTokens(v int32)`

SetInputTokens sets InputTokens field to given value.

### HasInputTokens

`func (o *Usage) HasInputTokens() bool`

HasInputTokens returns a boolean if a field has been set.

### SetInputTokensNil

`func (o *Usage) SetInputTokensNil(b bool)`

 SetInputTokensNil sets the value for InputTokens to be an explicit nil

### UnsetInputTokens
`func (o *Usage) UnsetInputTokens()`

UnsetInputTokens ensures that no value is present for InputTokens, not even an explicit nil
### GetOutputCount

`func (o *Usage) GetOutputCount() int32`

GetOutputCount returns the OutputCount field if non-nil, zero value otherwise.

### GetOutputCountOk

`func (o *Usage) GetOutputCountOk() (*int32, bool)`

GetOutputCountOk returns a tuple with the OutputCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputCount

`func (o *Usage) SetOutputCount(v int32)`

SetOutputCount sets OutputCount field to given value.

### HasOutputCount

`func (o *Usage) HasOutputCount() bool`

HasOutputCount returns a boolean if a field has been set.

### SetOutputCountNil

`func (o *Usage) SetOutputCountNil(b bool)`

 SetOutputCountNil sets the value for OutputCount to be an explicit nil

### UnsetOutputCount
`func (o *Usage) UnsetOutputCount()`

UnsetOutputCount ensures that no value is present for OutputCount, not even an explicit nil
### GetOutputTokens

`func (o *Usage) GetOutputTokens() int32`

GetOutputTokens returns the OutputTokens field if non-nil, zero value otherwise.

### GetOutputTokensOk

`func (o *Usage) GetOutputTokensOk() (*int32, bool)`

GetOutputTokensOk returns a tuple with the OutputTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutputTokens

`func (o *Usage) SetOutputTokens(v int32)`

SetOutputTokens sets OutputTokens field to given value.

### HasOutputTokens

`func (o *Usage) HasOutputTokens() bool`

HasOutputTokens returns a boolean if a field has been set.

### SetOutputTokensNil

`func (o *Usage) SetOutputTokensNil(b bool)`

 SetOutputTokensNil sets the value for OutputTokens to be an explicit nil

### UnsetOutputTokens
`func (o *Usage) UnsetOutputTokens()`

UnsetOutputTokens ensures that no value is present for OutputTokens, not even an explicit nil
### GetTotalTokens

`func (o *Usage) GetTotalTokens() int32`

GetTotalTokens returns the TotalTokens field if non-nil, zero value otherwise.

### GetTotalTokensOk

`func (o *Usage) GetTotalTokensOk() (*int32, bool)`

GetTotalTokensOk returns a tuple with the TotalTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalTokens

`func (o *Usage) SetTotalTokens(v int32)`

SetTotalTokens sets TotalTokens field to given value.

### HasTotalTokens

`func (o *Usage) HasTotalTokens() bool`

HasTotalTokens returns a boolean if a field has been set.

### SetTotalTokensNil

`func (o *Usage) SetTotalTokensNil(b bool)`

 SetTotalTokensNil sets the value for TotalTokens to be an explicit nil

### UnsetTotalTokens
`func (o *Usage) UnsetTotalTokens()`

UnsetTotalTokens ensures that no value is present for TotalTokens, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


