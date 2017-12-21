Info for JMeter

### Формирование даты в BeanShell для запросов
    import java.text.SimpleDateFormat; 
    import java.util.Date; 
    Date date = new Date(); 
    date.setDate(date.getDate()+3); 
    SimpleDateFormat df = new SimpleDateFormat("yyyy-MM-dd");  //2017-07-30
    String formattedDate = df.format(date); 
    vars.put("EffectiveDate",formattedDate);

###Useful Jmeter dashboard for Graphana
https://grafana.com/dashboards/1152