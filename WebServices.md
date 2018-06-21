## Generate client java code from WSDL
**set JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8**  устанавливаем кодировку перед вызовом wsimport <br>
_**wsimport –Xnocompile –p pacageName –keep wsdlURL <br>**_
if error (... already in use. Use a class customization to resolve this conflict.): -B-XautoNameResolution<br> –p pacageName - можно не указывать, будет предопределенная в wsdl структура пакетов

## Autentification in SOAP request.
    import javax.xml.ws.BindingProvider;
    public class WSAuthentification {
    private BindingProvider bindingProvider;

    public WSAuthentification(Object portType) {
        if (portType instanceof AnythingAPIPortType) {
            bindingProvider = (BindingProvider) portType;
        }
        authentificateReruest();
    }

    private boolean authentificateReruest() {
        bindingProvider.getRequestContext().put(BindingProvider.USERNAME_PROPERTY, Credentials.USER_NAME);
        bindingProvider.getRequestContext().put(BindingProvider.PASSWORD_PROPERTY, Credentials.PASSWORD);
        return true;
    }
    }