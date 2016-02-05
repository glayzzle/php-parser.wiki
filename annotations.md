# The purpose

The parser *MUST* extract any docblock, and make them available into the AST.

An docblock is a META definition of an element, so it *MUST* be attached to the corresponding node, and should not be an standalone element :

```php
<?php
/**
 * @return boolean
 */
function foo() {
  /**
   * Some extra documentation
   */
  return true;
}
```
In the example bellow, the docblock is not giving extra information about the function like the type of return value, but not the docblock inside the function.

# How the docBlocks are  attached to nodes

We will analyse docblocks for the following elements :

* function
* class
* interface
* trait
* assign statements

If the docblock is before any other element, it will be ignored.



# Readings :

* https://wiki.php.net/rfc/annotations-in-docblock
* http://doctrine-common.readthedocs.org/en/latest/reference/annotations.html
* https://wiki.php.net/rfc/annotations