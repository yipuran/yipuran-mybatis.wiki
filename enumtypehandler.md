# enum typehandler
- org.apache.ibatis.type.EnumTypeHandler
- org.apache.ibatis.type.EnumOrdinalTypeHandler

で対応できない enum のマッピングの為に、
- org.yipuran.util.EnumBase
- org.yipuran.mybatis.types.EnumValueTypeHandler

を提供する。<br/>
任意のコード値を抱える enum 定義に対するマッピングで使用する。
## org.yipuran.util.EnumBase&lt;E extends Enum&lt;E&gt;&gt;
コード値を抱える enum のインターフェースとする。
例）
```java
public enum Color implements EnumBase<Color> {
	Red(11), Green(12), Blue(13);
	private int id;
	private Color(int id) {
		this.id = id;
	}
	@Override
	public Object getValue(){
		return id;
	}
}
```
## org.yipuran.mybatis.types.EnumValueTypeHandler&lt;E extends Enum&lt;E&gt;&gt;
EnumBase 実装 enum のタイプハンドラとして指定する。

```xml
<typeHandlers>
  <typeHandler handler="org.yipuran.mybatis.types.EnumValueTypeHandler" javaType="org.sample.data.Color"/>
</typeHandlers>
```

## 継承によるハンドラの使用
enum を指定した EnumValueTypeHandler を継承したクラスを用意
```java
package sample.types;

public class ColorEnumTypeHandler extends EnumValueTypeHandler&lt;Color&gt;{
  public ColorEnumTypeHandler() {
    super(Color.class);
  }
}
```
config.xml で、
```xml
<typeHandlers>
  <package name="sample.types"/>
</typeHandlers>
```
として使用する
