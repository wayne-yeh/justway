---
title: Spring IOC 控制反轉
date: 2023-04-08T08:04:50.884Z
draft: false
description: Spring Boot
categories:
  - Programming Language
type: post
---
Spring framework 是在學習 Java 最常使用的框架, 同時 Spring Boot 推出後又簡化原本 Spring framework 的開發。

**Spring IOC** 

目的: 將 **Object** 的控制權交由 **Spring 容器**管理


優點: **使類別的關聯性降低**


情境:



舉例來說, 現在有兩種品牌(**Cannon** 和 **Hp**)印表機, 同時實作印表機,
但我們如果只要使用印表機, 但**不用管哪個牌子**, 以往都是需要 *New HpPrinter()* 或是 *New Canon()*
如此其中一台印表機壞掉或是增加新的印表, 使用印表機的人就都要更換每個Printer, 人跟印表機產生**依賴關係增加**。

```Java
//老師使用印表機列印
public class Teacher {
	private printer = New HpPrinter(); 
	//如果Hp 壞掉了, 有用到New HpPrinter() 就都要換掉了
	
	public void use(){
		printer.print("老師正在使用");
	}
}
-----------------------------------------------------------
public class HpPrinter implements Printer {
	@Override
	public void print(String message) {
		System.out.println("Hp印表機 " + message);
	}
}
-----------------------------------------------------------
public class CanonPrinter implements Printer {
	@Override
	public void print(String message) {
		System.out.println("Canon印表機 " + message);
	}
}
-----------------------------------------------------------
public interface Printer {
	void print(String message);
}
```

使用解決方式


**將印表機都給 Spring 容器管理**



1.在類別(老師和印表機)加上 **@Component**, 即可存放在Spring 裡面。


2.在物件(印表機)加上 **@Auowired**, 依賴注入, Spring 決定物件。


3.加上@Component的物件, 有 Spring 所創建的容器就叫做 **bean**。


4.bean 的名字通常是**小寫名稱**。



```Java
@Component
public class Teacher {

	@Auowired
	private printer; 
	//給Spring 容器去決定要用哪個印表機@Auowired

	public void use(){
		printer.print("老師正在使用")
	}
}
-----------------------------------------------------------
@Component
public class HpPrinter implements Printer {
	@Override
	public void print(String message) {
		System.out.println("Hp印表機 " + message)
	}
}
```

以上述例子為例 Teacher 和 HpPrinter 加上 @Component 叫做 Bean teacher、Bean hpPrinter, 統一由Spring 管理, 再由 Bean hpPrinter 依賴注入到 Bean teacher。

<hr>

**DI 依賴注入(Dependency Injection)**
取得Spring 的object行為。

如果同時有兩台印表機, 這時使用 **@Qualifier** 

```Java
@Component
public class Teacher {

	@Auowired
	@Qualifier ("canonPrinter") 
	private printer; 
	//給Spring 容器去決定使用canonPrinter 印表機

	public void use(){
		printer.print("老師正在使用")
	}
}
```

結論
藉由 Spring 容器管理可降低人和印表機的**依賴關係**