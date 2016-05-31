## 使用方法：
  1、在配置mybatis配置文件中增加插件，就这样完成了所有的工作：<br>
       	`<plugin interceptor="com.mook.locker.interceptor.OptimisticLocker">`<br>
	       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
        `<property name="versionColumn" value="version"/>`<br>
	`</plugin>`<br>
## 说明：
  之前：==> `update user set name = ?, password = ?, version = ? where id = ?`<br>
  之后：==> `update user set name = ?, password = ?, version = ? where id = ? and version = ?`<br>

    1.默认自增列名称为version，类型可以是int、long、float、double或者他们的包装类型；<br>
    2.接口参数有3中方式：a、实体对象；b、Map；c、@Param标记的简单参数；<br>
    3.默认拦截所有update方法，方法标记@VersionLocker(false)的除外；<br>