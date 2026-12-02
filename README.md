# eNotasGW C# Client

> **O eNotas Gateway agora é Nota Gateway.** A documentação está em [docs.notagateway.com.br](https://docs.notagateway.com.br).
>
> Exemplos atualizados de uso da API (curl, Node.js, Python, PHP e .NET) estão em [NotaGateway/notagateway-exemplos-api](https://github.com/NotaGateway/notagateway-exemplos-api).

**Configuração da API KEY**
```C#
Config.Configure("sua-APIKey-aqui");
```
**Emissão de Nota Fiscal**

```C#
var nfe = new NFe()
{
    idExterno = null, //opcional - "id de mapeamento com seu sistema"
    ambienteEmissao = NFe.AmbienteEmissao.Homologacao,
    cliente = new Cliente()
    {
        nome = "Cliente teste",
        email = "cliente@email.com.br",
        cpfCnpj = "11111111111",
        endereco = new eNotasGW.Client.Lib.Models.NFe.Endereco()
        {
            logradouro = "Rua Alagoas",
            numero = "999",
            complemento = "Centro",
            bairro = "Savassi",
            cep = "85100000",
            uf = "MG",
            cidade = "Belo Horizonte"
        }
    },
    servico = new eNotasGW.Client.Lib.Models.NFe.Servico()
    {
        descricao = "Discriminação do Serviço prestado",
        valorPis = 0,
        valorCofins = 0,
        valorCsll = 0,
        valorInss = 0,
        valorIr = 0
    },
    valorTotal = 10
};
```                      
