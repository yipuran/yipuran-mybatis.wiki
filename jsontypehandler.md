# JSONタイプハンドラ
Jackson JSONプロセッサのJSONシリアライズ／デシリアライズを使用したタイプハンドラを指定できるように、抽象クラスを提供する。
#### **org.yipuran.mybatis.types.AbstractJsonTypeHandler**

このクラスは、com.fasterxml.jackson.databind.module.SimpleModule を返す抽象メソッドを
定義しており、
```java
public abstract SimpleModule getModule();
```
必要に応じて任意の型のシリアライザ／デシリアライザを設定した SimpleModule を返すように継承先で定義する。
null を返すようにした場合、jackson の ObjectMapper で registerModule は実行されない。


**この為、yipuran-mybatis は、Version 4.7 より、jackson-databind 2.12.4 以上を依存ライブラリとして迎えることになった。**


## 例）日付時刻があるJSON のマッピング

サンプル説明として、以下のJSONをDBの列の値として持つ場合に、対応するオブジェクト内のLocalDate、LocalDateTime がマッピングされるようにタイプハンドラを用意する場合を示す。

```json
{
  "birthday" : "2021-03-10",
  "ontime" : "2021-07-15 21:07:34.067"
}
```
Java target class
```java
package org.abc.def;
import java.time.LocalDate;
import java.time.LocalDateTime;
import lombok.Data;
@Data
public class PersonMemo{
    private LocalDate birthday;
    private LocalDateTime ontime;
}
```
AbstractJsonTypeHandler を継承して type Handler を用意する.
（jackson-datatype-jsr310 を利用できるようにしておくこと。）
```java
package org.abc.def.types;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import com.fasterxml.jackson.databind.module.SimpleModule;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateDeserializer;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateTimeDeserializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateSerializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateTimeSerializer;

public class JsonTypeHandler<T> extends AbstractJsonTypeHandler<T> {
  public JsonTypeHandler(Class<T> clazz){
     super(clazz);
  }
  @Override
  public SimpleModule getModule(){
     JavaTimeModule jtm = new JavaTimeModule();
     jtm
     .addSerializer(new LocalDateSerializer(DateTimeFormatter.ofPattern("yyyy-MM-dd")))
     .addSerializer(new LocalDateTimeSerializer(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS")))
     .addDeserializer(LocalDate.class, new LocalDateDeserializer(DateTimeFormatter.ofPattern("yyyy-MM-dd")))
     .addDeserializer(LocalDateTime.class, new LocalDateTimeDeserializer(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS")))
     return jtm;
  }
}
```
.addSerializer(LocalDateSerializer.INSTANCE) を指定すると、[yyyy, MM. dd] になる。


Configuration
```xml
<typeHandlers>
    <typeHandler handler="org.abc.def.types.JsonTypeHandler" javaType="org.abc.def.PersonMemo"/>
</typeHandlers>
```
タイプハンドラをSQLの実行カラムで指定する場合、、(INSERT文の例)
```java
import lombok.Data;
@Data
public class Person{
   private int id;
   private PersonMemo memo;
}
```
```java
@Insert("INSERT INTO persons(id, memo)VALUES( #{id},#{memo, typeHandler=org.abc.def.types.JsonTypeHandler} )")
public void insertPersonemo(Person person);
```
