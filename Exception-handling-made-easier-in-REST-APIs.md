Handling errors are xx in almost any scenario. An important task we should consider is to let the client know what when wrong and give him/her a direction to solve the issue. So, from the implementation PoV for any feature, it is an important task to think where the errors would come and propagate the errors to the client in a proper manner. 

In this wiki, we are discussing an easier way to do it after solving a few problems we had earlier.

## The Problem:

A typical request/response flow involving the REST API looks like below:

```
Client --- (request) --> REST API Implementation (1) --- (request) --> API Mgt Core Impl (2)

Client <-- (respone) --- REST API Implementation (3) <-- (respone) --- API Mgt Core Impl (2)
```

An error can happen at any point in the above flow.

For an error happening at the (1) and (3) can be easily handled because it is at the REST API layer. 

Some examples in our [code which validates invalid tiers when updating an API](https://github.com/wso2/carbon-apimgt/blob/f15f7e348569cb5b73dd661a6d2e159be37f2947/components/apimgt/org.wso2.carbon.apimgt.rest.api.publisher.v1/src/main/java/org/wso2/carbon/apimgt/rest/api/publisher/v1/impl/ApisApiServiceImpl.java#L548-L556):

``` java
@Override
    public Response apisApiIdPut(String apiId, APIDTO body, String ifMatch, MessageContext messageContext) {
    ...
            if (tiersFromDTO != null && !tiersFromDTO.isEmpty()) {
                //check whether the added API's tiers are all valid
                Set<Tier> definedTiers = apiProvider.getTiers();
                List<String> invalidTiers = RestApiUtil.getInvalidTierNames(definedTiers, tiersFromDTO);
                if (invalidTiers.size() > 0) {
                    RestApiUtil.handleBadRequest(
                            "Specified tier(s) " + Arrays.toString(invalidTiers.toArray()) + " are invalid", log);
                }
            }
    ...
    }
```

When it comes to the errors happening at the API Mgt Core Impl (2) the exception handling code starts to become ugly. 

See this example for [handling different failure cases when updating an API](https://github.com/wso2/carbon-apimgt/blob/f15f7e348569cb5b73dd661a6d2e159be37f2947/components/apimgt/org.wso2.carbon.apimgt.rest.api.publisher.v1/src/main/java/org/wso2/carbon/apimgt/rest/api/publisher/v1/impl/ApisApiServiceImpl.java#L586-L600):

The APIM core layer throws a general APIManagementException with an error message about the error and the REST API layer has to differentiate that using that error message.

This becomes a bit ugly and a repetitive task.

``` java
@Override
    public Response apisApiIdPut(String apiId, APIDTO body, String ifMatch, MessageContext messageContext) {
            ...
            API apiToUpdate = APIMappingUtil.fromDTOtoAPI(body, apiIdentifier.getProviderName());
            ...
            apiProvider.manageAPI(apiToUpdate);
            ...   
            ...
        } catch (APIManagementException e) {
            //Auth failure occurs when cross tenant accessing APIs. Sends 404, since we don't need
            // to expose the existence of the resource
            if (RestApiUtil.isDueToResourceNotFound(e) || RestApiUtil.isDueToAuthorizationFailure(e)) {
                RestApiUtil.handleResourceNotFoundError(RestApiConstants.RESOURCE_API, apiId, e, log);
            } else if (isAuthorizationFailure(e)) {
                RestApiUtil.handleAuthorizationFailure("Authorization failure while updating API : " + apiId, e, log);
            } else {
                String errorMessage = "Error while updating API : " + apiId;
                RestApiUtil.handleInternalServerError(errorMessage, e, log);
            }
        } catch (FaultGatewaysException e) {
            String errorMessage = "Error while updating API : " + apiId;
            RestApiUtil.handleInternalServerError(errorMessage, e, log);
        }

```

## Solving this .. 

Now we have a straightforward, clean, easy and a less repetitive way to solve this.

1. Define an `ExceptionCode` here which clearly describe the error.




