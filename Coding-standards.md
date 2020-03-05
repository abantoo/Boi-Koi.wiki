<strong>We'll be using camelCasing(lowerCamelCase) and PascalCasing(also known as UpperCamelCasing) as writing style.<strong>
<strong>Please maintain the standards while writing the code:</strong></h1>
<ul>
<li> <b>Class</b> names should be <b>nouns</b> in <b>PascalCase</b><code>class Customer {..}</code>. </li> 
<li><b>Methods</b> should be <b>verbs</b> in <b>camelCase</b>.Example: <code>checkPayment();</code> </li>
<li><b>Local variables</b>,<b> instance variables</b>, and <b>class variables</b> should also be written in <b>camelCase</b>. Example: <code>boolean isPremium;</code></li>
<li><b>Constants</b> should be written in <b>uppercase</b> characters separated by <b>underscores</b>. Adding digits in the name should be okay, but should <b>not</b> be in the position of the first character. Example: <code>static final int MAX_PARTICIPANTS = 10;</code></li>
</ul>
<ul>

<strong>Please use <b>K&R and variants: Stroustrup</b> for Brace placement.<strong> 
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