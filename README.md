# CoordenaAI — Triagem Inteligente de Solicitações Acadêmicas

Aplicação web low-code desenvolvida em **OutSystems 11** para automatizar o recebimento, a geração de protocolo e a triagem inicial de solicitações acadêmicas.

## 🎯 Problema e Solução
Em vez de a secretaria e a coordenação classificarem manualmente cada pedido de aluno, o **CoordenaAI** recebe a solicitação, gera um protocolo único, analisa a descrição automaticamente e já preenche a categoria, o resumo da triagem e uma sugestão de resposta.

## 🏗️ Arquitetura Modular
O projeto segue a separação em camadas no OutSystems:
* **`CoordenaAI_Fnd` (Foundation):** Entidades estáticas de apoio (`Categoria`, `Prioridade` e `StatusSolicitacao`).
* **`CoordenaAI_CS` (Core Services):** Entidade `Solicitacao` e a Server Action **`CriarSolicitacaoInteligente`**, responsável por gerar o protocolo e executar a triagem automatizada.
* **`CoordenaAI_UI` (Interface):** Telas `NovaSolicitacao` (formulário de envio) e `Solicitacoes` (dashboard com gráfico `ColumnChart` e tabela consolidada com join em `Categoria.Label`).

## ⚙️ Como funciona a Triagem
Na Server Action `CriarSolicitacaoInteligente`, a descrição enviada é normalizada com `ToLower()` e avaliada com `Index()`:
* **`RevisaoNota`:** quando a descrição contém `"nota"`, o pedido é priorizado para a coordenação com resumo e resposta sugerida específicos.
* **`Declaracao` (padrão):** demais solicitações são encaminhadas para a fila padrão da secretaria.

## 🧪 Evidências de Teste
* `SOL-202612300054` (Lucas Teste) → `Declaracao`
* `SOL-202612300055` (Mateus Teste) → `Declaracao`
* `SOL-202612300138` (Jeovana teste) → `RevisaoNota` ("Quero pedir revisão da minha nota de matemática")

### Dashboard (`Solicitacoes`)
![Dashboard CoordenaAI](01-dashboard.png)

### Formulário (`NovaSolicitacao`)
![Formulário Nova Solicitação](02-formulario.png)

### Fluxo da IA (`CriarSolicitacaoInteligente`)
![Fluxo de Triagem](03-fluxo-ia.png)

### Arquitetura Modular
![Arquitetura OutSystems](04-arquitetura.png)

## 🚀 Próximos Passos
* Expandir as regras de classificação em `CriarSolicitacaoInteligente` para incluir **Financeiro** (`boleto`, `mensalidade`, `pagamento`) e **Suporte / TI** (`computador`, `laboratório`, `portal`).
* Adicionar fluxo de aprovação/alteração de status pela coordenação.
* Integrar a triagem com uma API de LLM (IA generativa) para análise semântica mais ampla.
