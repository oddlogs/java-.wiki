# 例子：
public class Sample2_1 {
	public static void main(String args[]) {
		
		short c = 200;
		short y = 10;
		short e = c*y;
		System.out.println("c的值为：" + e);
		
	}
}

    尽管 c*y 的值不超过short类型的取值范围（-32768~32767）；但是java编译器还是会报错。表达式在运算时，因为其中间值有可能会超过任何一个操作类型的表示范围，因此java就自动对参与运算的数值类型进行了提升。例如，
上面例子中的c*y在运算时，c和y的乘积有可能会超过short类型的取值范围（尽管这里结果是没有超出）,java自动
将c和y的类型提升为int类型。
    java语言定义了表达式的类型提升规则如下所示。
        1.表达式中有一个操作数为short或者byte类型，则该表达式的结果为int型。
        2.表达式中有一个操作数为long类型，则该表达式的结果为long型。
        3.表达式中有一个操作数为float类型，则该表达式的结果为float型。
        4.表达式中有一个操作数为double类型，则该表达式的结果为double型。
    自增、自减运算并不进行类型提升。