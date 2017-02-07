# Ambiente de Teste
Nós disponibilizamos para nossos parceiros uma versão de testes da nossa API para facilitar nos testes de integração. Ela funciona exatamente igual à versão de produção, e nela você pode criar contas de usuário, transações e testar todas as nossas funcionalidades.

## Links do Ambiente de Teste
### API
https://api.sandbox.inpdv.com.br

Essa é a URL do nosso Ambiente de Teste. Caso você queira fazer transações de teste você pode usar as credenciais da nossa loja de exemplo:

**Credenciais da Loja Exemplo**
```
client_id = 3
client_secret = 3333
```
Essa loja possui as permissões para realizar tanto a compras normais, como compras com 1 clique.
>Para mais informações sobre como usar nossa API clique [aqui](https://github.com/POPRecarga/PartnerAPI/wiki#how-to-use)

### Criando um Usuário no Ambiente de Testes

Para criar um novo usuário nosso ambiente de testes você vai precisar de um celular que seja capaz de receber mensagens de SMS. Recomendamos seguir os dois passos abaixo.

#### 1.Adicionando Créditos na Conta

Se você quer criar uma conta nova, ou apenas adicionar mais crédito em uma já existente use nosso POS Virtual:
https://pos.sandbox.inpdv.com.br

_Escolha POP como opção de Recarga_

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step1.PNG)

_Selecione a quantidade de saldo que você quer adicionar_

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step2.PNG)

_Digite e confirme o número do seu celular com o código regional_

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step3n4.PNG)

_Confirme e conclua a operação_

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step5.PNG)

**Se é a primeira vez que você adicionar créditos a um número, você precisará ativar sua conta.**

#### 2.Ativação de Conta
Existe duas maneiras de ativar sua conta POP. 
 
+ Via SMS - Depois de completar sua primeira recarga, você recebera um SMS pedindo para responder seu CPF. Basta enviar um SMS(gratuitamente) com seu CPF para a LA 29800 para ativar sua conta.
+ Via Site - Caso você não consiga ativar sua conta via SMS, você pode usar nosso portal de testes para ativar sua conta. 

### Portal de Testes
Esse portal pode ser usado para criar e acessar sua conta. Ele é idêntico ao portal pessoal dos usuários em produção, nele você pode ver todas as suas informações pessoais, bem como seu histórico de transações. 

Acesse aqui o [Portal de Testes](https://portal.sandbox.inpdv.com.br/account).

### Loja Virtual
Esse site é um exemplo simples de Loja Virtual que usa POPRecarga como método de pagamento. Nele você pode usar sua conta de teste para testar o fluxo de compras online usando o POPRecarga como método de pagamento.


Acesse aqui a [Loja Virtual](https://store.sandbox.inpdv.com.br).

