* Form
* Input
* password
* Email
* Confirmator
* DatePicker
* Select
* FormGroup
* FormAction
* FormButton

## Form
Initiates a form context and stores the whole form state. You must wrap all fields into a Form to let them work.

Prop | Type | Description | Required
---|---|---|---|
fields | Array | Names of all form's fields. | yes
children | Node | Child components of the form. | yes
required | Array | Names of fields that should be filled. | no
allRequired | Bool | Indicate that all fields are required. | no
forcedValidation | Bool | Skip all validation check (eg: to debug purpose) | no
customValidationTexts | Objet | Texts to display during the validation check | no

### customValidationTexts
You can modify the values of theses ​properties in order to display texts during the validation check

Property | Default text
---|---|
  formInvalid | Form contains errors. Check all fields.
  requiredField | This field is required.
  minChars | This field should have at least `:length:` characters.
  passwordInvalid | Password isn't strong enough.
  emailInvalid | This is not a valid email address.
  urlInvalid |  This is not a valid URL.
  phoneInvalid | This is not a valid phone number.
  dateInvalid | This is not a valid date format.
  postCodeInvalid | This is not a valid postal code.
  jsonInvalid | Enter a valid JSON.
  fieldValid | This field is valid.
  fieldConfirmInvalid | This field should match with `:field:`
# Email
This component calls a function to check the email format in real time.

Prop | Type | Description | required
---|---|---|---|
name | String | Name of the field | yes
label | String | Label text to display | no
placeholder | String | Field indication text | no
help | String | A text to help the user. | no

# Password
This component has a button to toggle the text visibility.  
In addition it can call a function to calculate the strength of the password and return its ranking to the UI
Prop | Type | Description | required
---|---|---|---|
name | String | Name of the field | yes
label | String | Label text to display | no
placeholder | String | Field indication text | no
help | String | A text to help the user. | no
toggler | Bool | Possibility to show\hide field text | no
min | number | minimum number of characters | no
model | String | Available options `password` (normal field), `passwordCreate` (calculates the strength of the password and returns its ranking in real time). | no