# GetAuditLogs200ResponseInnerActingClientsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClientId** | **string** | The client ID. | 
**AppDomain** | **NullableString** | For a third-party app, the host of its client ID; null for any other client. | 
**ClientName** | **NullableString** | The name a third-party app gave itself in the acting user&#39;s connection to it when the entry was written; null for any other client, or when the user had no live connection to the app. It is not verified by FOSSA. | 

## Methods

### NewGetAuditLogs200ResponseInnerActingClientsInner

`func NewGetAuditLogs200ResponseInnerActingClientsInner(clientId string, appDomain NullableString, clientName NullableString, ) *GetAuditLogs200ResponseInnerActingClientsInner`

NewGetAuditLogs200ResponseInnerActingClientsInner instantiates a new GetAuditLogs200ResponseInnerActingClientsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAuditLogs200ResponseInnerActingClientsInnerWithDefaults

`func NewGetAuditLogs200ResponseInnerActingClientsInnerWithDefaults() *GetAuditLogs200ResponseInnerActingClientsInner`

NewGetAuditLogs200ResponseInnerActingClientsInnerWithDefaults instantiates a new GetAuditLogs200ResponseInnerActingClientsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClientId

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetAppDomain

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) GetAppDomain() string`

GetAppDomain returns the AppDomain field if non-nil, zero value otherwise.

### GetAppDomainOk

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) GetAppDomainOk() (*string, bool)`

GetAppDomainOk returns a tuple with the AppDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppDomain

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) SetAppDomain(v string)`

SetAppDomain sets AppDomain field to given value.


### SetAppDomainNil

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) SetAppDomainNil(b bool)`

 SetAppDomainNil sets the value for AppDomain to be an explicit nil

### UnsetAppDomain
`func (o *GetAuditLogs200ResponseInnerActingClientsInner) UnsetAppDomain()`

UnsetAppDomain ensures that no value is present for AppDomain, not even an explicit nil
### GetClientName

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) SetClientName(v string)`

SetClientName sets ClientName field to given value.


### SetClientNameNil

`func (o *GetAuditLogs200ResponseInnerActingClientsInner) SetClientNameNil(b bool)`

 SetClientNameNil sets the value for ClientName to be an explicit nil

### UnsetClientName
`func (o *GetAuditLogs200ResponseInnerActingClientsInner) UnsetClientName()`

UnsetClientName ensures that no value is present for ClientName, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


