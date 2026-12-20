# CreateIssueDispute200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**CreatedBy** | **int32** |  | 
**CreatedAt** | **time.Time** |  | 
**LicenseId** | **string** |  | 
**DisputedIssueId** | **int32** |  | 
**Reason** | **string** |  | 
**Comment** | **NullableString** |  | 
**ResolvedAt** | **NullableTime** |  | 
**ResolvedBy** | **NullableInt32** |  | 

## Methods

### NewCreateIssueDispute200Response

`func NewCreateIssueDispute200Response(id int32, createdBy int32, createdAt time.Time, licenseId string, disputedIssueId int32, reason string, comment NullableString, resolvedAt NullableTime, resolvedBy NullableInt32, ) *CreateIssueDispute200Response`

NewCreateIssueDispute200Response instantiates a new CreateIssueDispute200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateIssueDispute200ResponseWithDefaults

`func NewCreateIssueDispute200ResponseWithDefaults() *CreateIssueDispute200Response`

NewCreateIssueDispute200ResponseWithDefaults instantiates a new CreateIssueDispute200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreateIssueDispute200Response) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreateIssueDispute200Response) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreateIssueDispute200Response) SetId(v int32)`

SetId sets Id field to given value.


### GetCreatedBy

`func (o *CreateIssueDispute200Response) GetCreatedBy() int32`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *CreateIssueDispute200Response) GetCreatedByOk() (*int32, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *CreateIssueDispute200Response) SetCreatedBy(v int32)`

SetCreatedBy sets CreatedBy field to given value.


### GetCreatedAt

`func (o *CreateIssueDispute200Response) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreateIssueDispute200Response) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreateIssueDispute200Response) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetLicenseId

`func (o *CreateIssueDispute200Response) GetLicenseId() string`

GetLicenseId returns the LicenseId field if non-nil, zero value otherwise.

### GetLicenseIdOk

`func (o *CreateIssueDispute200Response) GetLicenseIdOk() (*string, bool)`

GetLicenseIdOk returns a tuple with the LicenseId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicenseId

`func (o *CreateIssueDispute200Response) SetLicenseId(v string)`

SetLicenseId sets LicenseId field to given value.


### GetDisputedIssueId

`func (o *CreateIssueDispute200Response) GetDisputedIssueId() int32`

GetDisputedIssueId returns the DisputedIssueId field if non-nil, zero value otherwise.

### GetDisputedIssueIdOk

`func (o *CreateIssueDispute200Response) GetDisputedIssueIdOk() (*int32, bool)`

GetDisputedIssueIdOk returns a tuple with the DisputedIssueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisputedIssueId

`func (o *CreateIssueDispute200Response) SetDisputedIssueId(v int32)`

SetDisputedIssueId sets DisputedIssueId field to given value.


### GetReason

`func (o *CreateIssueDispute200Response) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *CreateIssueDispute200Response) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *CreateIssueDispute200Response) SetReason(v string)`

SetReason sets Reason field to given value.


### GetComment

`func (o *CreateIssueDispute200Response) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *CreateIssueDispute200Response) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *CreateIssueDispute200Response) SetComment(v string)`

SetComment sets Comment field to given value.


### SetCommentNil

`func (o *CreateIssueDispute200Response) SetCommentNil(b bool)`

 SetCommentNil sets the value for Comment to be an explicit nil

### UnsetComment
`func (o *CreateIssueDispute200Response) UnsetComment()`

UnsetComment ensures that no value is present for Comment, not even an explicit nil
### GetResolvedAt

`func (o *CreateIssueDispute200Response) GetResolvedAt() time.Time`

GetResolvedAt returns the ResolvedAt field if non-nil, zero value otherwise.

### GetResolvedAtOk

`func (o *CreateIssueDispute200Response) GetResolvedAtOk() (*time.Time, bool)`

GetResolvedAtOk returns a tuple with the ResolvedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedAt

`func (o *CreateIssueDispute200Response) SetResolvedAt(v time.Time)`

SetResolvedAt sets ResolvedAt field to given value.


### SetResolvedAtNil

`func (o *CreateIssueDispute200Response) SetResolvedAtNil(b bool)`

 SetResolvedAtNil sets the value for ResolvedAt to be an explicit nil

### UnsetResolvedAt
`func (o *CreateIssueDispute200Response) UnsetResolvedAt()`

UnsetResolvedAt ensures that no value is present for ResolvedAt, not even an explicit nil
### GetResolvedBy

`func (o *CreateIssueDispute200Response) GetResolvedBy() int32`

GetResolvedBy returns the ResolvedBy field if non-nil, zero value otherwise.

### GetResolvedByOk

`func (o *CreateIssueDispute200Response) GetResolvedByOk() (*int32, bool)`

GetResolvedByOk returns a tuple with the ResolvedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedBy

`func (o *CreateIssueDispute200Response) SetResolvedBy(v int32)`

SetResolvedBy sets ResolvedBy field to given value.


### SetResolvedByNil

`func (o *CreateIssueDispute200Response) SetResolvedByNil(b bool)`

 SetResolvedByNil sets the value for ResolvedBy to be an explicit nil

### UnsetResolvedBy
`func (o *CreateIssueDispute200Response) UnsetResolvedBy()`

UnsetResolvedBy ensures that no value is present for ResolvedBy, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


