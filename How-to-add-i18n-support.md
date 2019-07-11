
- Add internationalization support out side the `render()` method

```javascript
Alert.error(intl.formatMessage({
                defaultMessage: 'Unsupported File Type.'})
           );

.
.
.
export default injectIntl(APIDefinition);
```

- Add i18n support using <FormattedMessage/> component.

```javascript
import { FormattedMessage } from 'react-intl';

.
.
.

    <Typography variant='display1'>
        <FormattedMessage defaultMessage='APIs - Create New API' />
    </Typography>


```


## Note!

Do Not Update the locale files (i:e [en.json](../blob/master/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/site/public/locales/en.json)) manually. Files under the `/features/apimgt/org.wso2.carbon.apimgt.publisher.feature/src/main/resources/publisher-new/site/public/locales` directory are most probably auto-generated files. 
We need to address the local extension problem here.