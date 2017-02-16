#Exceções da InPDV

##Códigos de Exceção
|Código|Descrição do Código|
|:---:|---   |
|1|[NotFound](#1notfound)|
|2|[InvalidIdentifier](#2invalididentifier)|
|4|[InvalidTransaction](#4invalidtransaction)|
|5|[NotAuthorizedTransaction](#5notauthorizedtransaction)|
|6|[InsufficientBalance](#6insufficientbalance)|
|7|[ExpiredTransactionToken](#7expiredtransactiontoken)|
|8|[InvalidTransactionToken](#8invalidtransactiontoken)|
|9|[AlreadyExecutedTransaction](#9alreadyexecutedtransaction)|
|10|[NotAuthorizedApplication](#10notauthorizedapplication)|
|13|[LockedCustomer](#13lockedcustomer)|
|15|[InvalidContractConfiguration](#15invalidcontractconfiguration)|
|16|[ValidationTokenMisMatch](#16validationtokenmismatch)|
|17|[AlreadyAuthorizedTransaction](#17alreadyauthorizedtransaction)|
|18|[TokenAlreadyUsed](#18tokenalreadyused)|

##Exception Information

###1.NotFound
**Mensagem de erro:** _Recurring Token doesnt exist or it was cancelled_

Esta mensagem ocorre quando a API tenta usar / excluir um RecurringToken que não existe

###2.InvalidIdentifier
**Mensagem de erro:** _identifier must be informed_

Esta mensagem ocorre quando a API não recebe nenhum identificador quando é um campo obrigatório.

###4.InvalidTransaction
Há algumas mensagens de erro diferentes para este código, elas são listadas e explicadas abaixo:

|Mensagem de Erro|Descrição|
|:---|:---   |
|_This customer is not currently active_|Isso acontece quando a API tenta autorizar uma transação de um Cliente inativo (os usuários são ativados durante a criação do pagamento).|
|_RecurringToken is not active_|Esta mensagem ocorre quando a API tenta usar um RecurringToken que não está ativo em nosso banco de dados.|
|_RecurringToken is now locked for mismatching._|Esta mensagem ocorre quando a comparação entre o RecurringToken enviado para a nossa API e o salvo no nosso banco de dados falha.|
|_The transaction is not pending._|TEsta mensagem ocorre quando a API tenta reenviar um token de transação e a transação não está pendente.|
|_This transaction can't receive a chargeback._|Este erro ocorre quando a API tenta estornar uma transação que já tem um estorno.|
|_The chargeback exceeds the transaction available amount._|Este erro ocorre quando a API tenta cobrar uma transação que excede o limite do contrato.|
|_The chargeback exceeds the transaction available amount._|Esta mensagem ocorre quando a API tenta carregar um valor maior que o disponível para a transação.|
|_The transaction can't receive a chargeback because its time limit is expired._|Este erro ocorre quando a API tenta estornar uma transação que atingiu sua data limite de estorno.|

###5.NotAuthorizedTransaction
**Mensagem de erro:** _The transaction must be authorized._

Esta mensagem ocorre quando a API tenta executar uma transação que não foi autorizada.

###6.InsufficientBalance
**Mensagem de erro:** _This customer dont have suficient balance._

Esta mensagem ocorre quando a API tenta criar / autorizar / executar uma transação e o cliente não tem POP suficiente. Em todos os casos, nossa API envia SMS para informar ao usuário que ele precisa de mais crédito.

###7.ExpiredTransactionToken
**Mensagem de erro:** _The transaction token has expired by timeout._

Esta mensagem ocorre quando a API tenta autorizar uma transação com um token expirado (tempo de expiração = 3 minutos). Esta exceção também ocorre quando a API tenta reenviar um token de transação expirado.

###8.InvalidTransactionToken
**Mensagem de erro:** _The transaction token is invalid._

Essa mensagem ocorre quando a API tenta autorizar uma transação, mas o token de validação está errado.

###9.AlreadyExecutedTransaction
**Mensagem de erro:** _The transaction already has its final state._

Esta mensagem ocorre quando a API tenta processar uma transação que já está processada.
>Ex. Tentar executar uma transação que é concluída ou cancelada resultará nesta exceção.

###10.NotAuthorizedApplication
**Mensagem de erro:** _The application is not authorized to do this operation._

Esta mensagem ocorre quando um aplicativo tenta executar uma operação que ele não tem permissão.

###13.LockedCustomer
**Mensagem de erro:** _This customer can't do a payment because your status is locked._

Esta mensagem ocorre quando a API tenta criar / autorizar / executar um pagamento e a conta de usuário é bloqueada por razões de segurança

###15.InvalidContractConfiguration
**Mensagem de erro:** _The contract is expired._

Esta mensagem ocorre quando o contrato entre a sua aplicação ea nossa API expirou. Entre em contato com suporte@inpdv.com.br para mais informações.

###16.ValidationTokenMisMatch
**Mensagem de erro:** _validation token does not match_

Esta mensagem ocorre quando a API tenta Autorizar um novo RecurringToken mas o ValidationToken está errado.

###17.AlreadyAuthorizedTransaction
**Mensagem de erro:** _The transaction already has been authorized._

Esta mensagem ocorre quando a API tenta autorizar uma transação que já está autorizada.

###18.TokenAlreadyUsed
**Mensagem de erro:** _token already used_

Essa mensagem ocorre quando o usuário tenta usar o mesmo token para validar mais de uma operação. Como usamos uma Senha Única baseada no Tempo, o usuário deve esperar um pouco antes de conseguir gerar um novo token.
