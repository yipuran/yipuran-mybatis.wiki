# Array TypeHandler

配列型をサポートするＤＢにおける int[] , String[] , LocalDate[] , LocalDateTime[] , double[]
とのマッピングをする為のハンドラを<br>
org.yipuran.mybatis.types パッケージに以下を持つ。

|Handler class|ターゲット|JdbcType|
|:--|:--|:--|
|IntArrayTypeHandler|int[]|INTEGER|
|StringArrayTypeHandler|String[]|VARCHAR , TEXT|
|DoubleArrayTypeHandler|double[]|DOUBLE|
|LocalDateArrayTypeHandler|LocalDate[]|DATE|
|LocalDateTimeArrayTypeHandler|LocalDateTime[]|TIMESTAMP|

## SQLMap &lt;resultMap&gt; での指定方法

```XML
<result column="ary1" property="ary1" typeHandler="org.yipuran.mybatis.types.IntArrayTypeHandler"
        jdbcType="ARRAY" javaType="int" />
<result column="ary2" property="ary2" typeHandler="org.yipuran.mybatis.types.StringArrayTypeHandler"
        jdbcType="ARRAY" javaType="string" />
<result column="ary3" property="ary3" typeHandler="org.yipuran.mybatis.types.DoubleArrayTypeHandler"
        jdbcType="ARRAY" javaType="double" />
<result column="ary4" property="ary4" typeHandler="org.yipuran.mybatis.types.LocalDateArrayTypeHandler"
        jdbcType="DATE" javaType="java.time.LocalDate" />
<result column="ary5" property="ary5" typeHandler="org.yipuran.mybatis.types.LocalDateTimeArrayTypeHandler"
        jdbcType="TIMESTAMP" javaType="java.time.LocalDateTime" />
```
## &lt;typeHandlers&gt; 個別の指定
```XML
<typeHandlers>
    <typeHandler handler="org.yipuran.mybatis.types.IntArrayTypeHandler" jdbcType="ARRAY" />
    <typeHandler handler="org.yipuran.mybatis.types.StringArrayTypeHandler" jdbcType="ARRAY" />
    <typeHandler handler="org.yipuran.mybatis.types.DoubleArrayTypeHandler" jdbcType="ARRAY" />
    <typeHandler handler="org.yipuran.mybatis.types.LocalDateArrayTypeHandler" jdbcType="ARRAY" />
    <typeHandler handler="org.yipuran.mybatis.types.LocalDateTimeArrayTypeHandler" jdbcType="ARRAY" />
</typeHandlers>
```
## &lt;typeHandlers&gt; 他のタイプハンドラと伴に指定
```XML
<typeHandlers>
    <package name="org.yipuran.mybatis.types"/>
</typeHandlers>
```
