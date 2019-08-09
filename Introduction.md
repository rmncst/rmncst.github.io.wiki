# Arquitetura Básica do Sistema

A arquitetura básica do sistema tem basicamente 4 unidades básicas interdependentes para compor toda a solução. Cada camada, deverá seguir obrigatoriamente seu padrão e suprir sua necessidade, e nada nem a mais nem a menos do que isso. Por exemplo, é responsabilidade da camada DAO ( clique aqui para saber mais sobre essa camada ) prover acesso físico aos dados, estejam os mesmos em bancos de dados relacionais, PIMS, planilhas, etc. Mais não é responsabilidade do DAO, incluir regras de negócios complexas, isso é responsablilidade da BLL.
Sendo assim, o sistema segue um modelo com 4 camadas, sendo a primeiro de acesso físico aos dados, as duas itnermediárias de definição de domínio e de armazenamento de regras de negócios, e a última por sua vez, seria a camada de apresentação. 

Segue um esquema 

![piramide](http://1.bp.blogspot.com/-fXBCI1Z9tZM/U5nm4-YzVcI/AAAAAAAACcQ/lFJfJXMYp_Q/s400/Introduction+to+Object+Oriented+Programming+Concepts+in+Java.jpg)