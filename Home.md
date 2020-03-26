1. Configure a ConnectionString  do banco de dados no appsetting.json.

2. Na camada 01- Application selecione o projeto Super.Digital.WebAPI
* Abre o command line 
* execute essa linha para criar o banco de dados 
 * `dotnet ef migrations database update --project ../super.digital.data --context SuperDigitalDbContext`


