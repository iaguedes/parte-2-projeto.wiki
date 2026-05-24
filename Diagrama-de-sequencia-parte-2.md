```mermaid
@startuml
actor Assinante
boundary TelaAssinatura
control AssinaturaController
entity AssinanteEntity
entity Plano
entity Produto
entity Endereco
entity Pagamento
entity Assinatura
database ArquivoTXT
participant "Operadora de Cartão" as Operadora

Assinante -> TelaAssinatura: iniciar assinatura
TelaAssinatura -> AssinaturaController: validarCelular(celular)
AssinaturaController -> AssinanteEntity: validarCelular(celular)

TelaAssinatura -> AssinaturaController: selecionarPlano(plano)
AssinaturaController -> Plano: criar plano

TelaAssinatura -> AssinaturaController: escolherProdutos(produtos)
AssinaturaController -> Produto: adicionar produtos

TelaAssinatura -> AssinaturaController: informarEndereco(dados)
AssinaturaController -> Endereco: criar endereço

TelaAssinatura -> AssinaturaController: realizarPagamento(dadosCartao)
AssinaturaController -> Pagamento: criar pagamento
Pagamento -> Operadora: autorizar pagamento
Operadora --> Pagamento: pagamento aprovado

AssinaturaController -> Assinatura: confirmar assinatura
AssinaturaController -> ArquivoTXT: salvar assinatura
AssinaturaController --> TelaAssinatura: assinatura confirmada
TelaAssinatura --> Assinante: exibir confirmação
@enduml
```