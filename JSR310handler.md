## JSR-310 用タイプハンドラ

Java8 以降用の LocalDate などに対応するように mybatis は、mybatis-typehandlers-jsr310 を配布をしているのでそれを使っても良いが、簡易に指定できるように yipuran-mybatis はハンドラがある。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
 "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
   <typeHandlers>
       <package name="org.yipuran.mybatis.types"/>
   </typeHandlers>

```
