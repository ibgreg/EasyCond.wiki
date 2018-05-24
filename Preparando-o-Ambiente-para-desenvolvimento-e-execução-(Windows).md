# Requisitos:
Para desenvolver e executar o projeto EasyCond no Windows, será necessário instalar os seguintes itens:

* [Java Development Kit/Java Runtime Environment v1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Apache Tomcat v8.5](http://www-us.apache.org/dist/tomcat/tomcat-8/v8.5.31/bin/apache-tomcat-8.5.31.zip)
* IDE Eclipse Oxygen for Java EE v4.7 ([32-bits](http://eclipse.c3sl.ufpr.br/technology/epp/downloads/release/oxygen/3a/eclipse-jee-oxygen-3a-win32.zip)/[64-bits](http://eclipse.c3sl.ufpr.br/technology/epp/downloads/release/oxygen/3a/eclipse-jee-oxygen-3a-win32-x86_64.zip))
* [MySQL Server v5.6](https://dev.mysql.com/get/Downloads/MySQLInstaller/mysql-installer-community-5.6.40.1.msi)
* MySQL Workbench v6.3 ([32-bits](https://downloads.mysql.com/archives/get/file/mysql-workbench-community-6.3.8-win32.msi)/[64-bits](https://downloads.mysql.com/archives/get/file/mysql-workbench-community-6.3.8-winx64.msi))
* [JAR do MySQL Connector](http://central.maven.org/maven2/mysql/mysql-connector-java/5.1.30/mysql-connector-java-5.1.30.jar) (para ser adicionado na pasta lib do Tomcat)

# Instalação do JDK/JRE:
1. Acesse a central de downloads do Java Development Kit (link disponível no tópico Requisitos) e procure os links de download da versão **8u172**. Marque a opção **Accept License Agreement** (destacado em vermelho na imagem) e baixe o instalador (marcado em azul) de acordo com a arquitetura do seu Windows (x86 para 32-bits/x64 para 64-bits)
![](https://i.imgur.com/fc3mgOp.png)

2. Execute o instalador do Java e clique em **Next**. Será exibida uma tela com os componentes que serão instalados. Verifique se todas as opções estão marcadas conforme a imagem abaixo, clique em **Next** e aguarde o processo de instalação do JDK.
![](https://i.imgur.com/FaUL3il.png)

3. Em seguida, será aberta a tela de instalação do JRE. Mantenha o diretório padrão do instalador e clique em **Próximo**.

![](https://i.imgur.com/R1WRDzA.png)

4. Após o término da instalação da JRE, clique em **Close** para concluir a instalação do JDK/JRE.
![](https://i.imgur.com/I1BHHB3.png)

### Configuração das variáveis de ambiente
Com o JDK e o JRE instalados, será necessário configurar as variáveis de ambiente do Java para o sistema do Windows:

1. No Menu Iniciar, pesquise por **Sistema** e clique no primeiro item.

![](https://i.imgur.com/mBtb0Wl.png)

2. Clique na opção **Configurações avançadas do sistema** no menu lateral e em seguida, clique no botão **Variáveis de ambiente** na tela de **Propriedades do Sistema**.
![](https://i.imgur.com/cVKXfp9.png)![](https://i.imgur.com/XysDOKh.png)

3. Será aberta uma tela com os registros das Variáveis do Usuário e do Sistema. Na região **Variáveis do Sistema**, clique no botão **Novo**.
![](https://i.imgur.com/5pBn20w.png)

4. No campo **Nome da variável** digite o nome `JAVA_HOME` e no campo **Valor da variável** digite o diretório onde o JDK está instalado (o diretório padrão é `C:\Program Files\Java\jdk1.8.0_172`). Clique em **OK** para salvar.
![](https://i.imgur.com/HxkhI67.png)

5. Na mesma região onde foi criada a variável **JAVA_HOME**, procure a variável **Path** e clique em **Editar**. Caso apareça a tela abaixo com a lista de diretórios salvos, clique no botão **Editar texto**.

![](https://i.imgur.com/p3YgzNI.png)

6. Adicione ao final do campo **Valor da variável** o valor `;%JAVA_HOME%\bin` e clique em **OK**.  
![](https://i.imgur.com/P6cs4qg.png)

7. Clique em **OK** nas telas **Variáveis de Ambiente** e **Propriedades do Sistema** para salvar as configurações.

### Testando a instalação do Java

Para verificar se o Java está presente no sistema, abra o **Prompt de Comando (cmd)** e digite o comando `java -version`. Caso seja exibido a informação da versão conforme mostra na imagem abaixo, significa que o Java foi instalado corretamente:
![](https://i.imgur.com/y3VwNLj.png)

# Instalação do servidor Apache Tomcat:
Após baixar o arquivo **ZIP** do Apache Tomcat 8.5 (ver tópico **Requisitos**), extraia-o na raiz do Disco Local (`C:\`):
![](https://i.imgur.com/qS7Aazp.png)

### Configuração das variáveis de ambiente:
Assim como o Java, o Apache Tomcat precisa da adição de Variáveis de Ambiente para o seu funcionamento. Para adicionar, repita os **passos 1 a 3** no subtópico **Configuração das variáveis de ambiente** do item **Instalação do JDK/JRE**.

Adicione as seguintes variáveis:

* **Nome da variável:** `CATALINA_HOME`
* **Valor da variável:** Diretório onde o Tomcat foi extraído (`C:\apache-tomcat-8.5.31`)
![](https://i.imgur.com/SSoJdjt.png)
* **Nome da variável:** `CATALINA_OPTS`
* **Valor da variável:** `-Xms256m -Xmx1024m`

![](https://i.imgur.com/Zcthg83.png)

Clique em **OK** em todas as telas para salvar as configurações 

### Configurações adicionais
* **Alterando o timeout do servidor:**

Dependendo das especificações do PC onde será executado, o projeto poderá demorar para iniciar no Tomcat. Para resolver esse problema, recomendamos o aumento do tempo de timeout da sessão seguindo os procedimentos abaixo:

1. No diretório do Tomcat, entre na pasta **conf** e abra o arquivo **web.xml** com um editor de texto (de preferência o [Notepad++](https://notepad-plus-plus.org/)).
![](https://i.imgur.com/xga0TUY.png)

2. Localize no arquivo (Ctrl+F) a variável `<session-config>` e na variável `<session-timeout>`, substitua o valor `30` por um valor entre 45 a 60. Salve o arquivo para finalizar as alterações.
![](https://i.imgur.com/TRAfzF5.png)

### Testando a instalação do Tomcat:
Para testar o servidor, abra a pasta **bin** no diretório do Tomcat e execute o arquivo **startup.bat**:
![](https://i.imgur.com/3OaR3Q4.png)

Será aberta uma tela do Prompt de Comando. Na primeira execução, aparecerá também uma tela de bloqueio do Firewall do Windows. Clique em **Permitir acesso** para continuar a inicialização do servidor. A mensagem `Server startup in XXXXms` deverá aparecer ao final do log:
![](https://i.imgur.com/MGMFsve.png)

Abra o seu navegador de internet e acesse o endereço `http://localhost:8080`. Se aparecer a página na imagem abaixo, significa que o Tomcat está funcionando com sucesso:
![](https://i.imgur.com/zcyEqw9.png)

Para encerrar o servidor do Apache Tomcat, execute o arquivo **shutdown.bat**