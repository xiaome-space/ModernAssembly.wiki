## 目录
- [**基础语句**](#基础语句)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**if**](#if)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**loop**](#loop)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**for**](#for)

- [**示例**](#示例)

## 基础语句
**Tips:** 
* **在MASS，几乎**所有语句**都要用到 ```code``` 来录制代码块**
* ```code```不能嵌套(😭)

***

### if
> _我不是故意先把难的内容写出来的😥_

**基础语法:**
```MASS
if <first> <mode> <second> [back]
```
**低级方式:**
```MASS
mov first <first>
mov second <second>
mov mode <mode>
[mov back True]
mov rcx decision
```
> _这看起来有些复杂🫠_

如果结果为 True

```if``` 就会**执行** ```code``` 录制的代码块

**Back寄存器:**
back寄存器类似Python的if的not

可以反转结果

只需要设置为True就可以了

```MASS
mov back True
```
**mode大全:**
| 模式 | 功能                 |
|:--:|:---------------------:|
| == | 比较是否**等于**       |
| != | 比较是否**不等于**     |
|  > | 比较是否**大于**       |
| <  | 比较是否**小于**       |
| >= | 比较是否**大于或等于** |
| <= | 比较是否**小于或等于** |
| is | 比较是否同一个**对象** |
| in | 比较是否**在某对象内** |

***

### loop
```loop``` 可以**循环执行** ```code``` 录制的语句

> _没错又是 ```code``` 😈_

**基础语法:**
```MASS
loop <次数>
```
**低级方式:**
```MASS
mov times <次数>
mov rcx loop
```

> _比 ```if``` 简单多了🤔(?)_

```loop```可以和 ```if``` **结合**

```MASS
loop <次数> if <表达式>
```
好吧这个**没有低级方式** _(绝对不是我懒得做，去看代码就知道了😥)_

***

### for
```for``` 可以**遍历对象**到eax寄存器

**基础语法:**
```MASS
for <对象>
```
结合 ```if``` :
```MASS
for <对象> if <表达式>
```

**低级方式:**
```MASS
mov string <对象>
mov rcx for
```

> _比 ```if``` 简单亿点(?)_

***

> 这就没了？
> 对，MASS的语句比我想的还少

> 不过，之后还会更多

## 示例

```MASS
/> mov eax 1
/> code
Code> print #[eax]
Code> calc #[eax] + 1
Code> done
/> loop 5
1
2
3
4
5
```
> **cool😎**

```MASS
/> code
Code> print "True"
Code> done
/> mov a "Hi"
/> mov b Hi
/> if #[a] == #[b]
True
```

> in和Python的**用法一样**

```MASS
/> mov fruits ["苹果","香蕉","橙子"]
/> code
Code> print "找到了苹果!"
Code> done
/> if "苹果" in #[fruits]
找到了苹果!
```

> ```for``` 很方便

```MASS
/> code
Code> print #[eax]
Code> done
/> for ['x','y','z']
x
y
z
```

### **快去试试吧！**