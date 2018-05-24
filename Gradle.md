Передача параметра в код: <br>
-используем ключ -D: например запуска теста `ClientApiTest -i -DtestType=Prod -Dphone=999` <br>
-сохраняем в systemProperty в своей таске:     `systemProperty("test", System.getProperty("phone"))` <br>
-получаем параметр в коде: `System.getProperty("test")`
