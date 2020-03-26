## Para criar uma conta
`https://localhost:44377/api/v1/account/create`
***

`
{
  "accountId": "d882f24c-f626-419c-94f1-ee5293cbdd56",
  "number": "00000-1",
  "DateCreate":"2020-03-25",
  "Operation":1
}
`
## Para listar todas as contas
`https://localhost:44377/api/v1/account/list`
***

## Para excluir uma conta
`https://localhost:44377/api/v1/account/delete/3fa85f64-5717-4562-b3fc-2c963f66afa6`

***
## Para efetuar um lançamento
`https://localhost:44377/api/v1/accountingentry/create`
***
`{
  "originAccountNumber": "00000-2",
  "destinyAccountNumber": "00000-1",
  "value": 300
}`
***
## Para listar todos os lançamentos
`https://localhost:44377/api/v1/accountingentry/list/00000-2`
***
