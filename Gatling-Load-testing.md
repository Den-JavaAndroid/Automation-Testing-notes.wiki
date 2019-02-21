**Статьи**<br>
https://habrahabr.ru/company/tinkoff/blog/344818/ - кратко и понятно по основам gatling

Запуск сценария с консоли **sbt: gatling:testOnly [_simulationName_]**

Передача параметра из консоли в тест https://gatling.io/docs/2.3/cookbook/passing_parameters/

Указывание длительности в разных единицах - **seconds, minutes, hours**: нужен `_import scala.concurrent.duration.__`


## # Список функций
https://gatling.io/docs/current/cheat-sheet/
### check
При использовании xpath в случае использования префикса необходимо указывать в виде check("xpathexp", List("prefix"->"urlofprefix") <br>
Отправка запроса при выполнении условия наличия нужного поля
`    doIf(session => session("example").asOption[String].nonEmpty) {
      exec(http(requestName)`

### simulation setup (настройка сценария)
rampUsers(nbUsers) over(duration): Injects a given number of users with a linear ramp over a given duration. - линейный рост нагрузки <br>
`  setUp(`
    `scn.inject(rampUsers(2000) over(60))   //2000 юзеров за 60 сек`
      `.protocols(BaseClientAPISimulation.httpProtocol)`
  `)` <br>
если нужно протестить на определенном числе запросов в сек, нужно использовать **Throttling** - https://gatling.io/docs/2.3/general/simulation_setup/


**Запуск как jar** https://3tty0n.github.io/gatling-thrift/features/execute-as-jar.html