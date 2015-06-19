Forms.php file example in which our form fields are defined:

```
<?php

include 'Formjack/Formjack.php';

use Formjack\Form;
use Formjack\Field\TextField;
use Formjack\Field\EmailField;
use Formjack\Field\NumberField;
use Formjack\Field\CheckboxField;
use Formjack\Field\SelectField;
use Formjack\Field\TextareaField;
use Formjack\Field\RadioGroup;
use Formjack\Rule\Email;
use Formjack\Rule\NotEmpty;
use Formjack\Rule\Length;
use Formjack\Rule\CompanyVAT;
use Formjack\Rule\Checked;
use Formjack\Rule\When;

$contact = new Form(array(
    new TextField(
        'name',
        array(
            'attributes' => array(
                'id'          => 'field-name',
                'placeholder' => 'John Doe'
            )
        ),
        array(
            new NotEmpty('Please enter your name.'),
            new Length( 1, null, false, 'Your name should contain from 2 or more characters.' )
        )
    ),
    new EmailField(
        'email',
        array(
            'attributes' => array(
                'id'          => 'field-email',
                'placeholder' => 'email@example.com'
            )
        ),
        array(
            new NotEmpty( 'Please enter your email address.' ),
            new Email( 'Email is invalid.' )
        )
    ),
    new TextField(
        'phone',
        array(
            'attributes' => array(
                'id'          => 'field-phone',
                'placeholder' => '(###) #### ###'
            )
        ),
        array(
            new NotEmpty( 'Please enter your phone number.' )
        )
    ),
    new NumberField(
        'age',
        array(
            'attributes' => array(
                'id'          => 'field-age',
                'placeholder' => 'How old are you?'
            )
        ),
        array(
            new NotEmpty( 'Please enter your age.' )
        )
    ),
    new TextField(
        'vat_number',
        array(
            'attributes' => array(
                'id'          => 'field-var_number',
                'placeholder' => '12345678912'
            )
        ),
        array(
            new When(function (array $values) {
                return ($values['vat_number'] == '')? false : true;
            }, array(
                new CompanyVAT(CompanyVAT::COUNTRY_HR, 'VAT code is not valid.')
            ))
        )
    ),
    new SelectField(
        'langs',
        array(
            'multiselect' => true,
            'attributes'  => array( 'id' => 'field-langs' ),
            'choices'     => array(
                'php'        => 'PHP',
                'c'          => 'C',
                'c++'        => 'C++',
                'C#'         => 'C#',
                'Ruby'       => 'Ruby',
                'Python'     => 'Python'
            ),
            'value'       => array( 'php', 'c++' )
        ),
        array(
            new NotEmpty( 'You must select at least one preferred language.' )
        )
    ),
    new SelectField(
        'gender',
        array(
            'attributes'  => array( 'id' => 'field-gender' ),
            'choices'     => array(
                ''          => 'Choose your gender',
                'male'      => 'Male',
                'female'    => 'Female'
            ),
            'value'       => 'male'
        ),
        array(
            new NotEmpty( 'You must select a gender' )
        )
    ),
    new RadioGroup(
        'what_are_you',
        array(
            'attributes' => array( 'class' => 'option' ),
            'choices'    => array(
                'human'     => 'Human',
                'robot'     => 'Robot'
            ),
            'value'     => 'robot'
        ),
        array(
            new NotEmpty( 'What are you???' )
        )
    ),
    new TextareaField(
        'comment',
        array(
            'attributes' => array( 'id' => 'field-comment' ),
            'value'      => 'Lorem ipsum'
        ),
        array(
            new NotEmpty( 'You must write something.' )
        )
    ),
    new CheckboxField(
        'terms',
        array(
            'attributes' => array( 'id' => 'field-terms' )
        ),
        array(
            new Checked( 'You must accept the terms.' )
        )
    )
));
```

Index.php file example which represents the app view:

```
<?php

include 'forms.php';

if ( $_SERVER['REQUEST_METHOD'] == 'POST' ) {
    $contact->bind($_POST);
    if ($contact->isValid()) {
        echo '<pre>';
        var_dump($contact->getFieldValues());
        echo '</pre>';
    } else {
        echo '<pre>';
        var_dump($contact->getErrors());
        echo '</pre>';
    }
}

?>

<form action="index.php" method="POST">
    <label>Full name:</label><br />
    <?php $contact->renderField('name'); ?><br /><br />
    <label>Email address:</label><br />
    <?php $contact->renderField('email'); ?><br /><br />
    <label>Phone number:</label><br />
    <?php $contact->renderField('phone'); ?><br /><br />
    <label>Age:</label><br />
    <?php $contact->renderField('age'); ?><br /><br />
    <label>Company VAT:</label><br />
    <?php $contact->renderField('vat_number'); ?><br /><br />
    <label>Preferred languages:</label><br />
    <?php $contact->renderField('langs'); ?><br /><br />
    <label>Gender:</label><br />
    <?php $contact->renderField('gender'); ?><br /><br />
    <label>What are you:</label><br />
    <?php $contact->renderField('what_are_you'); ?><br /><br />
    <label>Comment:</label><br />
    <?php $contact->renderField('comment'); ?><br /><br />
    <?php $contact->renderField('terms'); ?> Accept Terms<br /><br />
    <input type="submit" value="Send" />
</form>
```