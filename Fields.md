# Formjack Fields

## TextField

```
<?php

use Formjack\Field\TextField;

// ...

$form->addField(new TextField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**value** (string):

* Defines the default (initial) field value
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`


## EmailField

```
<?php

use Formjack\Field\EmailField;

// ...

$form->addField(new EmailField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**value** (string):

* Defines the default (initial) field value
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`

## NumberField

```
<?php

use Formjack\Field\NumberField;

// ...

$form->addField(new NumberField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**value** (string):

* Defines the default (initial) field value
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`

## PasswordField

```
<?php

use Formjack\Field\PasswordField;

// ...

$form->addField(new PasswordField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**value** (string):

* Defines the default (initial) field value
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`

## TextareaField

```
<?php

use Formjack\Field\TextareaField;

// ...
$form->addField(new TextareaField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**value** (string):

* Defines the default (initial) field value
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`

## SelectField

```
<?php

use Formjack\Field\SelectField;

// ...
$form->addField(new SelectField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**multiselect** (bool):

* Used to define where there the select field is a multi select field
* Default value: `false`

**choices** (string):

* Array of choices where the key is the submitted value and the value is a description/label/text shown in the list
* Default value: `array()`

**value** (string|array)

* Sets the initial (default) value. If field is a multi select field you can specify an array of defaults.
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`

## RadioGroup

```
<?php

use Formjack\Field\RadioGroup;

// ...
$form->addField(new RadioGroup($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**choices** (string):

* Array of choices where the key is the submitted value and the value is a description/label/text shown in the list
* Default value: `array()`

**value** (string)

* Defines the default (initial) field value
* Default value: `null`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`

## CheckboxField

```
<?php

use Formjack\Field\CheckboxField;

// ...
$form->addField(new CheckboxField($name, $options, $rules));

// ...
```

### Arguments:

* **$name** (required/string): Field name
* **$options** (optional/array): Array of field options
* **$rules** (optional/array): Array of rules

### Options:

**value** (bool)

* If `false` checkbox will be unselected by default. If `true` checkbox will be selected by default
* Default value: `false`

**attributes** (array):

* Array of key => value pairs where the key is the field attribute and the value is the actual attribute value
* Default value: `array()`
