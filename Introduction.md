= DRAFT =

= Getting Started =

The simplest way to use Vallo is by calling the static method isValid.

Let's test if a string is an integer.

{{{
bsh % Vallo.isValid("5", "age:int;");
<true>
}}}

"5" is the string we are testing

"age:int;" is a rule definition. Notice that it ends with a semi-colon. 

Rule definitions are made up of little rule descriptors separated by semi-colons. The first rule is special and I like to call it the *primary descriptor*. You can call it anything you want. 

The primary descriptor contains the name of the rule and the rule type. The rule name is required; the type is not. If no type is specified, then the string type is assumed.

In our case the rule name is *age* and the rule type is *int*. The *int* type means that the rule describes a number that must be an integer. That means that if the supplied test string can not be expressed as a number, then the test fails, if the string doesn't translate to an integer, then the test fails. Let's run a few tests.

{{{
bsh % Vallo.isValid("21", "age:int;");
<true>

bsh % Vallo.isValid("e", "age:int;");
<false>

bsh % Vallo.isValid("3.5", "age:int;");
<false>

bsh % Vallo.isValid("212123133213213", "age:int;");
<true>

bsh % Vallo.isValid("0", "age:int;");
<true>
}}}


So with those two tiny words we have created a decent test. That wasn't too bad, but there's more.

If we wanted to be a bit more picky, we could demand that "age" have a minimum value.
{{{
bsh % Vallo.isValid("5", "age:int; min:18;");
<false>
}}}

Ouch! now the test fails. We added another descriptor to the rule, `min:18;`. In addition to the *min* descriptor, the *int* rule also has a *max* descriptor, which declares a, you guessed it, maximum value for the test number. Let's try it out.

{{{
bsh % Vallo.isValid("5", "age:int; min:18; max:25;");
<false>
}}}

That was easy, now let's make the test pass.

{{{
bsh % Vallo.isValid("21", "age:int; min:18; max:25;");
<true>
}}}

So that's it for the simple test. A few things to remember:
  * Rule definitions control validation.

  * Rule definitions are made up of one or more rule descriptors.

  * The first descriptor is special and must contain a name and may contain a type. If no type is supplied, then the string type is implied.

  * All descriptors must end with a semi-colon. If you forget, then the parser will remind you by way of an exception that will look something like this:
{{{
java.lang.IllegalStateException: rule not terminated, please end all rules with a semi-colon: ' regex:[a-z]{1,10}'
}}}


= Still Trivial =
Next up we'll get a little bit fancy. Instead of calling the isValid method, we'll use the test method. The difference is the return type. The isValid method returns a boolean, and the test method returns a `Result` object. `Result` has an `isValid` method just like Vallo. It also has a getFailures method, which returns a List of Failure objects created by the test. Let's see.

{{{
bsh % Vallo.test("0", "age:int; min:5;");
<failed, min test failed: expected( >= 5.0), but found: 0.0>
}}}

As you can see, we get more information about the reason our test failed. Let's try another one, this time, let's test a string.

{{{
bsh % Vallo.test("mag", "username; min:5;");
<failed, username length must be >= 5>
}}}

Notice that our rule, "username", requires that our string must have a minimum length of 5. Let's try that again.

{{{
bsh % Vallo.test("maggie", "username; min:5;");
<passed>
}}}

Ding! We passed. Nice. The string rule has other exciting descriptors like max and regex.

More later...
