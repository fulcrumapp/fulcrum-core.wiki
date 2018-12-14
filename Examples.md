### List all of a form's fields by data_name, including repeatables

```javascript
const { Client } = require('fulcrum-app');
const { Form } = require('fulcrum-core');

const client = new Client('shhh');

const formId = 'c5ddf8fd-0355-4841-8309-a3c151dd9026';

client.forms.find(formId)
  .then((rawForm) => {
    const form = new Form(rawForm);
    Object.entries(form.elementsByDataName).forEach((entry) => {
      console.log(`Data Name: ${entry[0]}, Key: ${entry[1].key}`);
    });
  });
```