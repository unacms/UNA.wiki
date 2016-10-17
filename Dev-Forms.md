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
    * **csrf** - array of Cross-site request forgery attack prevention parameters, for now only one boolean parameter is supported **disabled**, so it can be disabled for particular form.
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
* **type** - form field type, for now the following types are supported:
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
detailed description of every type will be described below.

