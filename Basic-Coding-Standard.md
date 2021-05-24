# Basic Coding Standard

## This section specifies the coding standards with which the team has developed the project. 

We used the package PHPCodeSniffer (https://github.com/squizlabs/PHP_CodeSniffer) to scan our code and make sure it was written according to multiple coding standards, which are: 
* PEAR (https://pear.php.net/manual/en/standards.php)
* PHPCS (https://github.com/squizlabs/PHP_CodeSniffer)
* Zend (https://framework.zend.com/manual/2.4/en/ref/coding.standard.html)
* PSR1 (https://www.php-fig.org/psr/psr-1/)
* PSR2 (https://www.php-fig.org/psr/psr-2/) 
* Squiz & MySource (https://github.com/squizlabs/PHP_CodeSniffer/blob/master/src/Standards/MySource/ruleset.xml)

## 1. Install PHPCodeSniffer

Follow the instructions found at: https://github.com/squizlabs/PHP_CodeSniffer/blob/master/README.md

## 2. Run the PHPCodeSniffer

### 2.1 Checking files and folders

~~~
$ phpcs /path/to/code/myfile.inc
$ phpcs /path/to/code/my_dir

~~~
After PHP_CodeSniffer has finished processing your files, you will get an error report. The report lists both errors and warnings for all files that violated the coding standard. The output looks like this:

~~~
$ phpcs /path/to/code/myfile.php

FILE: /path/to/code/myfile.php
--------------------------------------------------------------------------------
FOUND 5 ERROR(S) AND 1 WARNING(S) AFFECTING 5 LINE(S)
--------------------------------------------------------------------------------
  2 | ERROR   | Missing file doc comment
 20 | ERROR   | PHP keywords must be lowercase; expected "false" but found
    |         | "FALSE"
 47 | ERROR   | Line not indented correctly; expected 4 spaces but found 1
 47 | WARNING | Equals sign not aligned with surrounding assignments
 51 | ERROR   | Missing function doc comment
 88 | ERROR   | Line not indented correctly; expected 9 spaces but found 6
--------------------------------------------------------------------------------

~~~

## 3. Additional standards

### 3.1 Models
All models must include a line comment with the attributes for the model. 

~~~
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;


class Foundation extends Model
{
    use HasFactory;

**    //attributes id, name, email, description, created_at, updated_at**
    protected $fillable = ['name','email','description'];
}
~~~