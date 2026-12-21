# TestIT.ApiClient.Model.CreateTestPlanApiModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Tags** | [**List&lt;TagApiModel&gt;**](TagApiModel.md) | Test plan tag names collection | [optional] 
**Name** | **string** | Test plan name | 
**StartDate** | **DateTime?** | Date and time of test plan start | [optional] 
**EndDate** | **DateTime?** | Date and time of test plan end | [optional] 
**Description** | **string** | Test plan description | [optional] 
**Build** | **string** | Build of the application on which test plan is executed | [optional] 
**ProjectId** | **Guid** | Project unique identifier | 
**ProductName** | **string** | Name of the testing product | [optional] 
**HasAutomaticDurationTimer** | **bool?** | Boolean flag defines if test plan has automatic duration timer | [optional] 
**Attributes** | **Dictionary&lt;string, Object&gt;** | Key value pair of test plan custom attributes | 
**Url** | **string** | Url of the task-tracker issue linked to the test plan. Null creates the test plan without a link. | [optional] 
**BindDefectsToExternalIssueEnabled** | **bool?** | Indicates whether created defects are linked to the test plan external issue. Null leaves the existing setting unchanged; when set to true, Url must be specified as well; false disables the linking and removes the existing relation, and removes the linked issue Url too when Url is not specified. | [optional] 
**TestSuite** | [**TestSuiteTestPlanApiModel**](TestSuiteTestPlanApiModel.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

