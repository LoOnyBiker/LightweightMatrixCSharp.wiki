####Current page menu
1. [Initialization](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#matrix-initialization-back-to-menu)
2. [Operations](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#operations-with-matrices-back-to-menu)
3. [Other operations](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#other-operations-with-matrices)<br>
3.1. [Row-switching](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#row-switching-back-to-menu)<br>
3.2. [Row addition](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#row-addition-back-to-menu)<br>
3.3. [Row multiplication](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#row-multiplication-back-to-menu)

###Matrix initialization ([Back to menu](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#current-page-menu))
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

<br>
If you're don't want to initialize matrix by yourself use static methods like these:<br>
<pre><code>Matrix m = Matrix.Random(2,2);
</code></pre>

###Operations with matrices ([Back to menu](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#current-page-menu))
<p>After initialization you're able to do what you want with matrix. It's support such operations as:<br>
1. [Addition](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Operations:-Addition'n'Substraction "Addition")<br>
2. [Substraction](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Operations:-Addition'n'Substraction "Substraction")<br>
3. [Multiplication](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Operations:-Multiplication "Multiplication")<br>
4. [Transponation](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Operations:-Transponation "Transponation")<br>
5. [Invertation](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Operations:-Invertation "Invertation")<br>

###Other Operations with matrices
####Row-switching ([Back to menu](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#current-page-menu))
<p>The first operation is row-switching. For instance, given the matrix <br>
![name](http://www.purplemath.com/modules/matrices/rowops04.gif)<br>
you can switch the rows around to put the matrix into a nicer row arrangement, like this:<br>
![name](http://www.purplemath.com/modules/matrices/rowops01.gif)<br>

####Row addition ([Back to menu](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#current-page-menu))
<p>The second operation is row multiplication. For instance, given the following matrix <br>
![name](http://www.purplemath.com/modules/matrices/rowops10.gif)<br>
you can "reduce" (get more leading zeroes in) the second row by adding the first row to it. The result will look like this:<br>
![name](http://www.purplemath.com/modules/matrices/rowops12.gif)<br>

####Row multiplication ([Back to menu](https://github.com/LoOnyBiker/LightweightMatrixCSharp/wiki/Matrix-Basics#current-page-menu))
<p>The last operation is row multiplication. For instance, given the following matrix <br>
![name](http://www.purplemath.com/modules/matrices/rowops07.gif)<br>
you can multiply the first row by –1 to get a positive leading value in the first row:<br>
![name](http://www.purplemath.com/modules/matrices/rowops08.gif)<br>