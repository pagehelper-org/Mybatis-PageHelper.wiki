
3.1.7版本升级到 4.1.2 出现异常
项目用4.1.2，遇到 Union 查询
加分页
PageHelper.startPage(pageNumber, pageSize);
返回  Page<Map<String,Object>>  则报错
`执行下面sql报错
java.lang.NoSuchMethodError: net.sf.jsqlparser.statement.select.SetOperationList.getSelects()Ljava/util/List;
`
去掉PageHelper.startPage(pageNumber, pageSize);  返回List  则不会报错
如果换成3.1.7 版本  代码不需要改动 也不会报错 也有分页信息
