## Datas

### DateTime
É o tipo de dado usado em C# para representar uma data. Representação de data é MUITO mais complexo do que parece, mas o DateTime é fácil de usar. Ele representa datas, horas ou os dois.

### Criando datas
 - Agora: `DateTime.Now`
 - Hoje: `DateTime.Today` *igual ao DateTime.Now, mas com as horas zeradas 00:00h*
 - Amanha: `DateTime.Today.AddDays(1)` *se for o ultimo dia troca de mes/ano automatico*
 - Ontem: `DateTime.Today.AddDays(-1)` *mesma coisa se for o primeiro dia do mes*
 - Mes que vem: `DateTime.Today.AddMonths(1)` *se o proximo mes tiver menos dias, vai pro ultimo dia do mes q vem*
 - Outras: `new DateTime(1987, 9, 2)` *vai até o milisegundo -> DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond)*

### Convertendo de string para DateTime

```DateTime date = DateTime.ParseExact("02/09/1987", "dd/MM/yyyy", CultureInfo.InvariantCulture);```    

Nesse caso "dd/MM/yyyy" é o formato, para mais formatos ver: [https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings)

O ```CultureInfo``` é necessário pq em outros países/culturas a conversão pode ser diferente, mas em geral ```InvariantCulture``` já é o suficiente.

### Verificando se é menor de 18 anos
```
if(birthday.AddYears(18) < DateTime.Today)
{
}
```