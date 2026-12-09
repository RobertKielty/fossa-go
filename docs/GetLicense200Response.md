# GetLicense200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LicenseId** | **string** | The license identifier, usually an SPDX ID | 
**Name** | Pointer to **string** | The license&#39;s display name | [optional] 
**Matches** | Pointer to **[]string** | Scanner signatures that resolve to this license | [optional] 
**CopyleftType** | Pointer to **string** | How the license&#39;s copyleft obligations propagate. Absent means not yet classified. | [optional] 
**IsRestricted** | Pointer to **bool** | Whether FOSSA reviewed the license as restricted (proprietary, non-commercial, source-available and similar). Absent means not reviewed. | [optional] 
**Classification** | Pointer to **string** | The policy-facing classification FOSSA derives for a license. The first matching rule wins: restricted when the license is reviewed as restricted, whatever its copyleft type; unclassified when it has no copyleft type; strong-copyleft for strong and network copyleft; weak-copyleft for file, library and linking-exception copyleft; permissive for a none copyleft type reviewed as not restricted; unclassified for a none copyleft type that has not been reviewed. | [optional] 

## Methods

### NewGetLicense200Response

`func NewGetLicense200Response(licenseId string, ) *GetLicense200Response`

NewGetLicense200Response instantiates a new GetLicense200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetLicense200ResponseWithDefaults

`func NewGetLicense200ResponseWithDefaults() *GetLicense200Response`

NewGetLicense200ResponseWithDefaults instantiates a new GetLicense200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLicenseId

`func (o *GetLicense200Response) GetLicenseId() string`

GetLicenseId returns the LicenseId field if non-nil, zero value otherwise.

### GetLicenseIdOk

`func (o *GetLicense200Response) GetLicenseIdOk() (*string, bool)`

GetLicenseIdOk returns a tuple with the LicenseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseId

`func (o *GetLicense200Response) SetLicenseId(v string)`

SetLicenseId sets LicenseId field to given value.


### GetName

`func (o *GetLicense200Response) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetLicense200Response) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetLicense200Response) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetLicense200Response) HasName() bool`

HasName returns a boolean if a field has been set.

### GetMatches

`func (o *GetLicense200Response) GetMatches() []string`

GetMatches returns the Matches field if non-nil, zero value otherwise.

### GetMatchesOk

`func (o *GetLicense200Response) GetMatchesOk() (*[]string, bool)`

GetMatchesOk returns a tuple with the Matches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatches

`func (o *GetLicense200Response) SetMatches(v []string)`

SetMatches sets Matches field to given value.

### HasMatches

`func (o *GetLicense200Response) HasMatches() bool`

HasMatches returns a boolean if a field has been set.

### GetCopyleftType

`func (o *GetLicense200Response) GetCopyleftType() string`

GetCopyleftType returns the CopyleftType field if non-nil, zero value otherwise.

### GetCopyleftTypeOk

`func (o *GetLicense200Response) GetCopyleftTypeOk() (*string, bool)`

GetCopyleftTypeOk returns a tuple with the CopyleftType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyleftType

`func (o *GetLicense200Response) SetCopyleftType(v string)`

SetCopyleftType sets CopyleftType field to given value.

### HasCopyleftType

`func (o *GetLicense200Response) HasCopyleftType() bool`

HasCopyleftType returns a boolean if a field has been set.

### GetIsRestricted

`func (o *GetLicense200Response) GetIsRestricted() bool`

GetIsRestricted returns the IsRestricted field if non-nil, zero value otherwise.

### GetIsRestrictedOk

`func (o *GetLicense200Response) GetIsRestrictedOk() (*bool, bool)`

GetIsRestrictedOk returns a tuple with the IsRestricted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsRestricted

`func (o *GetLicense200Response) SetIsRestricted(v bool)`

SetIsRestricted sets IsRestricted field to given value.

### HasIsRestricted

`func (o *GetLicense200Response) HasIsRestricted() bool`

HasIsRestricted returns a boolean if a field has been set.

### GetClassification

`func (o *GetLicense200Response) GetClassification() string`

GetClassification returns the Classification field if non-nil, zero value otherwise.

### GetClassificationOk

`func (o *GetLicense200Response) GetClassificationOk() (*string, bool)`

GetClassificationOk returns a tuple with the Classification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClassification

`func (o *GetLicense200Response) SetClassification(v string)`

SetClassification sets Classification field to given value.

### HasClassification

`func (o *GetLicense200Response) HasClassification() bool`

HasClassification returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


