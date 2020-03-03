To connect to a secure nifi registry from nifi you can use below steps

Step1> please create a JAAS file with below content 

RegistryClient {
    com.sun.security.auth.module.Krb5LoginModule required
    useKeyTab=true
    keyTab="<any keytab present on nifi server and readable by nifi>"
    storeKey=true
    useTicketCache=false
    principal="<principle>";
};

Step2> please add below line in bootstrap.conf via cloudera manager
java.arg.7=-Djava.security.auth.login.config=/path/to/jaas.conf

Please check if java.arg.7 property is not exist already in bootstrap.conf, if it does then you can use next sequential number like java.arg.8