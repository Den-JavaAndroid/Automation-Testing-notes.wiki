Логирование запроса из PreparedStatement https://www.javaworld.com/article/2073957/overpower-the-preparedstatement.html

## MySql. Код подключения к БД.
    `public DBHelper() {
        try {
            Class.forName(JDBC_DRIVER);
            if(conn == null)
                open();
        } catch(Exception e) {
            e.printStackTrace();
        }
    }


    public void open() {
        try {
            log.info("Connecting to DB " + DB_URL);
            conn = DriverManager.getConnection(DB_URL, USER, PASS);
            stmt = conn.createStatement();
        } catch (SQLException ex) {
            log.warn("Ошибка при подключении к БД");
        }
    }`