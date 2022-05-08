## JSR-310 用タイプハンドラ

Java8 以降用の LocalDate などに対応するように mybatis 3.4.5 以降 は、JSR-310 をデフォルトでサポートしているので、配布済の mybatis-typehandlers-jsr310 を使っても良いが、mybatis 3.4.5より前のバージョンを使用する場合、
同様に簡易に指定できるように yipuran-mybatis は org.yipuran.mybatis.oldtypes パッケージにハンドラがある。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
 "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
   <typeHandlers>
       <package name="org.yipuran.mybatis.oldtypes"/>
   </typeHandlers>

```
