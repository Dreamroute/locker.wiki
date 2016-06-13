# MyBatis Optimistic Locker Plugin #

### MyBatis Optimistic Locker Plugin ###

[![Build Status](https://travis-ci.org/mybatis/mybatis-3.svg?branch=master)](https://travis-ci.org/mybatis/mybatis-3)
[![Coverage Status](https://coveralls.io/repos/mybatis/mybatis-3/badge.svg?branch=master&service=github)](https://coveralls.io/github/mybatis/mybatis-3?branch=master)
[![Dependency Status](https://www.versioneye.com/user/projects/56199c04a193340f320005d3/badge.svg?style=flat)](https://www.versioneye.com/user/projects/56199c04a193340f320005d3)
[![Maven central](https://maven-badges.herokuapp.com/maven-central/org.mybatis/mybatis/badge.svg)](https://maven-badges.herokuapp.com/maven-central/org.mybatis/mybatis)
[![License](http://img.shields.io/:license-apache-brightgreen.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
[![Stack Overflow](http://img.shields.io/:stack%20overflow-mybatis-brightgreen.svg)](http://stackoverflow.com/questions/tagged/mybatis)
[![Project Stats](https://www.openhub.net/p/mybatis/widgets/project_thin_badge.gif)](https://www.openhub.net/p/mybatis)

![mybatis](http://mybatis.github.io/images/mybatis-logo.png)

----------

	Description: This plugin is aimed to solve MyBatis Generator automatically generates the update label <br>
	without optimistic locking problems, bring development is simple and elegant way of implementation.

----------
### 1. How to use：Add the plugin into your mybatis config file, that's ok。 ###
	<plugins>
		<plugin interceptor="com.mook.locker.interceptor.OptimisticLocker"/>
	</plugins>

----------

### 2. config explain： ###
	
The default property in your javabean is 'version', which mapping in database column, but also, you can define by yourself. Like below: 

	<plugins>
		<plugin interceptor="com.mook.locker.interceptor.OptimisticLocker">
			<property name="versionColumn" value="xxx"/>
		</plugin>
	</plugins>

----------

### 3. The Result： ###
> sql before：**update user set name = ?, password = ?, version = ? where id = ?**

> sql after：**update user set name = ?, password = ?, version = ? where id = ? and version = ?**

----------


### 4. describe the version： ###
	1. After PreparedStatement set the first version, the plugin will increase 1 by plugin self, and set into the second version.
	2. For you, the locker's controlling is transparent, like Hibernate optimistic, you need not care other things.

----------
### 5.Plugin principle description： ###
	The plugin intercepte the mybatis's update sql, append optimistic marker, for example, the original sql is:
	update user set name = ?, password = ?, version = ? where id = ?,
	then user need not to override the sql, by the plugin help, it will auto override the sql to:
	update user set name = ?, password = ?, version = ? where id = ? and version = ?.
	the plugin will auto complete the option.

----------


### 6.Plugin default convention： ###
	1. The plugin will intercepte update sql, the Statement must be PreparedStatement, only for this type;
	2. the <update> tag in mapper.xml must mapping with a Interface Mapper, that means the way mybatis recommend, but one or more
		Mapper method can mapping one <update> tag, because mybatis params flexible.
	3. The plugin will not do anything for the result of a sql, like throw a exception if the update result is 0.
	4. Default, the plugin will intercepte all the update sql, if you want to except one, you can add a annotation on the Mapper method
		@VersionLocker(false) or @VersionLocker(value = false).
	5. The plugin don't support batch update. because developed it will very hard.
	6. Mapper interface's params must be the same with your introduction params. Because there is no any way to get the interface params names
		below JDK8, so, the plugin interior use the method singnature to mapping.

----------


### 7. About Plugin： ###
	If you have any suggestion, welcome give your msg, at the same time, you can pull request, I will add your suggestion in the plugin to
	resolve problems better.

----------
### 8.Demo ###
	1. Create the table, the table name is smart_user(maybe your table name);
	2. The table columns are: id(int)，name(varchar)，password(varchar)，version(bigint);
	3. run/debug the junit test method in com.mook.locker.misc.test.mapper, observe the result in console.
	4. Before invocation every test method, it will init the init row data, id is 100, version is 100, other not care.

----------

### 10.About author： ###
	QQ：342252328
	Email：342252328@qq.com
