# yarn add formik-material-ui

- Checkbox & CheckboxWithLabel
- RadioGroup
- Select
- SimpleFileUpload
- Switch
- TextField

# Import

```js
```js
import * as React from 'react';

import { 
  Formik,
  Form,
  Field,
} from 'formik';

import {
  TextField,
  Switch,
  Select,
  fieldToTextField,
  TextFieldProps,
} from 'formik-material-ui';

import {
  Button,
  FormControl,
  LinearProgress,
  MenuItem,
  InputLabel,
  FormControlLabel,
} from '@material-ui/core';

import MuiTextField from '@material-ui/core/TextField';
```

# MUI Component

```js
import { Formik, Field, Form } from 'formik';

+ import { TextField } from 'formik-material-ui';
```

```jsx
<Field
  name="email"
  label="Email"
  type="email"
+ component={TextField}
/>
```

```jsx
<Field
  name="email"
  label="Email"
  type="email"
  component={TextField}

+ margin="normal"
+ fullWidth
/>
```

# Custom onChange

```jsx
import MuiTextField from '@material-ui/core/TextField';
import {fieldToTextField, TextField, TextFieldProps} from 'formik-material-ui';

...

const UppercasingTextField = (props: TextFieldProps) => (

  <MuiTextField

    {...fieldToTextField(props)}

    onChange={event => {

      const {value} = event.target;

      props.form.setFieldValue(

        props.field.name,

        value ? value.toUpperCase() : ''
      );
    }}
  />
);

...
```

# Composing mappers

```jsx
import {fieldToTextField} from 'formik-material-ui';

<Field name="name" render={(props) => (

  <div>
    <Comp1 {...fieldToTextField(props)} />
    <Comp2 {...fieldToTextField(props)} />
    ...
  </div>
)} />
```

# Example

```tsx
import * as React from 'react';
import {render} from 'react-dom';
import {Formik, Field, Form} from 'formik';
import {
  Button,
  LinearProgress,
  MenuItem,
  FormControl,
  InputLabel,
  FormControlLabel,
} from '@material-ui/core';
import MuiTextField from '@material-ui/core/TextField';
import {
  fieldToTextField,
  TextField,
  TextFieldProps,
  Select,
  Switch,
} from 'formik-material-ui';
```

```tsx
interface Values {
  email: string;
}

const ranges = [
  {
    value: 'none',
    label: 'None',
  },
  {
    value: '0-20',
    label: '0 to 20',
  },
  {
    value: '21-50',
    label: '21 to 50',
  },
  {
    value: '51-100',
    label: '51 to 100',
  },
];
```

```tsx
const UppercasingTextField = (props: TextFieldProps) => (

  <MuiTextField

    {...fieldToTextField(props)}

    onChange={event => {

      const {value} = event.target;

      props.form.setFieldValue(
        props.field.name,
        value ? value.toUpperCase() : ''
      );
    }}
  />
);
```

```tsx
const App = () => (
  <Formik

    initialValues={{
      email: '',
      password: '',
      select: 'none',
      tags: [],
      rememberMe: true,
    }}

    validate={values => {
      const errors: Partial<Values> = {};

      if (!values.email) {
        errors.email = 'Required';
      } else if (
        !/^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$/i.test(values.email)
      ) {
        errors.email = 'Invalid email address';
      }
      return errors;
    }}

    onSubmit={(values, {setSubmitting}) => {
      setTimeout(() => {
        setSubmitting(false);
        alert(JSON.stringify(values, null, 2));
      }, 500);
    }}
```

```tsx
    render={({submitForm, isSubmitting, values, setFieldValue}) => (
      <Form>
        <Field
          name="email"
          type="email"
          label="Email"
          component={UppercasingTextField}
        />

        <br />
        <Field
          type="password"
          label="Password"
          name="password"
          component={TextField}
        />

        <br />
        <FormControlLabel
          control={
            <Field label="Remember Me" name="rememberMe" component={Switch} />
          }
          label="Remember Me"
        />
```

```tsx
        <br />
        <Field
          type="text"
          name="select"
          label="With Select"
          select
          variant="standard"
          helperText="Please select Range"
          margin="normal"
          component={TextField}
          InputLabelProps={{
            shrink: true,
          }}
        >

          {ranges.map(option => (

            <MenuItem key={option.value} value={option.value}>
              {option.label}
            </MenuItem>

          ))}
        </Field>
```

```tsx
        <br />
        <FormControl>
        
          <InputLabel shrink={true} htmlFor="tags">
            Tags
          </InputLabel>

          <Field
            type="text"
            name="tags"
            component={Select}
            multiple={true}
            inputProps={{name: 'tags', id: 'tags'}}
          >

            <MenuItem value="dogs">Dogs</MenuItem>
            <MenuItem value="cats">Cats</MenuItem>
            <MenuItem value="rats">Rats</MenuItem>
            <MenuItem value="snakes">Snakes</MenuItem>

          </Field>
        </FormControl>
```

```tsx
        <br />
        {isSubmitting && <LinearProgress />}

        <br />
        <Button
          variant="contained"
          color="primary"
          disabled={isSubmitting}
          onClick={submitForm}
        >
          Submit
        </Button>
      </Form>
    )}
  />
);

render(<App />, document.getElementById('root'));
```