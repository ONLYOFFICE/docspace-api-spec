# FormFieldDto
One field of a PDF form, described the way `POST api/2.0/docs/fillForm` takes its value.

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
| **key** | **String** | The key the form author gave the field: the key of its value in the `fields` of a fill. | [required] [example: `applicant`] [nullable] |
| **type** | [**FormFieldType**](form-field-type.md) | What kind of field it is, which decides what value it takes. | [required] [enum: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`] |
| **fillable** | **Boolean** | True when a fill can set the field; false for a picture, a signature, a button, a kind the portal does not know,  a field that a PDF from another editor marks read-only, and a field with a blank key. | [optional] [example: `true`] |
| **role** | **String** | The role the field belongs to; null for a field of no role and for every field of a PDF without the ONLYOFFICE  form layer. | [optional] [example: `Employee`] [nullable] |
| **mine** | **Boolean** | True when the field is the caller's to fill: the form is filled without assigned roles, or the field belongs to  the caller's role whose turn it is. With no turn of the caller's roles, a field of any of them. | [optional] [example: `true`] |
| **required** | **Boolean** | True when a submission needs a value in the field. | [required] [example: `true`] |
| **tip** | **String** | The hint the form author wrote for the field, which tells what to enter; null when there is none. | [optional] [example: `Your full name as in your passport`] [nullable] |
| **placeholder** | **String** | The text an empty field shows; null when there is none. | [optional] [example: `Enter your name`] [nullable] |
| **options** | **List** | The names a list or a group of radio buttons offers, one of which is the value; null for other kinds. A PDF  without the ONLYOFFICE form layer lists every item it stores, which may include the hint an empty list shows. | [optional] [example: `[Paid, Unpaid]`] [nullable] |
| **format** | **String** | The display format of a date field, such as `dd.MM.yyyy`; null for other kinds. | [optional] [example: `dd.MM.yyyy`] [nullable] |
| **maxLength** | **Integer** (int32) | The most characters a text field takes; null when it has no limit. | [optional] [example: `50`] [nullable] |
| **parts** | **Integer** (int32) | The number of parts of a field made of several parts, whose value is the parts joined by dots; null for other  kinds. | [optional] [example: `3`] [nullable] |
| **value** | **String** | The value the field holds now: text as shown, a date in its display format, `true` or `false` for a check box,  the chosen name for a list or radio buttons. Null when the field is empty, for a picture or a signature, and for  every field when the caller may not copy the file or its room puts a watermark on it. | [optional] [example: `Robert Brown`] [nullable] |
