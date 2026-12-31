# Parte Teórica — Análise e Discussão (CoordenaAI)

## 1. Problema escolhido, público e solução proposta
* Problema: Secretarias e coordenações acadêmicas gastam tempo classificando manualmente solicitações enviadas por alunos, gerando filas sem priorização clara.
* Público: Alunos (abertura de solicitações) e equipe de secretaria/coordenação acadêmica (triagem, acompanhamento e validação).
* Solução: Aplicação web low-code em OutSystems 11 que centraliza o envio de pedidos, gera protocolo automático (SOL-...) e executa triagem inicial com resumo e resposta sugerida.

## 2. Arquitetura da aplicação (Interface, Core e Foundation)
* Foundation (CoordenaAI_Fnd): Entidades estáticas de domínio/apoio (Categoria, Prioridade e StatusSolicitacao).
* Core (CoordenaAI_CS): Entidade Solicitacao e lógica de negócio na Server Action CriarSolicitacaoInteligente (geração de protocolo, classificação e persistência).
* Interface (CoordenaAI_UI): Telas NovaSolicitacao e Solicitacoes (dashboard com ColumnChart e tabela alimentada por Aggregate com junção em Categoria.Label).

## 3. Modelagem das principais entidades e relacionamentos
* Solicitacao (entidade principal): armazena protocolo, dados do aluno, descrição, ResumoIA, RespostaSugerida, data de criação e chaves estrangeiras para Categoria, Prioridade e StatusSolicitacao.
* Relacionamentos: Solicitacao referencia Categoria (CategoriaId -> Id, exibindo Label na consulta do dashboard), Prioridade e StatusSolicitacao (entidades estáticas de referência).

## 4. Principais regras de negócio e workflows
* Criação e protocolo: Ao submeter NovaSolicitacao, o fluxo invoca CriarSolicitacaoInteligente no CoordenaAI_CS para gerar o protocolo e gravar o registro.
* Triagem e fila: Registros entram em estado de validação (AguardandoAprovacao) com texto orientativo para secretaria ou coordenação.
* Consulta do dashboard: O Aggregate une Solicitacao com Categoria para renderizar o gráfico e a tabela sem expor IDs numéricos.

## 5. Como IA ou automação foi incorporada à solução
* A automação ocorre em CriarSolicitacaoInteligente via normalização de texto (ToLower) e busca de termos (Index), atualmente destacando solicitações com "nota" como RevisaoNota (com resumo e resposta priorizados) e mantendo o restante no fluxo padrão (Declaracao).
* Limitação assumida: Não há chamada a LLM externa em produção nesta versão; expansão para novas categorias (ex.: financeiro e TI) e integração semântica ficam registradas como evolução futura.

## 6. Decisões relacionadas à acessibilidade, dados e uso responsável da tecnologia
* Dados: Uso de massa de testes fictícia/anonimizada (Lucas Teste, Mateus Teste, Jeovana teste) durante validação.
* Acesso e testes: Liberação de acesso Anonymous foi adotada exclusivamente para viabilizar testes e demonstração do fluxo; em ambiente produtivo, exige autenticação e controle de perfil (aluno vs. coordenação).
* Uso responsável e supervisão humana: A triagem automática gera apenas sugestão de categoria, resumo e resposta, mantendo revisão humana (AguardandoAprovacao) para evitar decisões automatizadas indevidas em pedidos sensíveis como revisão de nota.
