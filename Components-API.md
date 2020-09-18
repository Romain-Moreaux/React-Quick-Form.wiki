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
customValidationTexts | Objet | Properties containing texts to display during the field validation check | no

### customValidationTexts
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

Prop | Type | Description | required
---|---|---|---|
name | String | Name of the field | yes
label | String | Label text to display | no
placeholder | String | Field indication text | no
help | String | A text to help the user. | no