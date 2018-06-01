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

# Instalação da IDE Eclipse Oxygen: 
A IDE utilizada para o desenvolvimento e execução do EasyCond é a **Eclipse Oxygen for Java EE**. O processo de instalação é o mesmo do Tomcat: extrair o arquivo ZIP baixado na seção **Requisitos**. No caso do Eclipse, você pode escolher o diretório onde os arquivos da IDE serão armazenados. 

1. Para abrir a IDE, execute o arquivo **eclipse.exe** disponível no diretório.
![](https://i.imgur.com/Wo3IplP.png) 

2. Será exibido uma tela para escolher o diretório do seu workspace. Por padrão o Eclipse cria o diretório **eclipse-workspace**, mas você poderá alterar para uma outra pasta digitando ou escolhendo o seu diretório pelo botão **Browse**. Após escolher o diretório do seu workspace, marque a opção **Use this as the default** para defini-lo como workspace padrão e clique em **Launch**.
![]( https://i.imgur.com/6uBGVQF.png)

3. Depois de carregada a IDE, será exibida uma tela de boas-vindas na primeira execução. Desmarque a opção **Always show Welcome at start up** e feche a aba **Welcome** para entrar na perspectiva de desenvolvimento do Eclipse. 
![](https://i.imgur.com/NkEOYjy.png)

### Integrando o Apache Tomcat com o Eclipse: 

Com o ambiente de desenvolvimento do Eclipse pronto, é hora de adicionar o servidor do Tomcat para poder enviar e executar o projeto EasyCond diretamente na IDE. 

1. Clique na aba **Servers** (localizada na parte inferior do Eclipse) e em seguida clique no link disponível para adicionar um servidor. 
![](https://i.imgur.com/FO8Tjtk.png) 

2. Na tela **New Server** pesquise por **tomcat**, selecione a opção **Tomcat v8.5 Server** na lista e clique em **Next**.

![](https://i.imgur.com/jlPIpZA.png) 

3. No campo **Tomcat installation directory** digite ou selecione pelo **Browse** o diretório onde o Tomcat 8.5 está instalado (instalado em `C:\apache-tomcat-8.5.31`) e no campo JRE, altere para a JRE instalada no Windows (`jre1.8.0_XXX`). Clique em **Finish** para concluir.
![](https://i.imgur.com/7EERyx6.png)

4. Concluído o processo, o servidor do Tomcat 8.5 estará disponível para execução na aba **Servers**.
![](https://i.imgur.com/yqbruQj.png)

### Configurando a quantidade de memória disponível para uso do Tomcat no Eclipse: 

1. Clique duas vezes no servidor **Tomcat v8.5** na aba **Servers**. 

2. Será aberta a tela **Overview** com todas as configurações do servidor. Na categoria **General Information**, clique no link **Open launch configuration**. 
![](https://i.imgur.com/d2XcV1j.png)

3. Na aba **Arguments**, adicione ao final do campo **VM Arguments** o parâmetro `-Xms256m -Xmx1024m` e clique em OK para salvar a configuração de memória para o Tomcat no Eclipse. 

![](https://i.imgur.com/BtkJ78y.png)

### Testando o servidor Tomcat no Eclipse: 

Para iniciar o servidor Tomcat no Eclipse, clique no botão **Debug** ou **Start** disponíveis no canto superior-direito da aba **Servers** (marcados em vermelho na imagem):
 ![](https://i.imgur.com/kzBrJmA.png)

Durante o processo de inicialização, o Eclipse automaticamente alternará para a aba **Console** exibindo o log de inicialização do Tomcat. Após a exibição da mensagem `Server startup in XXXX ms`, a IDE retornará para a aba **Servers** e o servidor **Tomcat v8.5** será exibido com o estado **Started, Synchronized** (em modo debug, será exibido o estado **Debugging, Synchronized**), indicando que o servidor está executando normalmente: 
![](https://i.imgur.com/yTx0LF1.png)
![](https://i.imgur.com/TayA44Z.png)

Para parar o servidor, clique no botão **Stop** no canto superior-direito (icone vermelho) 

# Instalação e configuração do MySQL Server
1. Faça o download do instalador do MySQL Server disponível na seção **Requisitos**, de acordo com a arquitetura utilizada no seu Windows. 

2. Ao executar o instalador, aceite os termos de uso marcando a caixa localizada na parte inferior e clique em **Next**.
![](https://i.imgur.com/MRGwHHA.png)

3. Na tela **Choosing a Setup Type**, marque a opção **Server only** para instalar apenas o MySQL Server e clique em **Next**.
![](https://i.imgur.com/KyKVr2M.png)

4. Se o instalador exibir a tela **Check Requirements**, será necessário instalar os demais requisitos necessários para a execução do MySQL Server. Para instalá-los, clique no botão **Execute**, aguarde o término da instalação e em seguida clique em **Next**. **Caso não seja exibida esta tela, pule para o passo 5**.
![](https://i.imgur.com/I3hq3PK.png)

5. Clique em **Execute** para iniciar a instalação. Quando o status da instalação alterar para **Completed**, clique em **Next**.
![](https://i.imgur.com/IyFr0Nr.png)

6. Em seguida, será feito o processo de configuração do MySQL Server. Clique em **Next** para iniciar.
![](https://i.imgur.com/QEqx293.png)

7. Na tela **Type and Networking**, mantenha as configurações conforme mostra a imagem abaixo:
![](https://i.imgur.com/eoSYLPq.png)

8. Em **Accounts and Roles** será configurada a senha do username **root**. Digite `root` nos campos **MySQL Root Password** e **Repeat Password** e clique em **Next**.
![](https://i.imgur.com/vjVi5Mu.png)

9. Em **Windows Service**, mantenha as configurações padrão do instalador.
![](https://i.imgur.com/RyRsiC2.png)

10. Na tela **Apply Configuration**, clique no botão **Execute** para aplicar as configurações do servidor MySQL. Quando todos os itens da lista estiverem marcados como concluídos, clique no botão **Finish** e em **Next**.
![](https://i.imgur.com/JVmOWmc.png)

11. A instalação do MySQL Server foi concluida. Clique em **Finish** para fechar o instalador.
![](https://i.imgur.com/lEzhJVl.png)

# Instalação do MySQL Workbench 
Depois de instalado o MySQL Server, será necessário instalar o MySQL Workbench para gerenciar o banco de dados e as tabelas armazenadas do EasyCond. 

1. Faça o download do instalador do MySQL Workbench disponível na seção **Requisitos**, de acordo com a arquitetura utilizada no seu Windows. 

2. Execute o instalador e clique em **Next**.

![](https://i.imgur.com/dMdLsxp.png)

3. Verifique se o diretório está configurado para ser instalado em `C:\Program Files\...` e clique em **Next**.

![](https://i.imgur.com/gKD86Md.png)

4. Selecione a opção **Complete** para instalar todo o conteúdo necessário do MySQL Workbench e clique em **Next** para iniciar a instalação.

![](https://i.imgur.com/q54Ov7e.png)

5. A instalação do MySQL Workbench foi concluída. Clique em **Finish** para fechar o instalador e executar o Workbench.

![](https://i.imgur.com/wbka6E1.png)

### Entrando na conexão do MySQL Server no Workbench: 

Ao abrir o MySQL Workbench, será exibido na região **MySQL Connections** a conexão configurada do MySQL Server nomeada como **Local instance MySQL56** com o username `root` e o endereço e porta como `localhost:3306`. 
![](https://i.imgur.com/0tfRoMn.png)

Clique no **Local instance MySQL56** e digite a senha configurada (`root`) na tela a seguir. Se preferir, você pode salvar a senha marcando a opção **Save password in vault** 

![](https://i.imgur.com/KvEeC9n.png)

Após se conectar com sucesso, será exibido o painel com o editor de querys e a lista de bancos (**Schemas**) disponíveis. É nesse ambiente onde será feito o gerenciamento das tabelas de dados do EasyCond. 
![](https://i.imgur.com/nDO3z8o.png)

# Adicionando a dependência do MySQL Connector para o Tomcat 8 

O EasyCond utiliza o **Spring Framework** para a segurança do sistema, com serviços de autenticação e grupos de privilégio para restrição de funcionalidades. Com o uso desse framework, o gerenciamento da conexão do servidor de banco de dados MySQL deverá ser feita pelo próprio Tomcat, evitando problemas de transação ou de conexão com o banco. 

Para fazer esse gerenciamento no Tomcat, baixe o JAR do **MySQL Connector** disponível no tópico **Requisitos** e mova o arquivo para a pasta **lib** no diretório do Tomcat: 
![](https://i.imgur.com/Dxwfmmj.png)

**OBS: Alguns navegadores (como o Google Chrome) podem identificar o arquivo JAR como malicioso e impedir o download. Caso isso aconteça, clique no botão Manter para concluir o download.**