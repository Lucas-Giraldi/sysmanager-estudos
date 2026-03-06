## O que é?

é um componente responsável por gerenciar a vida dos objetos no heap, assim equilibrando throuput, latência e consumo de memória.

## Mudanças GC no .NET 10

- Melhorou suas coletas incrementais, o que reduz o pausas longas na aplicação.
- Manteve a aplicação mais responsiva em workloads (Apis, clouds etc).
- Melhorou o aproveitamento da memória heap, com menos necessidade de compactação pesada.
- O GC agora se adapta **dinamicamente** para saber quando rodar a coleta se baseando na pressão de memória do sistema.

### Exemplo prático

no cenário de APIs, é gerado diversos objetos (que são alocados na heap) para coleta de informações de outros serviços, como DTOs, serialização, conversões etc.

```csharp
class Pedido
{
public int Id { get; set; }
public decimal Valor { get; set; }
}

class PedidoDto
{
public int Id { get; set; }
public decimal Valor { get; set; }
}

class PedidoService
{
public List<PedidoDto> ListarPedidos()
{
var pedidos = BuscarPedidosDoBanco();

// criação de objetos temporários (DTOs)
return pedidos
.Select(p => new PedidoDto
{
Id = p.Id,
Valor = p.Valor
})
.ToList();
}

private List<Pedido> BuscarPedidosDoBanco()
{
return new List<Pedido>
{
new Pedido { Id = 1, Valor = 100 },
new Pedido { Id = 2, Valor = 200 },
new Pedido { Id = 3, Valor = 300 }
};
}
}````
```
nesse cenário acima os novos objetos tem uma expectativa de vida curta (ou seja, o GC logo após o uso desses objetos pode coletá-los). Esse tipo de padrão acontece muito em APIs modernas. As melhorias no .NET 10 ajudam justamente nesses casos, tornando o GC mais eficiente em cenários onde milhares de objetos são criados e descartados rapidamente.

### Resumo final

- Reduziu pausas do GC.
    
- melhorou o uso da memória.
    
- tornou o GC mais adaptável.
    
- melhorou a performance dele em sistemas distribuídos.
