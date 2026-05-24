```mermaid
sequenceDiagram
    actor Assinante
    participant Tela as TelaAssinatura
    participant Controller as AssinaturaController
    participant AssinanteEntity as Assinante
    participant Plano
    participant Produto
    participant Endereco
    participant Pagamento
    participant ArquivoTXT
    participant Operadora as Operadora de Cartão

    Assinante->>Tela: iniciar assinatura
    Tela->>Controller: validarCelular(celular)
    Controller->>AssinanteEntity: validarCelular(celular)

    Tela->>Controller: selecionarPlano(plano)
    Controller->>Plano: criar plano

    Tela->>Controller: escolherProdutos(produtos)
    Controller->>Produto: adicionar produtos

    Tela->>Controller: informarEndereco(dados)
    Controller->>Endereco: criar endereço

    Tela->>Controller: realizarPagamento(dadosCartao)
    Controller->>Pagamento: criar pagamento
    Pagamento->>Operadora: autorizar pagamento
    Operadora-->>Pagamento: pagamento aprovado

    Controller->>ArquivoTXT: salvar assinatura
    Controller-->>Tela: assinatura confirmada
    Tela-->>Assinante: exibir confirmação
```