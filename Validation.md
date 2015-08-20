# List of available fields:

* [NotEmpty](#notempty)
* [Email](#email)
* [Numeric](#numeric)
* [Length](#length)
* [CompanyVAT](#companyvat)
* [Checked](#checked)
* [When](#when)

# NotEmpty

```
<?php

use Formjack\Rule\NotEmpty;

$rules = array(
	new NotEmpty($invalidMessage, $negate)
);
```

## Description:

Checks whether the given value is empty or not.

## Parameters:

* **$invalidMessage** *(string) (optional)*  
Message that will describe the validation error.  
Default: `''`

* **$negate** *(bool) (optional)*  
Inverse logic.  
Default: `false`

## Returns:

Returns `true` if the given value is not empty. Returns `false` otherwise.  
**NOTE**: If `$negate` is set to `true` return value will be negated.

# Email

```
<?php

use Formjack\Rule\Email;

$rules = array(
	new Email($invalidMessage, $negate)
);

```

## Description:

Checks if the given value is a valid email address.

## Parameters:

* **$invalidMessage** *(string) (optional)*  
Message that will describe the validation error.  
Default: `''`

* **$negate** *(bool) (optional)*  
Inverse logic.  
Default: `false`

## Returns:

Returns `true` if the given value is a valid email address. Returns `false` otherwise.  
**NOTE**: If `$negate` is set to `true` return value will be negated.

# Numeric

```
<?php

use Formjack\Rule\Numeric;

$rules = array(
	new Numeric($invalidMessage, $negate)
);
```

## Description

Checks whether the given value is a valid number.

## Parameters

* **$invalidMessage** *(string) (optional)*  
Message that will describe the validation error.  
Default: `''`

* **$negate** *(bool) (optional)*  
Inverse logic.  
Default: `false`

## Returns

Returns `true` if the given value is a valid number. Returns `false` otherwise.  
**NOTE**: If `$negate` is set to `true` return value will be negated.

# Length

```
<?php

use Formjack\Rule\Length;

$rules = array(
	new Length($min, $max, $inclusive, $invalidMessage, $negate)
);
```

## Description:

Checks whether the length of a given value is within defined range.

## Parameters:

* **$min** *(int|null) (optional)*  
Min length. If `null`, validator will not validate min length.  
Default: `null`

* **$max** *(int|null) (optional)*  
Max length. If `null`, validator will not validate max length.  
Default: `null`

* **$inclusive** *(bool) (optional)*  
Allow for the value to me equal to `min` and `max` values.   
Default: `false`

* **$invalidMessage** *(string) (optional)*  
Message that will describe the validation error.  
Default: `''`

* **$negate** *(bool) (optional)*  
Inverse logic.  
Default: `false`

## Returns:

Returns `true` if the length of a given value is within defined range. Returns `false` otherwise.  
**NOTE**: If `$negate` is set to `true` return value will be negated.

# CompanyVAT

```
<?php

use Formjack\Rule\CompanyVAT;

$rules = array(
	new CompanyVAT($countryCode, $invalidMessage, $negate)
);
```

## Description:

Checks whether the given values is a valid company VAT number.

## Parameters:

* **$countryCode** *(string) (required)*  
Country code. List of avaliable countries can be found here: http://ec.europa.eu/taxation_customs/vies/

* **$invalidMessage** *(string) (optional)*  
Message that will describe the validation error.  
Default: `''`

* **$negate** *(bool) (optional)*  
Inverse logic.  
Default: `false`

## Returns:

Returns `true` if the given value is a valid company VAT number. Returns `false` otherwise.  
**NOTE**: If `$negate` is set to `true` return value will be negated.

# Checked

```
<?php

use Formjack\Rule\Checked;

$rules = array(
	new Checked($invalidMessage, $negate)
);
```

## Description:

Checks whether the checkbox is checked or not.

## Parameters:

* **$invalidMessage** *(string) (optional)*  
Message that will describe the validation error.  
Default: `''`

* **$negate** *(bool) (optional)*  
Inverse logic.  
Default: `false`

## Returns:

Returns `true` if the checkbox is checked. Returns `false` otherwise.  
**NOTE**: If `$negate` is set to `true` return value will be negated.

# When

```
<?php

use Formjack\Rule\When;

$condition = function($values) {
	// logic
}

$rules = array(
	new When($condition, $children)
);
```

## Description:

Conditional validation.

## Parameters:

* **$condition** *(callable) (required)*  
Callable function that returns a boolean value. If return value is `true` rules defined within the second parameter will be taken into account during the validation. If return value is `false` rules defined within the second parameter won't be taken into account during the validation. Callable function always recieves array of form field values as it's first parameter.  

* **$children** *(array) (optional)*  
Array of rules that will be used in the validation process if the `$condition` function returns `true`.  
Default: `array()`