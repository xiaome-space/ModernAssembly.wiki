# 如何使用ModernAssembly基础篇

## 目录
- [**基础语法**](#基础语法)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**print**](#print)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**code**](#code)  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**start**](#start)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**input**](#input)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**list**](#list)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**del**](#del)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**python**](#python)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**init**](#init)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**clear**](#clear)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**calc**](#calc)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• [**exit**](#exit)

- [**常用寄存器**](#常用寄存器)

**Tips:** 

* **运行MASS需要Python 3.8+**

* **使用 ```#[寄存器名]``` 使用变量里的值**

* **单行注释使用 ```;``` 但只能在一行的开头**

## 基础语法
### print
```print```用于**打印内容**

```MASS
print <内容>
```
或
```MASS
mov string <内容>
mov rcx write
```
> 关于rcx: rcx其实是Register Code eXecute的缩写

示例:
```MASS
/> print "hello"
hello
```
```MASS
/> mov string "hello"
/> mov rcx write
hello
```
> _这很酷，不是吗_

***
### code

```code是一切语句的**根基**，但也很简单```——我

```code``` 用于录制代码块（会录制到code寄存器）

各种语句都会**执行**这个代码块

使用 ```done``` **结束**代码块

示例:
```MASS
/> code
Code> print "Hello"
Code> print "MASS YYDS"
Code> done
```
而想要使用MASS执行code代码块里的代码该怎么办呢...🤔

***
### start
要想**执行**code代码块里的**代码**

录制完后执行 ```start``` 就可以了

```MASS
/> code
Code> print "Hello"
Code> print "MASS YYDS"
Code> done
/> start
Hello
MASS YYDS
```
***
### input
要想获取用户**输入**，就得用 ```input```

```input```会把输入保存到**input寄存器**中

```MASS
input <提示符>
```
或
```MASS
mov string <提示符>
mov rcx read
```
示例:
```MASS
/> input 输入内容:
输入内容:hello
/> print #[input]
hello
```
```MASS
/> mov string 输入内容:
/> mov rcx read
输入内容:hello
/> print #[input]
hello
```
***
### list
想看所有的**寄存器和值**怎么办呢，用 ```list```

> 其实没啥好讲的
```MASS
/> list
ps   = />
rcx  = None
code = []
call = ['hello', 'echo', 'quit']
pwd  = C:\Users\XiaoME\Documents\开发\ModernAssembly
```
> _还有好看的颜色呢😏_

***
### del
想**删除**寄存器，就用 ```del```
```MASS
del <寄存器名>
```
或
```MASS
mov string <寄存器名>
mov rcx delete
```
示例:
```
/> mov a Hi
/> list
ps   = />
rcx  = None
a    = Hi
/> del a
/> list
ps   = />
rcx  = None
```

***
### python
想在MASS中**运行Python代码**，就用 ```python``` 命令
```MASS
python <代码>
```
或
```MASS
code
python
```
示例:
```MASS
/> python print("hi")
hi
/> code
Code> print("Hello")
Code> done
/> python
Hello
```
> _这可能是第一个可以直接运行别的编程语言的编程语言🤣(?)_

***
### init
> 没啥好说的 (其实是我懒得说)

```init``` 可以重置**所有寄存器**

***
### clear
> 没啥好说的 (其实是我懒得说 *2)

```clear``` 用于**清屏**

### calc
```calc``` 用于**计算**表达式并保存到**eax寄存器**

```MASS
calc <表达式>
```
或
```MASS
mov string <表达式>
mov rcx calc
```
示例:
```
/> calc 1+2
/> print #[eax]
3
/> mov string 2+5
/> mov rcx calc
/> print #[eax]
7
```

***
### exit
> _一定要看，我怕你退不出去😱_

很明显，```exit```用于**退出**

```MASS
/> exit
XiaoME [~\Documents\开发\ModernAssembly] $ #退出去了
```

## 常用寄存器
| 寄存器 | 含义 | 用途 |
|--------|------|------|
| **ps** | 提示符寄存器 | 存储**提示符** |
| **rcx** | 控制寄存器 | 存储"**系统调用**" |
| **code** | 代码寄存器 | 存储**代码行** |
| **string** | 通用寄存器 | 存储**字符串** |
| **input** | 输入寄存器 | 存储用户**输入** |
| **eax** | 计算结果寄存器 | 存储表达式**计算结果** |
| **int** | 数字寄存器 | 存储**整数&浮点数** |
| **pwd** | 路径寄存器 | 存储当前的**工作路径** |

> **这就完了？**
> **不，我还会写更多！😈**