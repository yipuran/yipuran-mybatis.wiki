# プロシジャ呼出しの方法

## プロシジャ
```SQL
CREATE PROCEDURE `sp_quaters`(IN stime datetime, IN etime datetime)
BEGIN
	declare ctime DATETIME;
	set ctime = stime;
	DROP TABLE IF EXISTS debugs;
	create temporary table debugs ( ctime datetime );
	while ctime <= etime do
		insert into debugs select ctime;
		SET ctime = adddate(ctime, interval 15 minute);
	end while;
	SELECT * FROM debugs;
END
```
## SQLMap
select タグで statementType に CALLABLE を指定する。
プロシジャ内で SELECT した結果を resultType で受け取る。
```XML
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.sample.SampleMapper">
<select id="calltest" statementType="CALLABLE" parameterType="map" resultType="java.time.LocalDateTime">
{
   call sp_quaters(#{start, jdbcType=TIMESTAMP, mode=IN}, #{end, jdbcType=TIMESTAMP, mode=IN})
}
</select>
</mapper>
```
## 実行

```Java
public class SimpleLogicImpl extends IBatisDao implements SimpleLogic{
   @QueryLimited
   @Override
   public List<LocalDateTime> exec(){
      Map<String, Object> map = new HashMap<>();
      map.put("start",  LocalDateTime.of(LocalDate.now(), LocalTime.of(11, 0)));
      map.put("end",  LocalDateTime.of(LocalDate.now(), LocalTime.of(13, 0)));
      List<LocalDateTime> list = getSqlSession().selectList(bindId(SampleMapper.class, "calltest"), map);
      return list;
   }
}
```
