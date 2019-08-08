### Prerequisites
You should have NPM (minimum 5.7.0) and [Node.js](https://nodejs.org/en/download/) (minimum 8.12.0) installed.

### Extending or modifying a React applications

#### Extention model

### Accessibility
We should follow the guidelines given in [following standard](https://www.w3.org/TR/wai-aria-practices/) documentation. It also contains a set of examples for checkout. [React documentation](https://reactjs.org/docs/accessibility.html) also contains some examples for implementing web accessibility support using React JSX syntax.


### Internationalisation (I18n)

### Props validation

Please add props validation for nested objects as well. Otherwise, we will never be able to bump [this plugin version](https://github.com/wso2/carbon-apimgt/blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/package.json#L89)

## Troubleshoot guide

### No page content, Only page load animation and no errors in console either.

Most probably you would have missed a class or function export in somewhere in the code.