Forms API allows to display forms from data stored in DB tables, before it was possible to display forms from PHP arrays only.

The new Form Objects have the following main advantages:

* Minimal coding is needed to create different forms
* Easy forms alterations
* Multiple representations of the same form
* Automated data inserting into database
* Automated data updating
* Automated data checking
* Automatic security checking
* Automatic spam filter

Updated API uses several definitions:

* **Form** or **Form Object** - record in `sys_objects_form` table, or instance of Form class.
* **Form Display** - set of some form inputs in particular order, displayed for some purpose; one form can have several displays, for example **add** and **edit** displays.
* **Form Input** or **Form Field** - form input field, like textarea, checkbox or set of radio buttons.

## Creating the Form Object

**1.** Create Form Object, add record to `sys_objects_form` table:

* **object** - name of the Form Object, in the format: vendor prefix, underscore, module prefix, underscore, internal identifier or nothing; for example: `bx_group` - for group data processing, like group adding or editing.
* **title** - Form Object title to display in studio forms builder.
* **action** - url to submit form to, if url is not full and not empty, then site url is added automatically.
* **form_attrs** - serialized array of additional form attributes.
* **submit_name** - name of form field with submit button, it is used to determine if form is submitted.
* **table** - DB table name (for automatic saving/updating).
* **key** - DB table field with unique ID (for automatic updating).
* **uri** - DB table field with URI (for automatic URI generation, along with **uri_title**).
* **uri_title** - DB table field with data title (for automatic URI generation, along with **uri**).
* **params** - serialized array of additional form parameters:
    * **checker_helper** - name of custom `BxDolFormCheckerHelper` class.
    * **csrf** - array of Cross-site request forgery attack prevention parameters, for now only one boolean parameter is supported - **disabled**, so it can be disabled for particular form.
* **active** - **1** or **0**, if form is inactive then it can not be used anywhere.
* **override_class_name** - user defined class name which is derived from `BxTemplFormView`.
* **override_class_file** - the location of the user defined class, leave it empty if class is located in system folders.

**2.** Create Form Displays, add records to `sys_form_displays` table:

* **display_name** - name of the Form Display, in the format: form object name, underscore, internal identifier or nothing; for example: `bx_group_add` - for displaying group adding form, `bx_group_edit` - for displaying group editing form
* **module** - module name this display belongs to, it must be associated with `name` field in `sys_modules` table.
* **object** - form object name from `sys_objects_form` table this Form Display belongs to.
* **title** - Form Display title to display in studio forms builder.
* **view_mode** - display form as read-only.

**3.** Create Form Fields, add records to `sys_form_inputs` table:

* **object** - form object name from `sys_objects_form` table this Form Field belongs to.
* **module** - module name this field belongs to.
* **name** - unique Form Field name in particular From Object.
* **value** - default value, or empty if there is no default value.
* **values** - possible values, for certain form field types.
* **checked** - **0** or **1**, it determines if form field is checked, for certain form field types.
* **type** - form field type, for now the following types are supported (detailed description of every type will be described later):
    * **text** - text input field.
    * **password** - password input field.
    * **textarea** - multiline input field.
    * **number** - number input field.
    * **select** - select one from all available values.
    * **select_multiple** - select one, multiple or all items from all available values.
    * **switcher** - on/off switcher.
    * **checkbox** - one checkbox.
    * **checkbox_set** - set of checkboxes.
    * **radio_set** - set of radio buttons.
    * **slider** - select some numeric value within the range using slider control.
    * **doublerange** - select range values within the range using slider control.
    * **datepicker** - date selection control.
    * **datetime** - date/time selection control.
    * **captcha** - image captcha.
    * **hidden** - hidden input field.
    * **file** - file upload input.
    * **button** - button control.
    * **image** - form image button.
    * **reset** - form reset button.
    * **submit** - form submit button.
    * **value** - just displaying value without any crontol.
    * **block_header** - start group of field.
    * **custom** - custom control.
    * **input_set** - set of other form controls.
*  **caption** - input title.
*  **info** - some info to help user to input data into the field, it's better to specify format and limits here.
*  **required** - indicate that the input is required by displaying asterisk near the field, __please note__
 that this field don't perform any checking automatically, since you mark field as required you need to specify checked function which will check entered value.
*  **collapsed** - display section as collapsed by default, for `block_header` field type only.
*  **html** - display visual editor of certain type, for `textarea` field type only.
    * **0** - no visual editor, leave `textarea` field as it is.
    * **1** - standard(default) visual editor.
    * **2** - full visual editor.
    * **3** - mini visual editor.
* **attrs** - serialized array of additional input attributes.
* **attrs_tr** - serialized array of additional attributes for the whole input row.
* **attrs_wrapper** - serialized array of additional attributes for input wrapper.
* **checker_func** - checked function, if you marked field as required in `textarea` field you need to point one of the following checked functions:
    * **Length** - check value length, additional params must contain `min` and/or `max` values for checking.
    * **Date** - check if date is entered correctly.
    * **DateTime** - check if datetime is entered correctly.
    * **Preg** - check value with provided regular expression in `checker_params` field.
    * **Avail** - just check if value isn't 0 or empty string, additional function parameters are not used.
    * **Email** - check if value is written in valid email format.
    * **Captcha** - check if captcha is entered correctly, for `captcha` field type only.

You can inherit `BxDolFormCheckerHelper` class and add own checker functions, you will need to point your custom class in Form Object `params` array.
* **checker_params** - serialized array of `checker_func` parameters.
* **checker_error** - error message to show in case of checking function returns false.
* **db_pass** - function to pass value through before saving to database and after restoring from database (for example when date need to be converted from/to timestamp value), available values are the following:
    * **Int** - convert value to integer.
    * **Float** - convert value to floating point number.
    * **Date** - convert value to timestamp value before saving to database, and convert from timespamp value after restoring from database.
    * **DateTime** - convert value to timestamp value before saving to database, and convert from timespamp value after restoring from database.
    * **Xss** - it warns you that this text can contain XSS vulnerabilities and you need to be extra careful with this, and always use Forms engine to output string to the browser or use `bx_process_output` if going to output text manually.
    * **XssHtml** - this text cam have HTML tags, so perform XSS vulnerabilies cleaning before saving to database.
    * **All** - do not perform any conversion and pass text as it is, be careful with this, use it only when no other function can be used, and make all necessary security checking by yourself.
    * **Preg** - perform regular expression on the text before saving data to database, regular expression can be provided in db_params field.
    * **Tags** - tags are validated and correctly joined using delimiter symbol.
    * **Categories** - categories are validated and correctly joined using delimiter symbol.
    * **Boolean** - this is used for checkboxes with 'on' value which need to be converted into boolean value.
    * **Set** - convert set of values into bit integer before saving to database, and restore bit integer into array of values upon restoration from database, it can be used for `select_multiple` and `checkbox_set` field types. 

**Please note** that values for this field must be 1,2,4,8,... (values of power of 2); the max number of values are 31 for 32bit hardware and 63 for 64bit hardware.

You can inherit `BxDolFormCheckerHelper` class and add own **pass** functions, you will need to point your custom class in Form Object `params` array.

* **db_params** - serialized array of `db_pass` parameters.
* **editable** - allow to edit this field from admin forms builder.
* **deletable** - allow to delete this field from admin forms builder.

**4.** Add Form Fields and Form Displays associations, add records to `sys_form_display_inputs` table:

* **display_name** - name of the Form Display from `sys_form_displays` table.
* **input_name** - name of the Form Field from `sys_form_inputs` table.
* **visible_for_levels** - bit field with set of member level ids. To use member level id in bit field the level id minus 1 is used as power of 2, for example:
    * user level id = 1 -> 2^(1-1) = 1
    * user level id = 2 -> 2^(2-1) = 2
    * user level id = 3 -> 2^(3-1) = 4
    * user level id = 4 -> 2^(4-1) = 8
* **active** - **1** - form field displayed on form, or **0** - isn't displayed.
* **order** - fields are displayed in this order.

## Form Field Types

Detailed description of Form Field Types.

Almost all fields have the following common parameters:

* **object**
* **name**
* **type**
* **caption**
* **info**
* **required**
* **attrs**
* **attrs_tr**
* **attrs_wrapper**

We will not describe above list of parameters in every type, since they work the same way for all types.

The list below are field types with their unique parameters, which are designed especially for this field, or some parameters which work differently for the specified field type.

* **text** - text input field. It is displayed as regular single line text input.
Parameters:
    * **value** - default value, or empty if there is no default value.
    * **values** - not applicable here.
    * **checked** - not applicable here.
    * **collapsed** - not applicable here.
    * **html** - not applicable here.
checker_func
Can be used here: `Length, Preg, Avail, Email` 
Make no sense to use it here: `Date, DateTime, Captcha`
    * **db_pass**
Can be used here: `Int, Float, Xss, All, Preg, Tags, Categories` 
Make no sense to use it here: `Date, DateTime, XssHtml, Boolean, Set`
* **password** - password input field. It is displayed as HTML input element with invisible input.
Parameters:
    * **value** - default value, or empty if there is no default value.
    * **values** - not applicable here.
    * **checked** - not applicable here.
    * **collapsed** - not applicable here.
    * **html** - not applicable here.
    * **checker_func**  
Can be used here: `Length, Preg, Avail`.  
Make no sense to use it here: `Date, DateTime, Captcha, Email`.
    * **db_pass**  
Can be used here: `Xss, All`.  
Make no sense to use it here: `Int, Float, Date, DateTime, XssHtml, Boolean, Set, Preg, Tags, Categories`.
* **textarea** - multiline input field. It can be displayed as regular textarea field or as visual HTML editor.
Parameters:
    * **value** - default value, or empty if there is no default value.
    * **values** - not applicable here.
    * **checked** - not applicable here.
    * **collapsed** - not applicable here.
    * **html** - use visual editor or not.
* **0** - no visual editor, leave textarea field as it is.
* **1** - standard(default) visual editor.
* **2** - full visual editor.
* **3** - mini visual editor.