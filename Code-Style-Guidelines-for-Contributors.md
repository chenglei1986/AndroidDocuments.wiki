# Android官方代码规范

程磊 译

原文链接: [Code Style Guidelines for Contributors](https://source.android.com/source/code-style.html)

以下规则并非指导或建议，而是严格的规范。如果开发者不严格遵循这些规范，那么他们所提交的代码将不会被接受。

现存的Android源码并非全部遵循该规范，但将来所有新产生的代码将按该规范编写。

## 一、Java代码规范

Android源码中的Java代码总体上遵循传统的Java编码规范，但同时我们增加了以下规则：

### 不要忽略异常

人们有时会写一些这样的代码：

```java
    void setServerPort(String value) {
	    try {
		    serverPort = Integer.parseInt(value);
		} catch (NumberFormatException e) {}
	}
```

这样的代码在`catch`中什么也没做。**记住，你永远也不要这么做！**不管这个异常在你看来是微不足道还是永远不会发生，你都不能这么干，忽略异常就相当于给你的同事或你的继任者埋地雷。你必须合理地处理代码中的每一个异常，怎么处理取决于具体情况。

> 无论何时，你都应该对空的`catch`字句感到毛骨悚然。虽然有时真的没有异常，但至少你要想一下。使用Java必须要有这种感觉。-James Gosling
> [原文 Failure and Exceptions](http://www.artima.com/intv/solid4.html)

你可以根据个人喜好选择以下几种合理的处理方式：

- 将异常抛给调用者

```java
    void setServerPort(String value) throws NumberFormatException {
        serverPort = Integer.parseInt(value);
    }
```

- 合理地抛出一个新异常

```java
    void setServerPort(String value) throws ConfigurationException {
		try {
			serverPort = Integer.parseInt(value);
		} catch (NumberFormatException e) {
			throw new ConfigurationException("Port " + value + " is not valid.");
		}
	}
```

- 在`catch`子句中用一个适当的值代替异常值

```java
    /** Set port. If value is not a valid number, 80 is substituted. */

	void setServerPort(String value) {
		try {
			serverPort = Integer.parseInt(value);
		} catch (NumberFormatException e) {
			serverPort = 80;  // default port for server
		}
	}
```

- 捕获异常并抛出一个新的运行时异常(`RuntimeException`)。这是一种危险的做法，只有当你确信发生异常时，让程序崩溃才是最合理的时候，你才能这样做。

```java
	/** Set port. If value is not a valid number, die. */

	void setServerPort(String value) {
		try {
			serverPort = Integer.parseInt(value);
		} catch (NumberFormatException e) {
			throw new RuntimeException("port " + value " is invalid, ", e);
		}
	}
```

- 最后一招：如果你真的非常自信的认为忽略异常才是王道，那你就忽略吧，但至少要写上注释，告诉别人你为什么这样做。

```java
    /** If value is not a valid number, original port number is used. */
    void setServerPort(String value) {
    try {
        serverPort = Integer.parseInt(value);
        } catch (NumberFormatException e) {
            // Method is documented to just ignore invalid user input.
            // serverPort will just be unchanged.
        }
    }
```

### 不要捕获一般异常

有时人们会偷懒，倾向于写出这种代码：

```java
	try {
		someComplicatedIOFunction();        // may throw IOException
		someComplicatedParsingFunction();   // may throw ParsingException
		someComplicatedSecurityFunction();  // may throw SecurityException
		// phew, made it all the way
	} catch (Exception e) {                 // I'll just catch all exceptions
		handleError();                      // with one generic handler!
	}
```

你也不能这么干！任何情况下将异常当作一般的`Exception`或`Throwable`都是不合理的，尤其是`Throwable`，因为它可能包含`Error`(注：`Error`是`Throwable`的子类)。这是非常危险的，因为这意味着你在应用层面捕获了系统级错误。这会掩盖其它异常处理的代码。也就是说，即使有人在你调用的方法中加入了一个新的异常类型，编译器也不会意识到这一点，也就无法提示你异常处理的的代码需要修改。总之，多数情况下你不应该把不同类型的异常统一当成一个Exception来处理。

当然，凡事都有例外，尽管很罕见，比如特定的测试代码，或者你希望在顶层代码中捕获所有异常（为了避免弹出恼人的应用崩溃对话框，或者防止批量任务中因为某一个任务发生异常，导致整个任务失败）。然而，这么做之前你要好好考虑清楚，而且，你要写注释。

那么，对于一般异常正确的处理方式为：

- 使用一个`try`字句，后接多个`catch`字句分别捕获不同类型的异常。这种看似最笨的方法，实际上是最有效的。但是要注意不要在`catch`字句中写太多重复代码。
- 重构代码，使用多个`try...catch`块使错误处理的代码粒度更加细化。
- 将异常抛出。多数情况下，你无需在当前的方法中捕获异常，那么就把它抛给调用者。

请记住：异常其实是朋友！编译器告诉你有未捕获的异常时，实际上是帮助你更简单的处理运行时问题。

### 不要手动调用Finalizers

Finalizers是当对象被gc回收时由虚拟机调用的。

优点：可以回收系统资源。
缺点：调用是虚拟机执行的，何时执行，是否执行，存在不确定性，我们无法控制。
建议：不要手动调用finalizers，多数情况下它能由虚拟机很好的执行。如果你一定要使用，可以定义一个类似`close()`的方法，并注释清楚何时该调用它。这点可以参考`InputStream`。

### 使用完整的import

当你想使用`foo`包中的`Bar`类时，有以下两种方式：

1、`import foo.*;`
优点：有效减少import语句。

2、`import foo.Bar;`
优点：清楚地表明使用了哪些类，对代码维护者而言，可读性更好。

建议：使用第二种方式，但有一个明显的例外就是引用`java.util.*`, `java.io.*`等与框架测试代码`junit.framework.*`。

## 二、Java代码风格

### 使用Javadoc标准注释

每个文件的开头都应该有一段版权声明。然后是包声明和引用声明，不同的声明之间用一个空行隔开。接下来是类或接口的定义。Javadoc注释中描述了这个类或接口的作用。

```java
	/*
	 * Copyright (C) 2013 The Android Open Source Project
	 *
	 * Licensed under the Apache License, Version 2.0 (the "License");
	 * you may not use this file except in compliance with the License.
	 * You may obtain a copy of the License at
	 *
	 *      http://www.apache.org/licenses/LICENSE-2.0
	 *
	 * Unless required by applicable law or agreed to in writing, software
	 * distributed under the License is distributed on an "AS IS" BASIS,
	 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
	 * See the License for the specific language governing permissions and
	 * limitations under the License.
	 */

	package com.android.internal.foo;

	import android.os.Blah;
	import android.view.Yada;

	import java.sql.ResultSet;
	import java.sql.SQLException;

	/**
	 * Does X and Y and provides an abstraction for Z.
	 */

	public class Foo {
		...
	}
```

每个类及其公开方法都必须有注释，注释至少要描述这个类或方法的作用，而且注释要用第三人称并以动词开头。

例如：

```java
	/** Returns the correctly rounded positive square root of a double value. */
	static double sqrt(double a) {
		...
	}
```

或

```java
	/**
	 * Constructs a new String by converting the specified array of
	 * bytes using the platform's default character encoding.
	 */
	public String(byte[] bytes) {
		...
	}
```

你不需要为`setFoo()`这样的`get`和`set`方法写注释。但如果方法有更加复杂的逻辑，那么你必须写注释。对于字面意思不明确的属性，如"Foo"，你也应该写注释。

你写的每个方法，不管是不是public属性的，加上注释都是百利而无一害的。如果是写API的话，那么public方法更要写注释。

Android暂时不硬性规定注释的风格，但是你至少要遵循Javadoc的官方规定，参见[How to Write Doc Comments for the Javadoc Tool](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html)。

### 方法（函数）要尽可能短

方法的功能尽可能小而集中，这在一定程度上是可行的。同时，长而复杂的方法有时也是允许的，所以，对于方法长度没有硬性规定。不过一般来讲，当方法的代码超过40行，你应该考虑在不破化程序结构的前提下，将方法拆分成多个更小的方法。

### 在标准的位置定义成员变量（字段）

成员变量既可以定义在类的开头，也可以紧挨着使用它们的成员方法前面。

### 限定变量的作用域

局部变量（本地变量或自动变量）的作用域应该限定在最小范围。这样做的好处是增加代码可读性、降低维护难度、降低错误发生的概率。变量应该声明在使用到它的代码块中，而不应该超过这个范围成为全局变量。

局部变量应该在第一次使用的地方声明，并且应该初始化。

这条规则的一个例外就是`try-catch`语句块。如果一个变量的初始化要用到函数的返回值，同时这个函数会抛出一个异常，那么变量应该在`try`语句块中初始化。如果变量要在`try`语句块之外使用，则它就要在`try`语句块之前声明并初始化，例如：

```java
	// Instantiate class cl, which represents some sort of Set 
	Set s = null;
	try {
		s = (Set) cl.newInstance();
	} catch(IllegalAccessException e) {
		throw new IllegalArgumentException(cl + " not accessible");
	} catch(InstantiationException e) {
		throw new IllegalArgumentException(cl + " not instantiable");
	}

	// Exercise the set
	s.addAll(Arrays.asList(args));
```

但即便是这种情况也能通过将`try-catch`封装在方法中来避免：

```java
	Set createSet(Class cl) {
		// Instantiate class cl, which represents some sort of Set 
		try {
			return (Set) cl.newInstance();
		} catch(IllegalAccessException e) {
			throw new IllegalArgumentException(cl + " not accessible");
		} catch(InstantiationException e) {
			throw new IllegalArgumentException(cl + " not instantiable");
		}
	}

	...

	// Exercise the set
	Set s = createSet(cl);
	s.addAll(Arrays.asList(args));
```

循环变量应该定义在`for`语句中，除非某些特殊情况另当别论：

```java
	for (int i = 0; i < n; i++) {
		doSomething(i);
	}
```

还有增强型`for`循环：

```java
	for (Iterator i = c.iterator(); i.hasNext(); ) {
		doSomethingElse(i.next());
	}
```

### import语句的顺序

import 语句的顺序为：

1. Android imports
2. 第三方包（如：com, junit, net, org）
3. java和javax

加确切的规则是：

- 每个分组内按字母排序，大写字母的排在小写字母前面（如Z在a前面）
- 每个分组之间有一个空行隔开

最开始对包引用语句的顺序是没有要求的，这就意味着不同的IDE顺序不一样，开发者需要禁用开发工具的自动管理功能，改为手动管理。所以后来我们就需要选择一个顺序并一直沿用下去。

### 使用空格缩进

我们用4个空格来缩进，从来不使用tabs。

当一条语句过长要换行时，我们使用8个空格缩进。例如，正确的缩进为：

```java
	Instrument i =
	        someLongExpression(that, wouldNotFit, on, one, line);
```

错误的缩进为：

```java
	Instrument i =
	    someLongExpression(that, wouldNotFit, on, one, line);
```

### 成员的命名规则

- 非public，非static的成员变量以m开头。
- static成员变量以s开头。
- public static final类型的成员（常量）名字全部为大写字母，每个单词以下划线隔开。
- 其它成员变量以小写字母开头。

例如：

```java
	public class MyClass {
		public static final int SOME_CONSTANT = 42;
		public int publicField;
		private static MyClass sSingleton;
		int mPackagePrivate;
		private int mPrivate;
		protected int mProtected;
	}
```

### 大括号{}的样式

左大括号不要另起一行，而是与它前面的代码在同一行

```java
	class MyClass {
		int func() {
			if (something) {
				// ...
			} else if (somethingElse) {
				// ...
			} else {
				// ...
			}
		}
	}
```

我们要求条件语句要用大括号包裹起来，有一种例外就是整个条件语句只有一行的情况下，你可以省略大括号并把条件语句与逻辑表达式放在同一行。例如，这种情况是合法的：

```java
    if (conditon) {
	    body();
	}
```

这种情况也是合法的：

```java
    if (conditon) body();
```

但是这种情况符合语法规则，但不符合代码规范：

```java
    if (condition)
	    body(); // bad!
```

### 限定每行的字数

代码的每一行应该限制为最多100个字符。

但如果注释中有一行包含命令或文字地址超过100字符，那么为了方便复制粘贴，这样做也是允许的。

还有就是import语句允许超过100个字符，因为人们通常很少阅读它们。

### 使用标准的Java注解

注解应该优先于其它的修饰符，单纯的标记注解（如`@Override`）可与被修饰的语句放在同一行，如果存在多条注解，或参数注解，那么每条占一行，以字符排序。

Java中预先定义的三个注解在Android中的标准做法为：

- `@Deprecated`: 当某个元素将要废弃的时候使用该注解。如果你使用该注解，那么在注释中，必须同样有一个`@deprecated`的标签，并且要指明相应的替代元素。另外，使用该注解的方法依旧可以使用。
- `@Override`: 当一个方法要覆盖其父类的相同方法时使用该注解。
- `@SuppressWarnings`: 该注释的作用是告诉编译器忽略警告，以通过编译。

### 将缩写也视为一个单词

在给变量、方法和类命名的时候，将缩写也视为一个单词，这样可读性更高：

|Good          |Bad           |
|:-------------|:-------------|
|XmlHttpRequest|XMLHTTPRequest|
|getCustomerId |getCustomerID |
|class Html    |class HTML    |
|String url    |String URL    |
|long id       |long ID       |

### 使用TODO注释

TODO注释是一个临时解决方案，很好但不完美。

TODO注释必须包含完全大写的TODO关键字，后接一个冒号：

```java
    // TODO: Remove this code after the UrlTable2 has been checked in.
```

还有

```java
    // TODO: Change this to use a flag instead of a constant.
```

### 减少Log的使用

Log是必要的，但Log会对性能产生影响，如果Log不够简洁，那么过多的Log就失去了它的价值。Log工具提供了5个级别的Log输出：

- ERROR：这种级别的日志记录时，是因为程序出现了某些致命的错误。是一些不可恢复的错误问题，导致程序运行停止。
- WARNING：这种级别的日志记录时，程序发生了某些意想不到的事情，可能导致错误程序停止运行，但很可能又恢复，不会丢失数据。
- INFORMATIVE：这种级别的日志记录的是，程序检测到了某些情况，很可能会影响其他部分运行，不一定是个错误。
- DEBUG：显示Debug、Information、Warning和Error消息。
- VERBOSE：该级别用于剩下的其它情况。

### 保持一致性

在你编码之前，首先要确定当前项目的代码风格。如果项目中的if后有空格，如果项目中的注释用星号框起来，那么你也照做。

代码规范的意义在于统一编码的风格，这样别人在阅读你的代码时才能专注于你所表达的思想，而不是纠结于你的表达方式。但是如果你的代码写在这个规范发布之前，那么请保持以前的代码风格，因为新增的代码风格与原有风格差距过大的话，会给代码阅读者带来困惑，打乱他们的节奏。