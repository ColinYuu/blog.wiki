<div style="font-size: 12pt;">
<pre class="1" lang="enc__java">//Sample Code:
class Stock private (num: Int) 

object Stock {
  def createStock(num: Int) = new Stock(num)
}
</pre>
The code compiles in IDE, but the REPL throws "error: constructor Stock in class Stock cannot be accessed in object Stock".

Is it an expected behavior?

Yes! The reason it failed in REPL was that each line of code was compiled in a separate package.

How to solve it?

":paste" in REPL works, whose input gets compiled together.

</div>