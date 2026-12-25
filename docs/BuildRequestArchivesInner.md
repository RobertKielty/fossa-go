# BuildRequestArchivesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PackageSpec** | **string** | The package spec used to request the signed upload URL. | 
**Revision** | **string** | The revision used to request the signed upload URL. | 
**Description** | Pointer to **string** | The description of the archive. | [optional] 
**ProjectURL** | Pointer to **string** | The homepage of the archive. | [optional] 

## Methods

### NewBuildRequestArchivesInner

`func NewBuildRequestArchivesInner(packageSpec string, revision string, ) *BuildRequestArchivesInner`

NewBuildRequestArchivesInner instantiates a new BuildRequestArchivesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildRequestArchivesInnerWithDefaults

`func NewBuildRequestArchivesInnerWithDefaults() *BuildRequestArchivesInner`

NewBuildRequestArchivesInnerWithDefaults instantiates a new BuildRequestArchivesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPackageSpec

`func (o *BuildRequestArchivesInner) GetPackageSpec() string`

GetPackageSpec returns the PackageSpec field if non-nil, zero value otherwise.

### GetPackageSpecOk

`func (o *BuildRequestArchivesInner) GetPackageSpecOk() (*string, bool)`

GetPackageSpecOk returns a tuple with the PackageSpec field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageSpec

`func (o *BuildRequestArchivesInner) SetPackageSpec(v string)`

SetPackageSpec sets PackageSpec field to given value.


### GetRevision

`func (o *BuildRequestArchivesInner) GetRevision() string`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *BuildRequestArchivesInner) GetRevisionOk() (*string, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *BuildRequestArchivesInner) SetRevision(v string)`

SetRevision sets Revision field to given value.


### GetDescription

`func (o *BuildRequestArchivesInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BuildRequestArchivesInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BuildRequestArchivesInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BuildRequestArchivesInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetProjectURL

`func (o *BuildRequestArchivesInner) GetProjectURL() string`

GetProjectURL returns the ProjectURL field if non-nil, zero value otherwise.

### GetProjectURLOk

`func (o *BuildRequestArchivesInner) GetProjectURLOk() (*string, bool)`

GetProjectURLOk returns a tuple with the ProjectURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectURL

`func (o *BuildRequestArchivesInner) SetProjectURL(v string)`

SetProjectURL sets ProjectURL field to given value.

### HasProjectURL

`func (o *BuildRequestArchivesInner) HasProjectURL() bool`

HasProjectURL returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


