Every form needs to render in one form or another. In order to make form rendering as possible, Formjack allows you to use layouts and it also allows you to build your own custom and reusable layouts.

## 1. Background

Everytime you call the `render` or `renderField` method, Formjack will render those fields by calling the `renderField` method of a layout. Layout then checks which field is he working with and then decides how to render it. Layout then sets up wrappers around the field and renders the field and label (if defined) within that wrapper by calling the `render` (or `renderChoice`) and `renderLabel` methods of that same field instance.

## 2. Usage

In order to apply a layout to a form you first need to create a new Formjack\Form instance.

```
<?php

use Formjack\Form;

$contactForm = new Form();
```

After that you can apply a custom or a build in layout by calling the setLayout() method.

```
<?php

use Formjack\Form;
use My\App\CustomLayout;

$contactForm = new Form();
$contactForm->setLayout(new CustomLayout())
```

If you don't define which layout should the form use, Formjack will use the built in **\Formjack\Layout\DefaultLayout** layout.

## 3. Provided layouts

* **\Formjack\Layout\DefaultLayout** - default layout

*More layouts comming soon!*

## 4. Custom layouts

You can easily create and use your own custom layouts just by extending the **\Formjack\Layout\AbstractLayout** abstract class (or by extending the provided **\Formjack\Layout\DefaultLayout**) and then "loading" it as mentioned in the second step. In order to get a better understanding on how layouts really work take a look at the provided default layout.