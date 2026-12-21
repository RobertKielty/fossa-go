# GetIssueExceptions200ResponseExceptionsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int32** |  | [optional] 
**IgnoreScope** | Pointer to **string** |  | [optional] 
**PackageScope** | Pointer to **string** |  | [optional] 
**IssueCategory** | Pointer to **string** |  | [optional] 
**ExceptionUserProjectId** | Pointer to **string** |  | [optional] 
**ExceptionUserReleaseGroupId** | Pointer to **int32** |  | [optional] 
**ExceptionUserPolicyId** | Pointer to **int32** |  | [optional] 
**ProjectTitle** | Pointer to **string** |  | [optional] 
**DependencyProjectLocator** | Pointer to **string** |  | [optional] 
**DependencyRevisionLocator** | Pointer to **string** |  | [optional] 
**DependencyTitle** | Pointer to **string** |  | [optional] 
**ExceptionTitle** | Pointer to **string** |  | [optional] 
**Note** | Pointer to **string** |  | [optional] 
**CreatedBy** | Pointer to **string** |  | [optional] 
**Reason** | Pointer to **string** |  | [optional] 
**PolicyTitle** | Pointer to **string** |  | [optional] 
**PackageLabel** | Pointer to **string** |  | [optional] 
**ExpiresAfter** | Pointer to **string** |  | [optional] 
**IsExpired** | Pointer to **bool** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**UpdatedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewGetIssueExceptions200ResponseExceptionsInner

`func NewGetIssueExceptions200ResponseExceptionsInner() *GetIssueExceptions200ResponseExceptionsInner`

NewGetIssueExceptions200ResponseExceptionsInner instantiates a new GetIssueExceptions200ResponseExceptionsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetIssueExceptions200ResponseExceptionsInnerWithDefaults

`func NewGetIssueExceptions200ResponseExceptionsInnerWithDefaults() *GetIssueExceptions200ResponseExceptionsInner`

NewGetIssueExceptions200ResponseExceptionsInnerWithDefaults instantiates a new GetIssueExceptions200ResponseExceptionsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIgnoreScope

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIgnoreScope() string`

GetIgnoreScope returns the IgnoreScope field if non-nil, zero value otherwise.

### GetIgnoreScopeOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIgnoreScopeOk() (*string, bool)`

GetIgnoreScopeOk returns a tuple with the IgnoreScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIgnoreScope

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetIgnoreScope(v string)`

SetIgnoreScope sets IgnoreScope field to given value.

### HasIgnoreScope

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasIgnoreScope() bool`

HasIgnoreScope returns a boolean if a field has been set.

### GetPackageScope

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetPackageScope() string`

GetPackageScope returns the PackageScope field if non-nil, zero value otherwise.

### GetPackageScopeOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetPackageScopeOk() (*string, bool)`

GetPackageScopeOk returns a tuple with the PackageScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageScope

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetPackageScope(v string)`

SetPackageScope sets PackageScope field to given value.

### HasPackageScope

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasPackageScope() bool`

HasPackageScope returns a boolean if a field has been set.

### GetIssueCategory

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIssueCategory() string`

GetIssueCategory returns the IssueCategory field if non-nil, zero value otherwise.

### GetIssueCategoryOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIssueCategoryOk() (*string, bool)`

GetIssueCategoryOk returns a tuple with the IssueCategory field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssueCategory

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetIssueCategory(v string)`

SetIssueCategory sets IssueCategory field to given value.

### HasIssueCategory

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasIssueCategory() bool`

HasIssueCategory returns a boolean if a field has been set.

### GetExceptionUserProjectId

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionUserProjectId() string`

GetExceptionUserProjectId returns the ExceptionUserProjectId field if non-nil, zero value otherwise.

### GetExceptionUserProjectIdOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionUserProjectIdOk() (*string, bool)`

GetExceptionUserProjectIdOk returns a tuple with the ExceptionUserProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptionUserProjectId

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetExceptionUserProjectId(v string)`

SetExceptionUserProjectId sets ExceptionUserProjectId field to given value.

### HasExceptionUserProjectId

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasExceptionUserProjectId() bool`

HasExceptionUserProjectId returns a boolean if a field has been set.

### GetExceptionUserReleaseGroupId

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionUserReleaseGroupId() int32`

GetExceptionUserReleaseGroupId returns the ExceptionUserReleaseGroupId field if non-nil, zero value otherwise.

### GetExceptionUserReleaseGroupIdOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionUserReleaseGroupIdOk() (*int32, bool)`

GetExceptionUserReleaseGroupIdOk returns a tuple with the ExceptionUserReleaseGroupId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptionUserReleaseGroupId

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetExceptionUserReleaseGroupId(v int32)`

SetExceptionUserReleaseGroupId sets ExceptionUserReleaseGroupId field to given value.

### HasExceptionUserReleaseGroupId

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasExceptionUserReleaseGroupId() bool`

HasExceptionUserReleaseGroupId returns a boolean if a field has been set.

### GetExceptionUserPolicyId

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionUserPolicyId() int32`

GetExceptionUserPolicyId returns the ExceptionUserPolicyId field if non-nil, zero value otherwise.

### GetExceptionUserPolicyIdOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionUserPolicyIdOk() (*int32, bool)`

GetExceptionUserPolicyIdOk returns a tuple with the ExceptionUserPolicyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptionUserPolicyId

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetExceptionUserPolicyId(v int32)`

SetExceptionUserPolicyId sets ExceptionUserPolicyId field to given value.

### HasExceptionUserPolicyId

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasExceptionUserPolicyId() bool`

HasExceptionUserPolicyId returns a boolean if a field has been set.

### GetProjectTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetProjectTitle() string`

GetProjectTitle returns the ProjectTitle field if non-nil, zero value otherwise.

### GetProjectTitleOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetProjectTitleOk() (*string, bool)`

GetProjectTitleOk returns a tuple with the ProjectTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetProjectTitle(v string)`

SetProjectTitle sets ProjectTitle field to given value.

### HasProjectTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasProjectTitle() bool`

HasProjectTitle returns a boolean if a field has been set.

### GetDependencyProjectLocator

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetDependencyProjectLocator() string`

GetDependencyProjectLocator returns the DependencyProjectLocator field if non-nil, zero value otherwise.

### GetDependencyProjectLocatorOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetDependencyProjectLocatorOk() (*string, bool)`

GetDependencyProjectLocatorOk returns a tuple with the DependencyProjectLocator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependencyProjectLocator

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetDependencyProjectLocator(v string)`

SetDependencyProjectLocator sets DependencyProjectLocator field to given value.

### HasDependencyProjectLocator

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasDependencyProjectLocator() bool`

HasDependencyProjectLocator returns a boolean if a field has been set.

### GetDependencyRevisionLocator

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetDependencyRevisionLocator() string`

GetDependencyRevisionLocator returns the DependencyRevisionLocator field if non-nil, zero value otherwise.

### GetDependencyRevisionLocatorOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetDependencyRevisionLocatorOk() (*string, bool)`

GetDependencyRevisionLocatorOk returns a tuple with the DependencyRevisionLocator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependencyRevisionLocator

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetDependencyRevisionLocator(v string)`

SetDependencyRevisionLocator sets DependencyRevisionLocator field to given value.

### HasDependencyRevisionLocator

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasDependencyRevisionLocator() bool`

HasDependencyRevisionLocator returns a boolean if a field has been set.

### GetDependencyTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetDependencyTitle() string`

GetDependencyTitle returns the DependencyTitle field if non-nil, zero value otherwise.

### GetDependencyTitleOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetDependencyTitleOk() (*string, bool)`

GetDependencyTitleOk returns a tuple with the DependencyTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependencyTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetDependencyTitle(v string)`

SetDependencyTitle sets DependencyTitle field to given value.

### HasDependencyTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasDependencyTitle() bool`

HasDependencyTitle returns a boolean if a field has been set.

### GetExceptionTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionTitle() string`

GetExceptionTitle returns the ExceptionTitle field if non-nil, zero value otherwise.

### GetExceptionTitleOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExceptionTitleOk() (*string, bool)`

GetExceptionTitleOk returns a tuple with the ExceptionTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExceptionTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetExceptionTitle(v string)`

SetExceptionTitle sets ExceptionTitle field to given value.

### HasExceptionTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasExceptionTitle() bool`

HasExceptionTitle returns a boolean if a field has been set.

### GetNote

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasNote() bool`

HasNote returns a boolean if a field has been set.

### GetCreatedBy

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.

### HasCreatedBy

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasCreatedBy() bool`

HasCreatedBy returns a boolean if a field has been set.

### GetReason

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetPolicyTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetPolicyTitle() string`

GetPolicyTitle returns the PolicyTitle field if non-nil, zero value otherwise.

### GetPolicyTitleOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetPolicyTitleOk() (*string, bool)`

GetPolicyTitleOk returns a tuple with the PolicyTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetPolicyTitle(v string)`

SetPolicyTitle sets PolicyTitle field to given value.

### HasPolicyTitle

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasPolicyTitle() bool`

HasPolicyTitle returns a boolean if a field has been set.

### GetPackageLabel

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetPackageLabel() string`

GetPackageLabel returns the PackageLabel field if non-nil, zero value otherwise.

### GetPackageLabelOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetPackageLabelOk() (*string, bool)`

GetPackageLabelOk returns a tuple with the PackageLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPackageLabel

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetPackageLabel(v string)`

SetPackageLabel sets PackageLabel field to given value.

### HasPackageLabel

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasPackageLabel() bool`

HasPackageLabel returns a boolean if a field has been set.

### GetExpiresAfter

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExpiresAfter() string`

GetExpiresAfter returns the ExpiresAfter field if non-nil, zero value otherwise.

### GetExpiresAfterOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetExpiresAfterOk() (*string, bool)`

GetExpiresAfterOk returns a tuple with the ExpiresAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAfter

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetExpiresAfter(v string)`

SetExpiresAfter sets ExpiresAfter field to given value.

### HasExpiresAfter

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasExpiresAfter() bool`

HasExpiresAfter returns a boolean if a field has been set.

### GetIsExpired

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIsExpired() bool`

GetIsExpired returns the IsExpired field if non-nil, zero value otherwise.

### GetIsExpiredOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetIsExpiredOk() (*bool, bool)`

GetIsExpiredOk returns a tuple with the IsExpired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsExpired

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetIsExpired(v bool)`

SetIsExpired sets IsExpired field to given value.

### HasIsExpired

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasIsExpired() bool`

HasIsExpired returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *GetIssueExceptions200ResponseExceptionsInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *GetIssueExceptions200ResponseExceptionsInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *GetIssueExceptions200ResponseExceptionsInner) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


