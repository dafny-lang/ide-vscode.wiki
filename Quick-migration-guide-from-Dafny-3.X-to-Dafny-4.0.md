# Migration to Dafny 4.0

**TL;DR**

* Dafny now has a verb-oriented command-line (`dafny run ...`, `dafny verify ...` etc.), which you are encouraged to use. Some defaults are changed when using the new CLI.
   - The option `/compileVerbose` which printed out information about generated files was on by default. It is changed to ``-verbose`, which is off by default.
   - `--definite-assignment` TODO
* Change plain `function` to `ghost function` and  `function method` to `function`. Same for `predicate`. `method` and `function ... by method` stays the same.
* Surround set comprehensions without a `::` and followed by a comma by a set of `()`; new parsing rules capture that comma by the set comprehension
* The default for `--unicode-char` is now true instead of false. Use an explicit option to select one or the other, if needed.
* These previously deprecated attributes are removed: `:heapQuantifier`, `:dllimport`, `:handle`.
* The `PropagateFailure` and `Extract` members of a failure-compatible type are expected to be functions, not methods.
Having them be methods is deprecated and will become illegal with Dafny 4.
* `opaque` is now a keyword and may not be an identifier. It replaces the attribute `{:opaque}`, which is now deprecated.

## Function keywords

After careful consideration and debate, the Dafny designers decided to simplify the cumbersome "function method" keyword that indicated a compiled function, and replace it with simply "function", despite the backwards incompatibility this causes. Now `ghost` functions and methods are declared the same way --- with a `ghost` modifier.

-----------------------------------------------------|----------------------------------
Dafny 3:                                             |         Dafny 4:
-----------------------------------------------------|----------------------------------
// Ghost declarations                                |
predicate P() {}                                     |  ghost predicate() {}
function F() {}                                      |  ghost function() {}
twostate predicate P() {}                            |  twostate predicate P() {}
least predicate P() {}                               |  least predicate P() {} 
greatest predicate P() {}                            |  greatest predicate P() {}
twostate function F() {}                             |  twostate function F() {}
static predicate P() {} // In types with members     |  static ghost predicate P() {}
static function P() {} // In types with members      |  static ghost function P() {}
ghost method M() {}                                  |  ghost method M() {}
static ghost method M() {}                           |
                                                     |
// Compiled declarations                             |
function method F() {}                               |  function method F() {}
predicate method F() {}                              |  predicate method F() {}
static predicate method P() {} // In types with members |  static predicate P() {}
static function method P() {} // In types with members  |  static function P() {}
method M() {}                                        |  method M() {}
static method M() {}                                 |  static method M() {}
```

With Dafny 4.0, the keyword pair "function method" is no longer use, only the "ghost" keyword is used, like for methods and variables:
```dafny
// Ghost code
ghost predicate P() {}
ghost function F() {}
twostate predicate P() {}
least predicate P() {}
greatest predicate P() {}
twostate function F() {}
static ghost predicate P() {} // In types with members
static ghost function P() {} // In types with members
ghost method M() {}
static ghost method M() {}

// Compiled code
predicate P() {}
function F() {}
static predicate P() {}
static function F() {}
method M() {}
static method M() {}
```

**Migration instructions**

If you don't want to migrate now, and/or you want to ensure your code will compile even with an updated version of 4.0, you can compile with the option `--function-syntax:3`, or define it on a per-module basis, like this:

```dafny
module {:options "--function-syntax:3"} MyModule {
  // Dafny 3-like code.
}
```

Now, if you are ready to make the change, it's quite easy
1. Ensure there are no more `{:options "--function-syntax:3"}` in your code.
2. Look for the regex `(?<!(?:twostate|least|greatest)\s+)(function|predicate)(?!\s+method)` in your code and replace it by `ghost $1`
3. Look for the regex `(function|predicate)\s+method` and replace it by `$1`

You can also make the change in two steps, which helps assure that nothing is missed, using `--function-syntax:migration3to4`.
1. Start with a program P that compiles without error with command-line option --function-syntax:3, and there are no more `{:options "--function-syntax:3"}` in your code.
2. Change to using --function-syntax:migration3to4. The effect of this is to require `ghost function` instead of `function` (similarly for `predicate`), while leaving `function method` as legal. So now all `function` declarations will be parse errors and they can be readily spotted and changed to `ghost function`.
3. Then change to `--function-syntax:4`. Now the `function method` declarations are errors and can be spotted and changed to `function` declarations.

## Quantifier Syntax

We decided to support [multiple per-variable range](https://github.com/dafny-lang/dafny/pull/2195) in comprehensions, separated by commas.

Before, the these two statements were equivalent
```dafny
print set x | 0 <= x < 10, y
print (set x | 0 <= x < 10), y
```

With Dafny 4.0, these become equivalent to the following
```dafny
print set x | 0 <= x < 10, y
print (set x | 0 <= x < 10, y)
```

To keep the old meaning, write
```dafny
print (set x | 0 <= x < 10), y
```


**Migration instructions**

This change is likely to have minimal impact.
If you don't want to migrate now, and/or you want to ensure your code will compile even with an updated version of 4.0, you can compile with the option `--quantifier-syntax:3`, or define it on a per-module basis, like this:
```dafny
module {:options "--quantifier-syntax:3"} MyModule {
  // Dafny 3-like code.
}
```
You can even define multiple options like this:
```dafny
module {:options "--function-syntax:3 --quantifier-syntax:3"} MyModule {
  // Dafny 3-like code.
}
```

If you are ready to migrate,
* Ensure there is no more `{:options "--quantifier-syntax:3"}` in your code.
* Only set comprehensions are sensitive to this change (because the `::` is optional).
* Look at all the `set(?!<)` to find all the set comprehensions, and verify that they are not followed by a comma that could be captured by the set comprehension.
* If that the case, wrap your comprehensions with parentheses, or provide an explicit term using `::` like `set x <- xs :: x`.