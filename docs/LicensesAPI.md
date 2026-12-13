# \LicensesAPI

All URIs are relative to *https://app.fossa.com/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetLicense**](LicensesAPI.md#GetLicense) | **Get** /licenses/{id} | 
[**ListLicenses**](LicensesAPI.md#ListLicenses) | **Get** /licenses | 
[**ListLicensesByBody**](LicensesAPI.md#ListLicensesByBody) | **Post** /licenses | 



## GetLicense

> GetLicense200Response GetLicense(ctx, id).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/RobertKielty/fossa-go"
)

func main() {
	id := "MIT" // string | A license ID, name or scanner signature

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LicensesAPI.GetLicense(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LicensesAPI.GetLicense``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLicense`: GetLicense200Response
	fmt.Fprintf(os.Stdout, "Response from `LicensesAPI.GetLicense`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | A license ID, name or scanner signature | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLicenseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetLicense200Response**](GetLicense200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListLicenses

> []ListLicenses200ResponseInner ListLicenses(ctx).Licenses(licenses).Title(title).OnlyIds(onlyIds).IdsAndMatches(idsAndMatches).Page(page).PageSize(pageSize).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/RobertKielty/fossa-go"
)

func main() {
	licenses := []string{"Inner_example"} // []string | Only return these licenses. Accepts license IDs, names or scanner signatures. (optional)
	title := "title_example" // string | Search text matched against license IDs, names and scanner signatures (optional)
	onlyIds := "onlyIds_example" // string | When \"true\", each entry contains only licenseId (optional)
	idsAndMatches := "idsAndMatches_example" // string | When \"true\", each entry contains only licenseId and matches (optional)
	page := int32(56) // int32 | Zero-based page number (optional)
	pageSize := int32(56) // int32 | Entries per page (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LicensesAPI.ListLicenses(context.Background()).Licenses(licenses).Title(title).OnlyIds(onlyIds).IdsAndMatches(idsAndMatches).Page(page).PageSize(pageSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LicensesAPI.ListLicenses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListLicenses`: []ListLicenses200ResponseInner
	fmt.Fprintf(os.Stdout, "Response from `LicensesAPI.ListLicenses`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListLicensesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **licenses** | **[]string** | Only return these licenses. Accepts license IDs, names or scanner signatures. | 
 **title** | **string** | Search text matched against license IDs, names and scanner signatures | 
 **onlyIds** | **string** | When \&quot;true\&quot;, each entry contains only licenseId | 
 **idsAndMatches** | **string** | When \&quot;true\&quot;, each entry contains only licenseId and matches | 
 **page** | **int32** | Zero-based page number | 
 **pageSize** | **int32** | Entries per page | 

### Return type

[**[]ListLicenses200ResponseInner**](ListLicenses200ResponseInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListLicensesByBody

> []ListLicenses200ResponseInner ListLicensesByBody(ctx).Title(title).OnlyIds(onlyIds).IdsAndMatches(idsAndMatches).Page(page).PageSize(pageSize).ListLicensesByBodyRequest(listLicensesByBodyRequest).Execute()





### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/RobertKielty/fossa-go"
)

func main() {
	title := "title_example" // string | Search text matched against license IDs, names and scanner signatures (optional)
	onlyIds := "onlyIds_example" // string | When \"true\", each entry contains only licenseId (optional)
	idsAndMatches := "idsAndMatches_example" // string | When \"true\", each entry contains only licenseId and matches (optional)
	page := int32(56) // int32 | Zero-based page number (optional)
	pageSize := int32(56) // int32 | Entries per page (optional)
	listLicensesByBodyRequest := *openapiclient.NewListLicensesByBodyRequest() // ListLicensesByBodyRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LicensesAPI.ListLicensesByBody(context.Background()).Title(title).OnlyIds(onlyIds).IdsAndMatches(idsAndMatches).Page(page).PageSize(pageSize).ListLicensesByBodyRequest(listLicensesByBodyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LicensesAPI.ListLicensesByBody``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListLicensesByBody`: []ListLicenses200ResponseInner
	fmt.Fprintf(os.Stdout, "Response from `LicensesAPI.ListLicensesByBody`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListLicensesByBodyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **title** | **string** | Search text matched against license IDs, names and scanner signatures | 
 **onlyIds** | **string** | When \&quot;true\&quot;, each entry contains only licenseId | 
 **idsAndMatches** | **string** | When \&quot;true\&quot;, each entry contains only licenseId and matches | 
 **page** | **int32** | Zero-based page number | 
 **pageSize** | **int32** | Entries per page | 
 **listLicensesByBodyRequest** | [**ListLicensesByBodyRequest**](ListLicensesByBodyRequest.md) |  | 

### Return type

[**[]ListLicenses200ResponseInner**](ListLicenses200ResponseInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

