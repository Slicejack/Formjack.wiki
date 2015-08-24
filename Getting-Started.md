Formjack is a open source PHP library that helps you to build and validate custom forms with ease. Keep in mind that this library is still in heavy development stage which means that the API and their implementation could change slightly in the future (but we try to avoid that as much as possible).

## Installation

You can install the Formjack library simply by cloning it into the targeted project directory (or by downloading the zip archive). After that you will also need to include the Formjack library into your project.

```
<?php

include 'lib/Formjack/Formjack.php';
```

## Basic usage

After you've successfully installed and included Formjack library into your project you can start building your own custom forms. Here is an example that shows how you can use Formjack to build a fairly simple contact form.


```
<?php

include 'lib/Formjack/Formjack.php';

use Formjack\Form;
use Formjack\Field\TextField;
use Formjack\Field\EmailField;
use Formjack\Field\TextareaField;

$form = new Form();
$form
	->addField(new TextField(
		'first_name',
		array(
			'label' => 'First Name:'
		)
	))
	->addField(new TextField(
		'last_name',
		array(
			'label' => 'Last Name:'
		)
	))
	->addField(new EmailField(
		'email',
		array(
			'label' => 'Email:'
		)
	))
	->addField(new TextareaField(
		'message',
		array(
			'label' => 'Message:'
		)
	))
;
```

Since Formjack can be used to both build and validate the forms you can also add validation rules to the form fields.

```
<?php

include 'lib/Formjack/Formjack.php';

use Formjack\Form;
use Formjack\Field\TextField;
use Formjack\Field\EmailField;
use Formjack\Field\TextareaField;
use Formjack\Rule\NotEmpty;
use Formjack\Rule\Email;

$form = new Form();
$form
	->addField(new TextField(
		'first_name',
		array(
			'label' => 'First Name:'
		),
		array(
			new NotEmpty('Please enter your first name.')
		)
	))
	->addField(new TextField(
		'last_name',
		array(
			'label' => 'Last Name:'
		),
		array(
			new NotEmpty('Please enter your last name.')
		)
	))
	->addField(new EmailField(
		'email',
		array(
			'label' => 'Email:'
		),
		array(
			new NotEmpty('Please enter your email.'),
			new Email('Please enter a valid email.')
		)
	))
	->addField(new TextareaField(
		'message',
		array(
			'label' => 'Message:'
		)
	))
;
```

Let's now render the form within the view file. Keep in mind that the view file needs to be aware of the form instance you've just created.

```
<form name="contact" action="handler.php" method="POST">
	<?php $form->render(); ?>
	<input type="submit" value="Submit" />
</form>
```
Wanna render each field separately? You can do that as well!
```
<form name="contact" action="handler.php" method="POST">
	<div class="colum-left">
		<?php $form->renderField('first_name'); ?>
		<?php $form->renderField('last_name'); ?>
		<?php $form->renderField('email'); ?>
	</div>
	<div class="column-right">
		<?php $form->renderField('message'); ?>
		<input type="submit" value="Submit" />
	</div>
</form>
```

## Data binding and validation

Formjack doesn't bind data automatically so you will need to write a custom form submission handler. Here is a simple example:

```
<?php

if ($_SERVER['REQUEST_METHOD'] == 'POST') {
	$form->bind($_POST); // binds the submited data
	if ($form->isValid()) { // checks if submission is valid
		// Success
	} else {
		// Fail
	}
}
```

Formjack also provides you with few methods that you can use to fetch the validation errors and form data as well.

```
<?php

// Get validation errors
$errors = $form->getErrors();

// Get form data
$data = $form->getData();
```

Bare in mind that usage of those methods only makes sense after the binding process.

## Wanna learn more?

If you wish to learn more about Formjack and stuff that you can make with it, read on...

- [Fields](#) - Learn more about the available fields and how to use them
- [Validation](#) - Validation rules that you can bind to your form fields
- [Layouts](#) - Customize the looks and feels of the form