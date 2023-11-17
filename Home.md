# typingchecker package wiki
If you use typing annotations in your python script, you can check them dynamically with this package.
Just add the `check_types()` function as decorator to your functions.

## The type hint `float`
By default, using the type hint `float` also allows `int` variables. In this case, the given int variables are automatically converted to `float`. By setting the parameter `strictfloat = True` you can prevent this (then `int` variables raise errors).

## Parameters of the `check_types` decorator function:
* `warnings`: _True/False_ || _optional, default=True_ || If True print a warning, when a type hint of a variable cannot be checked
* `strictfloat`: _True/False_ || _optional, default=False_ || If True, ints will raise an error if a float is expected, by default False, in which case ints will be converted to floats

## Example:
<pre><code>from typingchecker import check_types
from typing import Union

class needed_class:
    def __init__(self, var) -> None:
        self.var = var

class checked_class:
    @check_types() # here you use the decorator to check the types
    def __init__(
        self,
        a: int,
        b: list[list[int]],
        c: Union[needed_class, list[needed_class]],
        d: float | list[float],
        e: dict[str, int],
    ):
        pass

# this should raise no error
checked_class(
        1,
        [[1]],
        needed_obj,
        1.0,
        {"a": 1},
    )

# this should raise a TypeError because a is not an int
checked_class(
        "1",
        [[1]],
        needed_obj,
        1.0,
        {"a": 1},
    )

</code></pre>