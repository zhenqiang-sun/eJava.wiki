## JDBC配置文件：
默认使用properties文件进行配置
默认文件路径为resources/jdbc. properties

`
driver=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://10.100.1.232:3306/bdcc_dev?useUnicode=true&characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull&serverTimezone=UTC
username=erlitech
password=1q2w3e4R
#是否允许返回值为null，如不允许，则用空字符串""替换null
allowResultNull=0
`


## XdbUtil常用方法：

`
    /**
     * 查询多条记录
     *
     * @param xql xql对象
     * @return 查询结果JSONArray
     */
    public static JSONArray readList(XqlUtil xql)


    /**
     * 查询单条记录
     *
     * @param xql xql对象
     * @return 查询结果JSONObject
     */
    public static JSONObject readOne(XqlUtil xql)


    /**
     * 查询单条记录单值
     *
     * @param xql xql对象
     * @param key 查询字段
     * @return 查询结果String
     */
    public static String readValue(XqlUtil xql, String key)

    /**
     * 查询记录数, 输入xql
     *
     * @param xql xql对象
     * @return 查询结果Integer
     */
    public static Integer readNum(XqlUtil xql)


    /**
     * 查询记录, 输入sql
     *
     * @param sql 查询SQL语句
     * @return 查询结果JSONArray
     */
    public static JSONArray select(String sql)

    /**
     * 执行SQL，查
     *
     * @param sql 查询SQL语句
     * @return 查询结果JSONArray
     */
    public static JSONArray executeQuery(String sql) 


    /**
     * 查询记录数, 输入sql
     *
     * @param sql 查询SQL语句
     * @return 查询结果Integer
     */
    public static Integer readNumBySql(String sql)


    /**
     * 新增记录
     *
     * @param xql xql对象
     * @return 新增记录主键
     */
    public static String insert(XqlUtil xql) 


    /**
     * 删除记录
     *
     * @param xql xql对象
     * @return 删除记录数
     */
    public static Integer delete(XqlUtil xql) 


    /**
     * 修改记录
     *
     * @param xql xql对象
     * @return 修改记录数
     */
    public static Integer update(XqlUtil xql) 


    /**
     * 执行SQL，增、删、改
     *
     * @param sql SQL语句
     * @return 执行结果
     */
    public static Integer executeUpdate(String sql) 

    /**
     * 执行SQL，增
     *
     * @param sql SQL语句
     * @return 执行结果
     */
    public static String executeInsert(String sql) 

    /**
     * 执行SQL，批量，无返回
     *
     * @param list SQL语句List
     */
    public static void executeBatchStaticSQL(List<String> list)

    /**
     * 新增记录，批量Xql
     *
     * @param listXql Xql对象List
     */
    public static void insertList(List<XqlUtil> listXql) 


    /**
     * 新增记录，批量数据
     *
     * @param table  表名
     * @param jaList 数据 JSONArray
     */
    public static void insertJaListWithTableName(String table, JSONArray jaList) 
`