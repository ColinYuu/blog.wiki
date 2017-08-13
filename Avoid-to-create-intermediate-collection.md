<div style="font-size: 12pt;">

If you process a large collections by map or other iteration methods, you should be very careful to avoid create some intermediate collection, which will create great memo overheads.

1. An example to illustrate the problem

Below is an example to show how intermediate collection be created unconsciously. Debug run below code and set break point on every step line. When program stop at break point, observe JConsole's memory watermark and then call gc explicitly.

On step 2, there will be a sharp memo watermark drop, because there is a intermediate collection created by calling filter to be reclaimed by calling gc.
<pre class="1" lang="enc_java">object MemoTest extends App {
  hasIntermediateCollection(10000000)
 
  def hasIntermediateCollection(size: Int) = {
    val range = 1 until size
    println("Debug Step 1. Explcitly call gc in JConsole.")
    val map = range.filter(_ % 2 == 0).map(x =&gt; (x, x.toString))
    println(s"Debug Step 2. Explcitly call gc in JConsole.")
    println(s"Hold map reference to avoid be gc ${map.size}")
  }
 
  def noIntermediateCollection(size: Int) = {
    val range = 1 until size
    println("Debug Step 1. Explcitly call gc in JConsole.")
    val map = range.withFilter(_ % 2 == 0).map(x =&gt; (x, x.toString))
    println(s"Debug Step 2. Explcitly call gc in JConsole.")
    println(s"Hold map reference to avoid be gc ${map.size}")
  }
}
</pre>
2. How to avoid such case

Use WithFilter.

WithFilter implements FilterMondic, which only provides 4 methods: map, flatMap, foreach, and withFilter. When you call col.withFilter, you will not get a concrete collection, but a tunnel that connects to previous matching Elements. The tunnel don't create more objs. After that, you could do map operation on 'tunnel' to get a concrete collection or withFilter again.

</div>