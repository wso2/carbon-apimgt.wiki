- Add internationalization support out side the `render()` method

```javascript
Alert.error(intl.formatMessage({
                id: 'Unsupported.file.type',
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
        <FormattedMessage id='apis.create.new.api' defaultMessage='APIs - Create New API' />
    </Typography>


```