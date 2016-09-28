#labels reference,vallo
= Introduction =

Each rule is made up of descriptors. I used to call the descriptors tests, so if you find that jargon lingering in the documentation it should probably say descriptor.

Rules can be created by passing a rule definition to the !RuleFactory.

{{{
Rule rule = RuleFactory.createRule("birthday:date; when:past;");
}}}

In most cases you won't create Rules yourself, you'll pass your rule definitions to Vallo and let it create objects when it needs to

{{{
Vallo.test("1/1/2001","birthday:date; when:past;");
<passed>
}}}

or to an instance of Vallo when you want to test more than one rule at a time

{{{
Vallo v = new Vallo();

v.addRule("birthday:date; when:past;");
v.addRule("social:ssn;");

Map vals = new HashMap();

vals.put("social", "111-222-3333");
vals.put("birthday", "3/1/2020");

v.test(vals);
<failed, date must be in the past, not a valid format for ssn number>

}}}

Rule reference below, more code [GettingStarted here]

= Rules =

=== Global Descriptors ===

  * goptional 
    * Description - Used to mark a rule as optional when tested in a group of rules.
    * Default value - *goptional:false;*
    * Example usage - *v.addRule("birthday:date; when:past; goptional:true;");*


You use the goptional descriptor when a value in your test is not required, but must be validated if it's present.

----
==Date Rule==
  * type id - *date*
  * Used to validate dates (very weak)

*Descriptors*
  * when - valid values:[past, future]
  * format - the date format used to parse the date, defaults to *MM/dd/yyyy*. See Java's *java.text.SimpleDateFormat* class for available values.

Vallo's support for dates is very weak. It's based soley on Java's support for dates which is pretty weak with out some tweaking. Use this rule with caution and make sure you test your test thoroughly. This is an area that could use a lot of improvement.

----
==Email Rule==
  * type id - *email*
  * Used as a simple validator for emails.

*Descriptors*
  * No additional descriptors

A simple validation that the string is a series of non-whitespace characters that is split with an '@' symbol and an '.'.


----
== Luhn Rule ==
  * type - id *cc*
  * Used to valid credit card account numbers. Based on the [http://en.wikipedia.org/wiki/Luhn_algorithm Luhn algorithim].

*Descriptors*
  * No additional descriptors

----
== Number Rule ==
  * type id - *number*, *integer*, *float*
  * Used to validate a String as a number
  * Max value DOUBLE.MAX_VALUE

* Descriptor *
  * min - the number must be at least as large as this, *min:18*
  * max - the number must be no larger than, *max:45*
  * equals - the number must be equal to this, *equals:180000*


----
== Phone Rule ==
 * type id - *phone*


*Descriptors*
  * No additional descriptors


----
== Postal Code Rule == 
  * type id - *zip*
  * Used to validate a String as a postal code
  * defaults to US format Zip and Zip + 4

*Descriptors*
  * No additional descriptors

----
== SSN Rule ==
  * type id - *ssn*
  * Used to validate a String as a US Social Security Number

*Descriptors*
  * No additional descriptors


----
==String Rule==
  * type id - *string*
  * Used to validate a String as a string
  
*Descriptors*
  * min - the string must be at least this long, *"longName:string; min:8;"*
  * max - the string can be no longer than this, *"boundedName:string; max:14;"*
  * regex - the string must match this regular expression e.g. *"numMust;string; regex:[0-9]{1,3};"*
  * equals - the string must be equal to this, *"strange:string; equals:Fontana;"*
  * another regex - One of *"chooseOne:string; regex:(one|two|three|ten|orange);"*


----
== Url Rule ==
  * type id - *url*

*Descriptors*
  * No additional descriptors
