1. Na camada 01- Application selecione o projeto Super.Digital.WebAPI
* Configure a ConnectionString  do banco de dados no arquivo EntityFrameworkConfig localizado na pasta Configuration
* Click com o botão direito sobre o projeto
* Selecione o menu `Open Command Line/Default`
* Execute essa linha para criar o banco de dados 
* `dotnet ef migrations database update --project ../super.digital.data --context SuperDigitalDbContext`


