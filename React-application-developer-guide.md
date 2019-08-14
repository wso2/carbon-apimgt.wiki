## Table of content

- [Prerequisites](#Prerequisites)
- [Extending or modifying a React applications](#Extending-or-modifying-a-React-applications)
  - [Extention model](#Extention-model)
- [Accessibility](#Accessibility)
- [Internationalisation (I18n)](#Internationalisation-(I18n))
- [Troubleshoot guide](#Troubleshoot-guide)


### Prerequisites
You should have NPM (minimum 5.7.0) and [Node.js](https://nodejs.org/en/download/) (minimum 8.12.0) installed.

### Extending or modifying a React applications

#### Extention model

### Accessibility
We should follow the guidelines given in [following standard](https://www.w3.org/TR/wai-aria-practices/) documentation. It also contains a set of examples for checkout. [React documentation](https://reactjs.org/docs/accessibility.html) also contains some examples for implementing web accessibility support using React JSX syntax.


### Internationalisation (I18n)

Checkout the i18n wiki page for more information

### Props validation

Please add props validation for nested objects as well. Otherwise, we will never be able to bump [this plugin version](https://github.com/wso2/carbon-apimgt/blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/package.json#L89)

### User experience design
When placing an `Action` and `Cancel` button pair
i:e

![image](https://user-images.githubusercontent.com/3313885/62836829-f85c1500-bc84-11e9-8bf5-be9997bfed6e.png)

Place the `Action` to the left of the `Cancel` button.

## Troubleshoot guide

### No page content, Only page load animation and no errors in console either.

Most probably you would have missed a class or function export in somewhere in the code. This is a [known issue]( https://github.com/wso2/product-apim/issues/5295) and will be fixed in a later release. If you couldn't figure out where is the issue, You can temporally change the render element in [here](https://github.com/wso2/carbon-apimgt/blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/source/src/Publisher.jsx#L179) to directly imported `ProtectedApp` component.
For example, use the following import in [Publisher.jsx](https://github.com/wso2/carbon-apimgt/blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/source/src/Publisher.jsx) 

```javascript
import PA from './app/ProtectedApp';
```

and change the below line 

```diff
                            <Route
                                render={() => {
-                                    return <LoadableProtectedApp user={user} />;
+                                    return <PA user={user} />;
                                }}

```

Save the changes and run a dev build
```bash
npm run build:dev
```
Now you will able to see the actual exception which breaks the page load.