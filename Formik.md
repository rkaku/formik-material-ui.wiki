# Props
- component?: React.ComponentType<FormikProps<Values>>
- render: (props: FormikProps<Values>) => ReactNode
- children?: React.ReactNode | (props: FormikProps<Values>) => ReactNode
- enableReinitialize?: boolean
- isInitialValid?: boolean
- initialErrors?: FormikErrors<Values>
- initialStatus?: any
- initialTouched?: FormikTouched<Values>
- initialValues: Values
- onReset?: (values: Values, formikBag: FormikBag) => void
- onSubmit: (values: Values, formikBag: FormikBag) => void
- validate?: (values: Values) => FormikErrors<Values> | Promise<any>
- validateOnBlur?: boolean
- validateOnChange?: boolean
- validateOnMount?: boolean
- validationSchema?: Schema | (() => Schema)


```jsx
import React from 'react';
import { Formik } from 'formik';

const BasicExample = () => (
  <div>
    <h1>My Form</h1>
    <Formik
      initialValues={{ name: 'jared' }}
      onSubmit={(values, actions) => {
        setTimeout(() => {
          alert(JSON.stringify(values, null, 2));
          actions.setSubmitting(false);
        }, 1000);
      }}
    >
      {props => (
        <form onSubmit={props.handleSubmit}>
          <input
            type="text"
            onChange={props.handleChange}
            onBlur={props.handleBlur}
            value={props.values.name}
            name="name"
          />
          {props.errors.name && <div id="feedback">{props.errors.name}</div>}
          <button type="submit">Submit</button>
        </form>
      )}
    </Formik>
  </div>
);
```

# dirty: boolean

# errors: { [field: string]: string }

# handleBlur: (e: any) => void

# handleChange: (e: React.ChangeEvent<any>) => void

# handleReset: () => void

```jsx
<button onClick={handleReset}>...</button>
```

# handleSubmit: (e: React.FormEvent<HTMLFormEvent>) => void

# isSubmitting: boolean

# isValid: boolean

# isValidating: boolean

# resetForm: (nextInitialState?: FormikState<Values>) => void

# setErrors: (fields: { [field: string]: string }) => void

# setFieldTouched: (field: string, isTouched?: boolean, shouldValidate?: boolean) => void

# submitForm: () => Promise

# submitCount: number

# setFieldValue: (field: string, value: any, shouldValidate?: boolean) => void

# setStatus: (status?: any) => void

# setSubmitting: (isSubmitting: boolean) => void

# setTouched: (fields: { [field: string]: boolean }) => void

# setValues: (fields: { [field: string]: any }) => void

# status?: any

# touched: { [field: string]: boolean }

# values: { [field: string]: any }

# validateForm: (values?: any) => Promise<FormikErrors<Values>>

# validateField: (field: string) => void

# component?: React.ComponentType<FormikProps<Values>>

```jsx
<Formik component={ContactForm} />;

const ContactForm = ({
  handleSubmit,
  handleChange,
  handleBlur,
  values,
  errors,
}) => (
  <form onSubmit={handleSubmit}>
    <input
      type="text"
      onChange={handleChange}
      onBlur={handleBlur}
      value={values.name}
      name="name"
    />
    {errors.name && <div>{errors.name}</div>}
    <button type="submit">Submit</button>
  </form>
);
```

# render: (props: FormikProps<Values>) => ReactNode
Deprecated in 2.x

# children?: React.ReactNode | (props: FormikProps<Values>) => ReactNode

```jsx
<Formik children={props => <ContactForm {...props} />} />

// or...

<Formik>
  {({ handleSubmit, handleChange, handleBlur, values, errors }) => (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        onChange={handleChange}
        onBlur={handleBlur}
        value={values.name}
        name="name"
      />
      {errors.name &&
        <div>
          {errors.name}
        </div>}
      <button type="submit">Submit</button>
    </form>
  )}
</Formik>
```

# enableReinitialize?: boolean

# initialErrors?: FormikErrors<Values>

# initialStatus?: any

# initialTouched?: FormikTouched<Values>

# initialValues: Values

# onReset?: (values: Values, formikBag: FormikBag) => void

# onSubmit: (values: Values, formikBag: FormikBag) => void

# validate?: (values: Values) => FormikErrors<Values> | Promise<any>

```jsx
// Synchronous validation
const validate = values => {
  const errors = {};

  if (!values.email) {
    errors.email = 'Required';
  } else if (!/^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$/i.test(values.email)) {
    errors.email = 'Invalid email address';
  }

  //...

  return errors;
};
```

```jsx
// Async Validation
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

const validate = values => {
  return sleep(2000).then(() => {
    const errors = {};
    if (['admin', 'null', 'god'].includes(values.username)) {
      errors.username = 'Nice try';
    }
    // ...
    return errors;
  });
};
```

# validateOnBlur?: boolean

# validateOnChange?: boolean

# validateOnMount?: boolean

# validationSchema?: Schema | (() => Schema)
