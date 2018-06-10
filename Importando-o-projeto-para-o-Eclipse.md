# Importando o EasyCond para o Eclipse 
Após clonar o repositório com o Git ou baixar o arquivo ZIP e extrair para uma pasta de sua preferência, será necessário importar a pasta do projeto para o Eclipse: 

1. No Eclipse, abra o menu **File** e clique na opção **Import...**
![](https://i.imgur.com/8LEO9JO.png)

2. Pesquise por **Maven** e selecione a opção **Existing Maven Projects**.
![](https://i.imgur.com/CBXk1LS.png)

3. No campo **Root Directory**, clique em **Browse** e selecione a pasta onde o repositório foi clonado ou onde o arquivo ZIP foi extraído.
![](https://i.imgur.com/KrAetA2.png)

4. Certifique-se de que o projeto está listado e marcado no campo **Projects** e clique em **Finish** para iniciar a importação do EasyCond e suas dependências.

![](https://i.imgur.com/v16XMaN.png)

5. Após o término da importação, o projeto estará disponível na aba **Project Explorer** com a seguinte estrutura abaixo:

![](https://i.imgur.com/jqlAhzy.png)

# Adicionando e executando o EasyCond no Tomcat integrado do Eclipse

**IMPORTANTE:** Antes de executar o sistema, certifique-se de que o banco de dados `easycond` está criado no MySQL. Caso contrário, crie o banco no **MySQL Workbench** utilizando o script disponível na página [Modelo de Dados](https://github.com/ibgreg/EasyCond/wiki/Modelo-de-Dados).

1. Na aba **Servers** localizada na parte inferior da IDE, clique com o botão direito no servidor do Tomcat 8 e em seguida clique na opção **Add and Remove...**

![](https://i.imgur.com/bidDxT0.png)

2. Na lista **Available**, selecione o projeto do EasyCond e clique no botão **Add** para adicioná-lo na lista **Configured**. Clique em **Finish** para confirmar.

![](https://i.imgur.com/EnC00Ed.png)

3. O EasyCond deverá ser exibido junto com o Tomcat conforme mostra a imagem abaixo:
![](https://i.imgur.com/RAilsRd.png)

Feito isso, inicie o servidor Tomcat no Eclipse clicando em **Start** ou **Debug**. Quando o servidor ficar no estado **Started, Synchronized**, abra o seu navegador de internet e acesse o endereço `http://localhost:8080/easycond`. Se o procedimento der certo, a tela de login do EasyCond será exibida conforme mostra abaixo:
![](https://i.imgur.com/uIQvP3t.png)

Para entrar no EasyCond e ter acesso a suas funcionalidades, crie uma conta clicando no link **Novo usuário? Cadastre-se aqui**. Até o momento da elaboração do projeto, a primeira conta a ser cadastrada terá os **privilégios de Administrador** por padrão. Após a criação da conta de Administrador, as demais contas que serão criadas estarão com o **privilégio de condômino**.