This is required for the [task](https://github.com/wso2/product-apim/issues/5471) of UX layer validation for Publisher-creator (role-wise) separation of API update operations. 

Simply some fields of API are allowed to be updated by api-creator (role) users and not allowed to be updated by api-publisher (role) users. The REST api level validation is already added by [1] and UX level validation has to be done as below.

For each Editable TextField, Save/Update/Edit button, Switch, Tick bok, Radio Button, etc. the "disabled" property has to be set or conditional rendering has to be done. For both these approaches we have defined a function "isRestricted()".

### 1. Setting "disabled" property.

Disabled property can be set for most of the React input elements, so that it can be disabled or enabled.

e.g. API description related TextField
```javascript
 <TextField
       id='outlined-multiline-static'
       label='Description'
       ...
       disabled={isRestricted(['apim:api_create'], api)}
 />
```
Disabled view: 

<img width="485" alt="image" src="https://user-images.githubusercontent.com/2484781/65031807-8f407f00-d95f-11e9-86f4-1268d8c1b093.png">

### 2. Conditional rendering 

Input elements can be rendered conditionally if the element is not required to be displayed to some users or Links not needed to set a "to-target"

e.g. 1 :

```javascript
        <Link to={!isRestricted(['apim:api_create'], api) && url}>
```
e.g. 2 :
```javascript
   {isRestricted(['apim:api_create'], api) && (
                        <Grid item>
                            <Typography variant='body2' color='primary'>
                                <FormattedMessage
                                    id='Apis.Details.Scopes.Scopes.update.not.allowed'
                                    defaultMessage={
                                        '*You are not authorized to update Scopes of'
                                        + ' the API due to insufficient permissions'
                                    }
                                />
                            </Typography>
                        </Grid>
                    )}
```                   

**IMPORTANT : Displaying a banner when fields are disabled.**

It is always preferred to display a banner in the page, wherever appropriate (top/bottom) if any field on the page is restricted to update, for a user.

<img width="695" alt="Screen Shot 2019-09-17 at 3 10 28 PM" src="https://user-images.githubusercontent.com/2484781/65030817-d299ee00-d95d-11e9-97a4-134410f3db02.png">

## How to use isRestricted() function

As above the value of "disabled" property is set by calling isRestricted(..) function defined in [AuthManager.js](https://github.com/wso2/carbon-apimgt/blob/f3b4e5ac132be93213ea71c467d156aaa91ec191/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/source/src/app/data/AuthManager.js#L195-L211)

This function has to be imported into the React component.
```javascript
import { isRestricted } from 'AppData/AuthManager';
```

**Arguments passed to the isRestricted() function**

#### 1. Scopes permitted to update the field

Who should be allowed to update the particular API field should be conveyed by this, by passing the related scopes achieved by those roles.

In the above example, only the users having "apim:api_create" scope can update the field. For others, the field will be disabled.

If a field needs to be allowed to edit for both 'publisher', 'creator' roles. the arguments has to be passed as below.
```javascript
disabled={isRestricted(['apim:api_create', 'apim:api_publish'], api)} 
```

#### 2. API object. 

This API object should have lifeCycleStatus field. 

api object can be utilized in below approaches.

1) **api** object is passed to some react components already via props and already set. 
```javascript
    const { api } = this.props;
``` 
2) Taken from **APIContext** with react **useContext** 

If api object is not passed alrady to the component via props, it can be taken from **APIContext** with react **useContext** if the Component is a functional component.

Importing APIContext and useContext (e.g. [[3] ApplicationLevel.jsx](https://github.com/wso2/carbon-apimgt/blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/source/src/app/components/Apis/Details/Configuration/components/APISecurity/components/ApplicationLevel.jsx))
```javascript
import APIContext from 'AppComponents/Apis/Details/components/ApiContext';
import React, { useContext } from 'react';

```
getting api via useContext

```javascript
    const { api } = useContext(APIContext);
``` 
3) Getting using withAPI

```javascript
import { withAPI } from 'AppComponents/Apis/Details/components/ApiContext';
```

## Permission Model - Key

Publisher users are allowed to update the below fields.
*	Visibility on store 
* 	Tags - has to remove from in configuration tab
* 	API Documentation
* 	Subscription availability
* 	Subscription tiers
* 	Business info
* 	Gateways
* 	API properties
* 	Monatization
*       API Thumbnail image

Creator users are allowed to update any API field, only if the API is in "Created" life cycle status.
This condition is handled within the function.

[1] https://github.com/wso2/product-apim/issues/5471

[2] https://github.com/wso2/carbon-apimgt/blob/f3b4e5ac132be93213ea71c467d156aaa91ec191/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/source/src/app/data/AuthManager.js#L195-L211

[3] https://github.com/wso2/carbon-apimgt/blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/source/src/app/components/Apis/Details/Configuration/components/APISecurity/components/ApplicationLevel.jsx