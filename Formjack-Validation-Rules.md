## Formjack Validation Rules


## NotEmpty

```
<?php

use Formjack\Rule\NotEmpty;

$rules = array(
  new NotEmpty($invalidMessage = '', $negate = false)
);

```

### Arguments:

* **$invalidMessage** (optional/string): Message that will describe the validation error.
* **$negate** (optional/bool): If `true` rule will be negated. Default: `false`.

### Description:

Checks if the value is empty or not.

### Invalid when:

Field value is empty when `$negate` is set to `false`.

## Checked

```
<?php

use Formjack\Rule\Checked;

$rules = array(
  new Checked($invalidMessage = '', $negate = false)
);

```

### Arguments:

* **$invalidMessage** (optional/string): Message that will describe the validation error.
* **$negate** (optional/bool): If `true` rule will be negated. Default: `false`.

### Description:

Checks if the checkbox is checked or not.

### Invalid when:

Checkbox is left unchecked when `$negate` is set to `false`.

## Email

```
<?php

use Formjack\Rule\Email;

$rules = array(
  new Email($invalidMessage = '', $negate = false)
);

```

### Arguments:

* **$invalidMessage** (optional/string): Message that will describe the validation error.
* **$negate** (optional/bool): If `true` rule will be negated. Default: `false`.

### Description:

Checks if the value is a valid email or not.

### Invalid when:

Value is not a valid email if the `$negate` is set to `false`.

## Numeric

```
<?php

use Formjack\Rule\Numeric;

$rules = array(
  new Numeric($invalidMessage = '', $negate = false)
);

```

### Arguments:

* **$invalidMessage** (optional/string): Message that will describe the validation error.
* **$negate** (optional/bool): If `true` rule will be negated. Default: `false`.

### Description:

Checks whether the field value is a number or a numeric string.

### Invalid when:

Value is not a number or numeric string when `$negate` is set to `false`.

## Length

```
<?php

use Formjack\Rule\Length;

$rules = array(
  new Length($min = null, $max = null, $inclusive = false, $invalidMessage = '', $negate = false)
);

```

### Arguments:

* **$min** (optional/int): Minimum length
* **$max** (optional/int): Maximum length
* **$inclusive** (optional/bool): Min and max value are included (turns `>` and `<` into `>=` and `<=`)
* **$invalidMessage** (optional/string): Message that will describe the validation error.
* **$negate** (optional/bool): If `true` rule will be negated. Default: `false`.

### Description:

Checks whether the field value is a number or a numeric string.

### Invalid when:

Value length is not within given range when `$negate` is set to `false`.

## CompanyVAT

```
<?php

use Formjack\Rule\CompanyVAT;

$rules = array(
  new CompanyVAT($countryCode, $invalidMessage = '', $negate = false)
);

```

### Arguments:

* **$countryCode** (required/string): Country code. List of avaliable countries can be found here: http://ec.europa.eu/taxation_customs/vies/
* **$invalidMessage** (optional/string): Message that will describe the validation error.
* **$negate** (optional/bool): If `true` rule will be negated. Default: `false`.

### Description:

Checks if the value is empty or not.

### Invalid when:

Value is not a valid company VAT number when `$negate` is set to `false`.

## When

```
<?php

use Formjack\Rule\When;

$rules = array(
  new When(callable $condition = function ($values) { ... }, array $children = array())
);

```

### Arguments:

* **$condition** (required/callable): Callable function that returns eather true of false. If `true`, rules defined in the second param will be taken into account during the validation. If `false`, rules defined in the second param won't be taken into account during the validation. Callable function will receive `$values` array in which values of all submitted field can be found.
* **$children** (optional/array): Array of child rules that will be used in the validation process only if the `$condition` function returns `true`.

### Description:

Conditional validation rule.
