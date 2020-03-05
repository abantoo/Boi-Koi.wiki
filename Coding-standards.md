<strong>We'll be using <font color="red">camelCasing</font>(lowerCamelCase) and <font color="red">PascalCasing</font>(also known as UpperCamelCasing) as writing style.<strong>
<strong>Please maintain the standards while writing the code:</strong></h1>
<ul>
<li> <b>Class</b> names should be <b>nouns</b> in <b>PascalCase</b><code>class Customer {..}</code>. </li> 
<li><b>Methods</b> should be <b>verbs</b> in <b>camelCase</b>.Example: <code>checkPayment();</code> </li>
<li><b>Local variables</b>,<b> instance variables</b>, and <b>class variables</b> should also be written in <b>camelCase</b></li>
<li><b>Constants</b> should be written in uppercase characters separated by underscores. Adding digits in the name should be okay, but should <b>not</b> be in the position of the first character. Example: <code>static final int MAX_PARTICIPANTS = 10;</code></li>
</ul>
<ul>

<strong>Please use <b><font color="red">K&R and variants: Stroustrup</font></b> for Brace placement.<strong> 
<code>
class Customer{
    void search(something) { 
        if (something) {
            display("something");
        } 
        else {
            display("not found");
        }
    }
}
</code>
</ul>