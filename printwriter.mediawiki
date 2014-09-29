= Introduction =

= List of Functions =

<pre>
/**
 * Send an signed int into hexadecimal value (4 chars)
 * @param value the value which must be sent
 */
void appendHex4(OutputStream* outputStream, signed int value);
</pre>

<pre>
/**
 * Sends the decimal value of a long.
 * @param value the value to send
 * @return the number of characters sent
 */
int appendDec(OutputStream* stream, signed long value);`
</pre>

<pre>
/**
 * Sends the decimal value of a float.
 * @param value the value to send
 */
int appendDecf(OutputStream* stream, float value);
</pre>

= See Also =

* [[outputstream]]