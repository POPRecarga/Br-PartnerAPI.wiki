#InPDV Exceptions

##Exception Codes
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

This message occurs when the API tries to use/delete a RecurringToken that doesn't exist.
> Obs: The user can delete any of his RecurringTokens at his POP private area.

###2.InvalidIdentifier
**Mensagem de erro:** _identifier must be informed_

This message occurs when the API receives no identifier when it is a mandatory field.

###4.InvalidTransaction
There are a few different error messages for this code, they are listed and explained below:

|Mensagem de Erro|Descrição|
|:---|:---   |
|_This customer is not currently active_|This happens when the API tries to authorize a transaction of an inactive Customer (users are activated during payment creation).|
|_RecurringToken is not active_|This message occurs when the API tries to use a RecurringToken that is not active in our database.|
|_RecurringToken is now locked for mismatching._|This message occurs when the comparation between the RecurringToken sent to our API and the one saved in our database fails.|
|_The transaction is not pending._|This message occurs when the API tries to resend a transaction token and the transaction is not pending.|
|_This transaction can't receive a chargeback._|This error occurs when the API tries to chargeback a transaction that already have a chargeback.|
|_The chargeback exceeds the transaction available amount._|This error occurs when the API tries to chargeback a transaction that exceeds the contract limit.|
|_The chargeback exceeds the transaction available amount._|This message occurs when the API tries to chargeback a value bigger than the available for the transaction.|
|_The transaction can't receive a chargeback because its time limit is expired._|This error occurs when the API tries to chargeback a transaction that has reached its limit date of chargeback.|

###5.NotAuthorizedTransaction
**Mensagem de erro:** _The transaction must be authorized._

This message occurs when the API tries to execute a transaction that wasn't authorized.

###6.InsufficientBalance
**Mensagem de erro:** _This customer dont have suficient balance._

This message occurs when the API tries to create/authorize/execute a transaction, and the client don't have enough POPs. In all cases our API sends SMS to inform the user that he needs more credit.

###7.ExpiredTransactionToken
**Mensagem de erro:** _The transaction token has expired by timeout._

This message occurs when the API tries to authorize a transaction that have an expired token (expiration time = 3 minutes). This exception also occurs when the API tries to resend an expired transaction token.

###8.InvalidTransactionToken
**Mensagem de erro:** _The transaction token is invalid._

This message occurs when the API tries to authorize a transaction but the validation token is wrong.

###9.AlreadyExecutedTransaction
**Mensagem de erro:** _The transaction already has its final state._

This message occurs when the API tries to process a transaction that is already processed.
>Ex. trying to execute a transaction that is finished or cancelled will result on this exception.

###10.NotAuthorizedApplication
**Mensagem de erro:** _The application is not authorized to do this operation._

This message occurs when an application tries to do an operation that he doesn't have permission.

###13.LockedCustomer
**Mensagem de erro:** _This customer can't do a payment because your status is locked._

This message occurs when the API tries to create/authorize/execute a payment and the user account is locked for security reasons

###15.InvalidContractConfiguration
**Mensagem de erro:** _The contract is expired._

This message occurs when the contract between your application and our API is expired. Please contact suporte@inpdv.com.br for more information.

###16.ValidationTokenMisMatch
**Mensagem de erro:** _validation token does not match_

This message occurs when the API tries to Authorize a new RecurringToken but the ValidationToken is wrong.

###17.AlreadyAuthorizedTransaction
**Mensagem de erro:** _The transaction already has been authorized._

This message occurs when the API tries to authorize a transaction that is already authorized.

###18.TokenAlreadyUsed
**Mensagem de erro:** _token already used_

This message occurs when the user tries to use the same token to validate more than one operation. Because we use Time-based One-time Password the user must wait for a while before we can generate a new token for him.
