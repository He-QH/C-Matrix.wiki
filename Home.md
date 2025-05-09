MathNet.Numerics.LinearAlgebra.Double:双精度浮点数计算
MathNet.Numerics.LinearAlgebra.Single:单精度浮点数计算
MathNet.Numerics.LinearAlgebra.Complex:进行复杂的双精度浮点数计算
MathNet.Numerics.LinearAlgebra.Complex32:进行复杂的单精度浮点数计算


DenseMatrix: 任意矩阵
SparseMatrix: 稀疏矩阵
DiagonalMatrix:对角阵



using MathNet.Numerics.LinearAlgebra.Double;
// 创建一个一维向量（Vector），这个向量的维度是5，每个元素的值都是4.0
var x = new DenseVector(5, 4.0);
//向量 x 的内容将是 [4.0, 4.0, 4.0, 4.0, 4.0]
//3*5的二维矩阵（Matrix）每个元素的值都是2.0
var A = new DenseMatrix(3, 5, 2.0);
var y = A * x;

var matrixI = DenseMatrix.Identity(5); //5维单位矩阵


//利用C#中的double[,]直接创建,2×3矩阵
double[,] d_matrix = new double[2, 3];
var matrix6 = new DenseMatrix(d_matrix); 


//可以利用C#中的double[,]创建
        double[,] d_matrix =
        {
            {11,12,13,14,15,16 },
            {21,22,23,24,25,26 },
            {31,32,33,34,35,36 },
            {41,42,43,44,45,46 },
            {51,52,53,54,55,56 },
            {61,62,63,64,65,66 }
        };
        var matrix1 = DenseMatrix.OfArray(d_matrix);



//取从第二行开始的2行，第三列开始的三列 子矩阵
var submatrix = matrix2.SubMatrix(2, 2, 3, 3); 
var row = matrix2.Row(5, 3, 4); //取从第5行第3列开始的4个行元素
var column = matrix2.Column(2, 6, 3); //取从第2列第6行开始的3个列元素
var columndata = matrix2.ColumnEnumerator(2, 4); //取从第2列开始的4列
var rowdata = matrix2.RowEnumerator(4, 3);//取从第4行开始的3行
var data1 = matrix2.ToRowWiseArray();//矩阵变为行向量
var data2 = matrix2.ToColumnWiseArray();//矩阵变为列向量
var data3 = matrix2.Diagonal()//取矩阵的对角线元素向量
var row = matrix.Row(2, 3, 3);//取从第2行第3列开始的3个行元素



//3、矩阵的运算
//点乘
        var result = mA.PointwiseMultiply(mB); 
PointwiseMultiply 方法执行的是矩阵的逐元素乘法，即两个矩阵在相同位置的元素相乘
// 1 * 5, 2 * 6
// 3 * 7, 4 * 8
mA * mB
是，第一个矩阵的行与第二个矩阵的列对应相乘并求和
// 1*7 + 2*9 + 3*11, 1*8 + 2*10 + 3*12
// 4*7 + 5*9 + 6*11, 4*8 + 5*10 + 6*12

//求逆
var mB = mA.Inverse();
//求解线性方程组，其中m1对应系数矩阵
        var m = m1.LU().Solve(m2);


richTextBox1.AppendText(matrixI.ToMatrixString());//直接输出矩阵
richTextBox1.AppendText(matrixI.ToString());//在矩阵输出之前会有一段描述


线性拟合Fit.Line()——y=ax + b
// 示例数据
double[] x = { 1, 2, 3, 4, 5 };
double[] y = { 2, 4, 5, 4, 5 };
var line = Fit.Line(x, y);
double intercept  = line.Item1;
double slope = line.Item2;
Console.WriteLine($"拟合直线方程：y = {Slope}x + {Intercept}");
a=line.Slope		b=line.Intercept




Fit.Polynomial()多项式拟合——y = a + bx + cx²
// 示例数据
double[] x = { 1, 2, 3, 4, 5 };
double[] y = { 2, 4, 5, 4, 5 };
var poly = Fit.Polynomial(x, y, 2);
Console.WriteLine("拟合多项式系数：");
for (int i = 0; i < poly.Length; i++)
{
    Console.WriteLine($"系数 {i}：{poly[i]}");
}
a=poly[0]	b=poly[1]	c=poly[2]



Math.Exp()非线性自定义函数拟合




using MathNet.Numerics.Interpolation;插值

线性插值：通过已知数据拟合直线来估计中间的值
// 示例数据
double[] x = { 1, 2, 3, 4, 5 };
double[] y = { 2, 4, 5, 4, 5 };
// 创建线性插值器
var interpolator = new LinearInterpolator(x, y);
// 插值计算
double interpolatedValue = interpolator.Interpolate(2.5);
Console.WriteLine($"x = 2.5 时的插值结果：{interpolatedValue}");



多项式插值：通过已知数据拟合抛物线或其他高阶曲线来估计中间的值
// 示例数据
double[] x = { 1, 2, 3, 4, 5 };
double[] y = { 2, 4, 5, 4, 5 };
// 创建多项式插值器
var interpolator = new PolynomialInterpolator(x, y);
// 插值计算
double interpolatedValue = interpolator.Interpolate(2.5);
Console.WriteLine($"x = 2.5 时的插值结果：{interpolatedValue}");



样条插值：分段多样式插值，在每个区间内拟合一条简单的曲线，确保整体曲线平滑，然后根据这些曲线来估计中间的值
// 示例数据
double[] x = { 1, 2, 3, 4, 5 };
double[] y = { 2, 4, 5, 4, 5 };
// 创建样条插值器
var interpolator = new SplineInterpolator(x, y);
// 插值计算
double interpolatedValue = interpolator.Interpolate(2.5);
Console.WriteLine($"x = 2.5 时的插值结果：{interpolatedValue}");


