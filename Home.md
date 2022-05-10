## 構成
IBatisDao を継承したクラスを IBatisModuleで準備するGoole guice Injectorで生成することで、ＤＢとの接続を約束し、mybatis の SQLSession をIBatisDaoから提供されるラッパーメソッドを使用しアノテーションによるトランザクション管理をします。

## JavaDoc
[yipuran-mybatis-doc.zip](https://github.com/yipuran/yipuran-mybatis/files/8662625/yipuran-mybatis-doc.zip)

## IBatisModule
IBatisModule は **com.google.inject.AbstractModule** を継承した mybatis の Configuration.xml を読む込むように定義してあるので Google guice の Injector を生成して IBatisDao を継承したクラスを生成する基にします。
```Java
Injector injector  = Guice.createInjector(new IBatisModule());
```
Wicket Webアプリケーションで利用する場合は、WebApplicationクラスのinit()の中で
```Java
getComponentInstantiationListeners().add(
   new GuiceComponentInjector(this, new IBatisModule() );
```
を実行します。

## JBatisModule
mybatis-guice 使用では、リソースに mybatis-config.xml を用意して、IBatisModule の代わりに JBatisModule継承を使用する。
mybatis-config.xml で、任意のプロパティキー置換を実行できるように、
```Java
 　　public abstract Properties getConfigProperty();
```
の実装で返す。

 例） mybatis-config.xml
     property name="username" value="${USERNAME}
     の時、 "USERNAME" をセットした Properties をgetConfigProperty() で返却する,

## IBatisDao 継承
**サンプルの interface**
```Java
public interface SimpleLogic{
    public List<User> getUsers(int age);
}
```
**SQLMapper サンプル**
```Java
public interface UserMapper{
    @Select("SELECT * FROM users WHERE age > #{value}")
    public List<User> getUsers(int age);
}
```
**Daoサンプル**
```Java
public class SimpleLogicImple extends IBatisDao implements SimpleLogic{
   @QueryLimited
   @Override
   public List<User> getUsers(int age){
      getMapper(UserMapper.class).getUsers(age);
   }
}
```
**mybatis のSQLMap XML使用の場合**
IBatisDao の getMapper ではなく、IBatisDao の getSqlSession() を使用して **IBatisDao が提供する bindId メソッド**で、SQLMap XML で宣言するＩＤと結びつきを行います。
```XML
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
 "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.sample.UserMapper">
<select id="getUsersByAge" parameterType="int" resultType="org.sample.User">
SELECT * FROM users WHERE age > #{value}
</selec>
</mapper>
```
SQLMap XMLの id="getUsersByAge" を使用する場合
```Java
public class SimpleLogicImple extends IBatisDao implements SimpleLogic{
   @QueryLimited
   @Override
   public List<User> getUsers(int age){
      return getSqlSession().selectList(bindId(UserMapper.class, "getUsersByAge"), age);
   }
}
```
## @QueryLimited と @Transaction の差
IBatisDao継承のメソッド実装は必ずどちらかのアノテーションを実装メソッドに付与しなければなりません。
読込みしか実行しないメソッドでは、**@QueryLimited** を付与して、ＤＢの書込み操作が行われるメソッドでは、**@Transaction** を付けることで、AOPで内部でコミットorロールバックが実行されます。

---
## [enumタイプハンドラ](enumtypehandler)
## [JSONタイプハンドラ](jsontypehandler)
## [JSR310対応](JSR310handler)
## [プロシジャ呼出し](procedure)
## [Array TypeHandler](arraytypehandler)
## [SQLProcess](sqlprocess)
