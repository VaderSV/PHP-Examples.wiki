# PHP 7. What's new!

## Grouping  `use`

Prior to PHP 7: 
```
use Framework\Module\Foo;
use Framework\Module\Bar;
use Framework\Module\Baz;
```
In PHP 7:
```
use Framework\Module\{Foo, Bar, Baz};
```

## Combined Comparison Operator
```
 a <=> b 

if a > b // 1  
if a = b // 0
if a < b // -1
```
Examples:
```
var_dump('PHP' <=> 'Node');          // int(1)
var_dump(123 <=> 456);               // int(-1)
var_dump(['a', 'b'] <=> ['a', 'b']); // int(0)
```
## Expectations

Example: `void assert (mixed $expression [, string|Exception $message]);`
```
ini_set('assert.exception', 1);
class CustomError extends AssertionError {}
assert(false, new CustomError('Error in code'));
```
##  intdiv()
Example: `var_dump(intdiv(10, 3)); // int(3)`

## Operator ??
Prior to PHP 7: 
```
$route = isset($_GET['route']) ? $_GET['route'] : 'index';
$route = @$_GET['route']) ?: 'index';
```
In PHP 7:
```
$route = $_GET['route'] ?? 'index';
```
## Scalar types
Adding "new" types.

* string 
* int
* float
* bool
Example:
```
// Coercive mode
function sumOfInts(int $ints)
{
    return array_sum($ints);
}
 
var_dump(sumOfInts(2, '3', 4.1)); // int(9)
```
if you want to enable strict type checking is necessary to add a line `declare(strict_types=1);`

```
declare(strict_types=1);
 
function multiply(float $x, float $y)
{
    return $x * $y;
}
 
function add(int $x, int $y)
{
    return $x + $y;
}
 
var_dump(multiply(2, 3.5)); // float(7)
var_dump(add('2', 3)); // Fatal error: Uncaught TypeError: Argument 1 passed to add() 
must be of the type integer, string given...
```
## Return Types
```
function arraysSum(array ...$arrays): array
{
    return array_map(function(array $array): int {
        return array_sum($array);
    }, $arrays);
}
 
print_r(arraysSum([1,2,3], [4,5,6], [7,8,9]));
Array
(
    [0] => 6
    [1] => 15
    [2] => 24
)
```
When using inheritance in classes, methods subsidiaries must comply ads return types
specified in the parent class / interface
```
class A {}
class B extends A {}
 
class C
{
    public function test() : A
    {
        return new A;
    }
}
 
class D extends C
{
    // overriding method C::test() : A
    public function test() : B // Fatal error due to variance mismatch
    {
        return new B;
    }
}
```
Return
```
class A {}
 
interface SomeInterface
{
    public function test() : A;
}
 
class B implements SomeInterface
{
    public function test() : A // Окей
    {
        return null; // Fatal error: Uncaught TypeError: Return value of B::test() must be an instance of A, null returned...
    }
}
```
## Anonymous classes
Prior to PHP 7: 
```
class Logger
{
    public function log($msg)
    {
        echo $msg;
    }
}
$util->setLogger(new Logger());
```
In PHP7:
```
$util->setLogger(new class {
    public function log($msg)
    {
        echo $msg;
    }
});
```

## Method Call in function 
Prior to PHP 7:
```
$getXCB = function() {return $this->x;};
$getX = $getXCB->bindTo(new A, 'A'); // биндим А к лямбде
echo $getX(); // 1
```
In PHP7:
```
$getX = function() {return $this->x;};
echo $getX->call(new A); // 1
```


