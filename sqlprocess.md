# SQLProcess
XML設定ファイル無しでmybatis処理実行するためのクラス

## 準備
### 接続情報
ＤＢ接続情報は、JSONテキストを用意する。<br/>
JSONファイルもしくは、Java13以降であれば、JEP355 によるJSON文字列など。
```JSON
{
  "driver" : "com.mysql.jdbc.Driver",
  "url" : "jdbc:mysql://127.0.0.1:3306/test",
  "username" : "yipuran",
  "password" : "password"
}
```
**上のJSONを javax.sql.DataSource にする。**
```Java
Map<String, String> map = new GsonBuilder().create()
                        .fromJson(text, new TypeToken<Map<String, String>>(){}.getType());
DataSource source = map.entrySet().stream()
.collect(()->GenericBuilder.of(UnpooledDataSource::new), (r, t)->{
   r.with(Fieldsetter.of((p, u)->t.getKey()), t.getValue());
}, (r, t)->{}).build();
```

### settings
XML設定ファイルで記述していた settings の情報を Map<String, Object> で用意する。<br/>
JSON →  Map<String, Object>
```JSON
{
  "mapUnderscoreToCamelCase" : true
}
```
Google gson で Map<String, Object>生成
```Java
Map<String, Object> settingmap = new GsonBuilder()
    .create()
    .fromJson(setteingJson, new TypeToken<Map<String, Object>>(){}.getType());
```
## SQLMapper の用意
```Java
import org.apache.ibatis.annotations.Select;
public interface SimpleMapper{
   @Select("SELECT * FROM users")
   public List<User> getUsers();
}
```
## SQLProcess インスタンスの生成
### settings を適用しない場合、
```Java
SQLProcess executor = GenericBuilder.of(SQLProcess::new)
.with(SQLProcess::setDatasource, source).build();
```
### settings を適用する場合、
```Java
SQLProcess executor = GenericBuilder.of(()->new SQLProcess(settingmap))
.with(SQLProcess::setDatasource, source).build();
```
## SQLMapper で定義したSQLの実行
```Java
List<User> list = executor.apply(SimpleMapper.class, s->s.getMapper(SimpleMapper.class).getUsers());
```
