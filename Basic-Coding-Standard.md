# Basic Coding Standard

## This section specifies the coding standards with which the team has developed the project. 

We used the package PHPCodeSniffer (https://github.com/squizlabs/PHP_CodeSniffer) to scan our code and make sure it was written according to multiple coding standards, which are: 
* PEAR (https://pear.php.net/manual/en/standards.php)
* PHPCS (https://github.com/squizlabs/PHP_CodeSniffer)
* Zend (https://framework.zend.com/manual/2.4/en/ref/coding.standard.html)
* PSR1 (https://www.php-fig.org/psr/psr-1/)
* PSR2 (https://www.php-fig.org/psr/psr-2/) 
* Squiz & MySource (https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/MySource/ruleset.xml)

some guides were: 
* https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md - https://guidelines.spatie.be/code-style/laravel-php

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

## 1. Overview

- Files MUST use only `<?php` and `<?=` tags.

- Files MUST use only UTF-8 without BOM for PHP code.

- Class names MUST be declared in `StudlyCaps`.

- Class constants MUST be declared in all upper case with underscore separators.

- Class variables MUST be declared in `camelCase`.

- Method names MUST be declared in `camelCase`.

## 2. Files

### 2.1. PHP Tags

PHP code MUST use the long `<?php ?>` tags or the short-echo `<?= ?>` tags; it
MUST NOT use the other tag variations.

### 2.2. Character Encoding

PHP code MUST use only UTF-8 without BOM.

~~~

## 3. Namespace and Class Names


This means each class is in a file by itself, and is in a namespace of at
least one level: a top-level vendor name.

Class names MUST be declared in `StudlyCaps`.

Code written for PHP 8 and after MUST use formal namespaces.

For example:

~~~php
<?php

namespace Vendor\Model;

class Foo
{
}
~~~


## 4. Class Constants, Properties, Methods and Variables

The term "class" refers to all classes, interfaces, and traits.

### 4.1. Constants

Class constants MUST be declared in all upper case with underscore separators.
For example:

~~~php
<?php
namespace Vendor\Model;

class Foo
{
    const VERSION = '1.0';
    const DATE_APPROVED = '2012-06-01';
}
~~~

### 4.2. Properties

This guide intentionally avoids any recommendation regarding the use of
`$StudlyCaps`, `$camelCase`, or `$under_score` property names.

Whatever naming convention is used SHOULD be applied consistently within a
reasonable scope. That scope may be vendor-level, package-level, class-level,
or method-level.

### 4.3. Methods

Method names 
It is RECOMMENDED to call the methods with a single word but it is MUST be declared in `camelCase()`.

~~~php
<?php
/*
|--------------------------------------------------------------------------
| Author: Sebastian Arboleda Botero
| Email:  sarboledab@eafit.edu.co
|--------------------------------------------------------------------------
*/

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\PetItem;

class PetItemController extends Controller
{

    public function show($id)
    {
        try {
            $data = []; //to be sent to the view
            $petItem = PetItem::findOrFail($id);
            $data["title"] = $petItem->getName();
            $data["petItem"] = $petItem;
            return view('petItem.show')->with("data", $data);
        } catch (\Throwable $th) {
            return back()->with('danger', 'Pet Item not found!');
        }
    }
~~~

### 4.4. VARIABLES

Variables names 
It is RECOMMENDED to call the variables with a single word but it is MUST be declared in `camelCase()`.

~~~php
<?php
/*
|--------------------------------------------------------------------------
| Author: Sebastian Arboleda Botero
| Email:  sarboledab@eafit.edu.co
|--------------------------------------------------------------------------
*/

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\PetItem;

class PetItemController extends Controller
{

    public function show($id)
    {
        try {
            $data = []; //to be sent to the view
            $petItem = PetItem::findOrFail($id);
            $data["title"] = $petItem->getName();
            $data["petItem"] = $petItem;
            return view('petItem.show')->with("data", $data);
        } catch (\Throwable $th) {
            return back()->with('danger', 'Pet Item not found!');
        }
    }
~~~

## 5. ifs, while, try/catch and for

### 5.1. ifs

in Blade

It is MUST to have a good indentation and continue on the line below after the @if ()

in Blade

~~~php
@if($loop->iteration <= 2) 
  <th scope="row">
    <a href="{{ route('petItem.show', ['id' => $petItem->getId() ]) }}"> {{ $petItem->getId() }} </a>
  </th>
@else
  <td>
    <a href="{{ route('petItem.show', ['id' => $petItem->getId() ]) }}"> {{ $petItem->getId() }} </a>
  </td>
@endif
~~~

in controllers and the rest of the code

~~~php
<?php
/*
|--------------------------------------------------------------------------
| Author: Sebastian Arboleda Botero
| Email:  sarboledab@eafit.edu.co
|--------------------------------------------------------------------------
*/

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\PetItem;

class PetItemController extends Controller
{

    public function show($id)
    {
        $data = []; //to be sent to the view
        $petItem = PetItem::findOrFail($id);
        $data["title"] = $petItem->getName();
        $data["petItem"] = $petItem;

        if ($data == true) {
            return view('petItem.show')->with("data", $data);
        } else {
            return back()->with('danger', 'Pet Item not found!');
        }
        
    }
}
~~~


