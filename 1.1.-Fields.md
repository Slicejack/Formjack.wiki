# List of available fields:

* [TextField](#textfield) - simple text field
* [EmailField](#emailfield) - simple email field
* [NumberField](#numberfield) - simple number field
* [PasswordField](#passwordfield) - simple password field
* [TextareaField](#textareafield) - larger textarea field
* [SelectField](#selectfield) - select field (with multiselect option)
* [CountrySelectField](#countryselectfield) - country select field (with multiselect option)
* [StateSelectField](#stateselectfield) - US state select field (with multiselect option)
* [ProvinceSelectField](#provinceselectfield) - Canadian province select field (with multiselect option)
* [CheckboxField](#checkboxfield) - simple checbox
* [CheckboxGroup](#checkboxgroup) - checkbox collection
* [RadioGroup](#radiogroup) - radio button collection

# TextField

## Usage:

```
<?php

use Formjack\Field\TextField;

$form->addField(new TextField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **value** *(string)*  
Initial field value.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# EmailField

## Usage:

```
<?php

use Formjack\Field\EmailField;

$form->addField(new EmailField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **value** *(string)*  
Initial field value.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# NumberField

```
<?php

use Formjack\Field\NumberField;

$form->addField(new NumberField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **value** *(string)*  
Initial field value.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# PasswordField

```
<?php

use Formjack\Field\PasswordField;

$form->addField(new PasswordField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **value** *(string)*  
Initial field value.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# TextareaField

```
<?php

use Formjack\Field\TextareaField;

$form->addField(new TextareaField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **value** *(string)*  
Initial field value.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# SelectField

```
<?php

use Formjack\Field\SelectField;

$form->addField(new SelectField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **multiselect** *(bool)*  
Enable/disable multiselect.  
Default: `false`

* **choices** *(string|null)*  
Array of `'key' => 'value'` pairs where key represents the value that will be submited while value represents the choice label.  
Default `array()`

* **value** *(array|string|null)*  
Preselected value. If `multiselect` is set to `true` you can also specify an array of preselected values.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# CountrySelectField

```
<?php

use Formjack\Field\CountrySelectField;

$form->addField(new CountrySelectField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **multiselect** *(bool)*  
Enable/disable multiselect.  
Default: `false`

* **value** *(array|string|null)*  
Preselected value. If `multiselect` is set to `true` you can also specify an array of preselected values.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# StateSelectField

```
<?php

use Formjack\Field\StateSelectField;

$form->addField(new StateSelectField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **multiselect** *(bool)*  
Enable/disable multiselect.  
Default: `false`

* **value** *(array|string|null)*  
Preselected value. If `multiselect` is set to `true` you can also specify an array of preselected values.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# ProvinceSelectField

```
<?php

use Formjack\Field\ProvinceSelectField;

$form->addField(new ProvinceSelectField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **multiselect** *(bool)*  
Enable/disable multiselect.  
Default: `false`

* **value** *(array|string|null)*  
Preselected value. If `multiselect` is set to `true` you can also specify an array of preselected values.  
Default: `''`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# CheckboxField

```
<?php

use Formjack\Field\CheckboxField;

$form->addField(new CheckboxField($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field label.  
Default: `''`

* **value** (bool)  
Initial value.  
Default: `false`

* **attributes** (array)  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# CheckboxGroup

```
<?php

use Formjack\Field\CheckboxGroup;

$form->addField(new CheckboxGroup($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field group label.  
Default: `''`

* **choices** *(array)*  
Array of `'key' => 'value'` pairs where key represents the value that will be submited while value represents the choice label.  
Default `array()`

* **value** *(array|string|null)*  
Preselected value(s).  
Default: `array()`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`

# RadioGroup

```
<?php

use Formjack\Field\RadioGroup;

$form->addField(new RadioGroup($name, $options, $rules));
```

## Parameters:

* **$name** *(string) (required)*  
Field name

* **$options** *(array) (optional)*  
Array of field options  
Default: `array()`

* **$rules** *(array) (optional)*  
Array of validation rules  
Default: `array()`

## Available options:

* **label** *(string)*  
Field group label.  
Default: `''`

* **choices** *(array)*  
Array of `'key' => 'value'` pairs where key represents the value that will be submited while value represents the choice label.  
Default `array()`

* **value** *(string|null)*  
Preselected value.
Default: `null`

* **attributes** *(array)*  
Array of `'key' => 'value'` pairs where key is the field attribute and value is the actual attribute value.  
Default: `array()`