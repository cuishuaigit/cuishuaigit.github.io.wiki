# Welcome to the cuishuaigit.github.io wiki!
it's  my  first  github  skill  blog!

python3.5

1、变量命名规则：
       ！变量名必须以 _,数字，字母组成
       ！最好不要以中文命名
       ！变量名不能以数字开头
       ！python默认的保留字符不能当作变量名，如：print

2、变量与常量：
       ！python里面所有的量都是可变的
       ！python里面一般把变量名全部大写的变量当作常量，如：SIZE=10

3、python交互输入：
       ！python3.5里面取消了raw_input
       !交互使用input，input输入的全都默认为字符串。

4、字符类型之间的转换：
      ！字符串转整形： int(字符串)
      ！整形转字符串： str(整形变量)

5、代码缩进
      ！python没有代码分割的字符，采用所进的方式来决定代码的执行顺序。

6、代码：
#-*_coding:utf-8 -*-
import random
a = random.randrange (1,30)
while 1:
    b = int(input("please input a number:"))
    if  b == a :
        print("you are aloshm")
        break
    elif b > a :
        print("you are thought too heigh")
    elif b < a :
        print ("you are thought too low")