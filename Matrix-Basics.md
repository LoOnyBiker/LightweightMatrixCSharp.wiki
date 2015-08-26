##Matrix initialization
Create matrix is simple! There's a few ways to do it.<br>
First one is to initiate it as object <br>
    
<pre><code>Matrix m = new Matrix(2,2);
m.Initialization(new double[] {1, 2, -3, 4.5});
</code></pre>

or

<pre><code>Matrix m = new Matrix(2,2, new double[] {1, 2, -3, 4.5});
</code></pre>

<br>
The other is to parse it from string <br>
<pre><code>Matrix m = Matrix.Parse("1 2\r\n-3 4.5");</code></pre>

<p>After initialization you're able to do what you want with matrix. It's support such operations as:<br>
1. Addition<br>
2. Substraction<br>
3. Multiplication<br>
4. Transponation<br>
5. Invertation<br>

<p>
##Addition

<p>
##Substraction

<p>
##Multiplication

<p>
##Transponation

<p>
##Invertation