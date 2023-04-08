---
title: Spring IOC 控制反轉
Entitle: SpringIOC
date: 2023-04-08T08:04:50.884Z
draft: false
description: Spring Boot
categories:
  - Programming Language
type: post
---
Spring framework 是 java 常用的框架, 同時 Spring Boot 又簡化原本 Spring framework 。

**Spring IOC**

目的: 將 **Object** 的控制權交由 **Spring 容器**管理 。

優點: **使類別的關聯性降低** 。

現在有兩種牌(**Cannon** 和 **Hp**)印表機, 實作印表機, 但我們只要能使用印表機列印就好, **不用管哪個牌子**, 都是需要 _New HpPrinter()_ 但如果hp印表機壞了, 使用印表機的人就都要更換每個printer 改成 New CanonPrinter(), 人跟印表機產生**依賴關係**。

```Java
//老師使用印表機列印
public class Teacher {
    private printer = New HpPrinter(); 
    //如果Hp 壞掉了, 有用到New HpPrinter() 就要換掉了
    
    public void use() {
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
方法: **將印表機都給 Spring 容器管理**

使用:

1.在類別 (老師和印表機) 加上 **@Component**, 即可存放在 Spring 。

2.在變數 (印表機) 加上 **@Auowired** 依賴注入, 由 Spring 決定。

3.加上 @Component 物件, **bean**, Spring 所創建。

4.bean 的名字通常是**小寫名稱**。

```Java
@Component
public class Teacher {

    @Auowired
    private printer; 
    //給Spring 容器去決定要用哪個印表機@Auowired

    public void use() {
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

以上述例子為例 Teacher 和 HpPrinter 加上 @Component 叫做 **Bean teacher**、**Bean hpPrinter**, 統一由Spring 管理, 再 @Autowired 將 Bean hpPrinter 依賴注入到 Bean teacher。

**DI 依賴注入(Dependency Injection)** 取得Spring 容器的object行為。

如果同時有兩台印表機, 使用 **@Qualifier** 辨別哪台印表機。

```Java
@Component
public class Teacher {

    @Autowired
    @Qualifier ("canonPrinter") 
    private printer; 
    //Spring 容器決定canonPrinter 印表機

    public void use() {
        printer.print("老師正在使用")
    }
}
```
心得:
我們可藉由 Spring IOC 減少人和印表機的**依賴關係**。後續會在跟大家分享其他 Spring Boot 其他用法。