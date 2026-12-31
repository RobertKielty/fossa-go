# QualityDisputeResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**CreatedBy** | **int32** |  | 
**CreatedAt** | **time.Time** |  | 
**DisputedIssueId** | **int32** |  | 
**Reason** | **string** |  | 
**Comment** | **NullableString** |  | 
**ResolvedAt** | **NullableTime** |  | 
**ResolvedBy** | **NullableInt32** |  | 

## Methods

### NewQualityDisputeResponse

`func NewQualityDisputeResponse(id int32, createdBy int32, createdAt time.Time, disputedIssueId int32, reason string, comment NullableString, resolvedAt NullableTime, resolvedBy NullableInt32, ) *QualityDisputeResponse`

NewQualityDisputeResponse instantiates a new QualityDisputeResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewQualityDisputeResponseWithDefaults

`func NewQualityDisputeResponseWithDefaults() *QualityDisputeResponse`

NewQualityDisputeResponseWithDefaults instantiates a new QualityDisputeResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *QualityDisputeResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *QualityDisputeResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *QualityDisputeResponse) SetId(v int32)`

SetId sets Id field to given value.


### GetCreatedBy

`func (o *QualityDisputeResponse) GetCreatedBy() int32`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *QualityDisputeResponse) GetCreatedByOk() (*int32, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *QualityDisputeResponse) SetCreatedBy(v int32)`

SetCreatedBy sets CreatedBy field to given value.


### GetCreatedAt

`func (o *QualityDisputeResponse) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *QualityDisputeResponse) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *QualityDisputeResponse) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDisputedIssueId

`func (o *QualityDisputeResponse) GetDisputedIssueId() int32`

GetDisputedIssueId returns the DisputedIssueId field if non-nil, zero value otherwise.

### GetDisputedIssueIdOk

`func (o *QualityDisputeResponse) GetDisputedIssueIdOk() (*int32, bool)`

GetDisputedIssueIdOk returns a tuple with the DisputedIssueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisputedIssueId

`func (o *QualityDisputeResponse) SetDisputedIssueId(v int32)`

SetDisputedIssueId sets DisputedIssueId field to given value.


### GetReason

`func (o *QualityDisputeResponse) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *QualityDisputeResponse) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *QualityDisputeResponse) SetReason(v string)`

SetReason sets Reason field to given value.


### GetComment

`func (o *QualityDisputeResponse) GetComment() string`

GetComment returns the Comment field if non-nil, zero value otherwise.

### GetCommentOk

`func (o *QualityDisputeResponse) GetCommentOk() (*string, bool)`

GetCommentOk returns a tuple with the Comment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComment

`func (o *QualityDisputeResponse) SetComment(v string)`

SetComment sets Comment field to given value.


### SetCommentNil

`func (o *QualityDisputeResponse) SetCommentNil(b bool)`

 SetCommentNil sets the value for Comment to be an explicit nil

### UnsetComment
`func (o *QualityDisputeResponse) UnsetComment()`

UnsetComment ensures that no value is present for Comment, not even an explicit nil
### GetResolvedAt

`func (o *QualityDisputeResponse) GetResolvedAt() time.Time`

GetResolvedAt returns the ResolvedAt field if non-nil, zero value otherwise.

### GetResolvedAtOk

`func (o *QualityDisputeResponse) GetResolvedAtOk() (*time.Time, bool)`

GetResolvedAtOk returns a tuple with the ResolvedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedAt

`func (o *QualityDisputeResponse) SetResolvedAt(v time.Time)`

SetResolvedAt sets ResolvedAt field to given value.


### SetResolvedAtNil

`func (o *QualityDisputeResponse) SetResolvedAtNil(b bool)`

 SetResolvedAtNil sets the value for ResolvedAt to be an explicit nil

### UnsetResolvedAt
`func (o *QualityDisputeResponse) UnsetResolvedAt()`

UnsetResolvedAt ensures that no value is present for ResolvedAt, not even an explicit nil
### GetResolvedBy

`func (o *QualityDisputeResponse) GetResolvedBy() int32`

GetResolvedBy returns the ResolvedBy field if non-nil, zero value otherwise.

### GetResolvedByOk

`func (o *QualityDisputeResponse) GetResolvedByOk() (*int32, bool)`

GetResolvedByOk returns a tuple with the ResolvedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResolvedBy

`func (o *QualityDisputeResponse) SetResolvedBy(v int32)`

SetResolvedBy sets ResolvedBy field to given value.


### SetResolvedByNil

`func (o *QualityDisputeResponse) SetResolvedByNil(b bool)`

 SetResolvedByNil sets the value for ResolvedBy to be an explicit nil

### UnsetResolvedBy
`func (o *QualityDisputeResponse) UnsetResolvedBy()`

UnsetResolvedBy ensures that no value is present for ResolvedBy, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


