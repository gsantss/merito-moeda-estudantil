# Manifesto — LAB05S01 | Funcionalidades avançadas e padrões de projeto

**Data:** dezembro de 2026. **Disciplina:** Laboratório de Desenvolvimento de Software, PUC Minas. **Projeto:** Sistema de Moeda Estudantil (Mérito+), Release 3.

## Conformidade com o item 3.1 do enunciado

- [x] **Seleção de duas funcionalidades:**
  - 2.3, Controle do ciclo de vida dos resgates;
  - 2.6, Histórico e reversão de operações.
- [x] **Problemas de projeto, responsabilidades, padrões e justificativa:** para cada funcionalidade, o padrão GoF (**State** e **Command**) e os princípios GRASP que distribuem as responsabilidades. Os padrões usados na 2.3 são Polimorfismo, Especialista, Controlador e Variações Protegidas. Os usados na 2.6 são Fabricação Pura, Indireção, Criador, Controlador e Baixo Acoplamento.
- [x] **Integração com a arquitetura existente:** tabela por camada do MVC (modelos, serviços, rotas, tarefas e interface), com a migração dos dados atuais e os pontos em que o código do LAB04 passa a delegar aos padrões.
- [x] **Diagrama de Estados de um objeto relevante de cada funcionalidade:** `Resgate` (5 estados) e `Operacao` (5 estados), com eventos, condições de guarda e ações.
- [x] **Diagrama de Visão Geral de cada funcionalidade:** atividades, decisões, raias com a responsabilidade de cada participante, fluxos alternativos e referências aos diagramas de sequência do LAB04S01.
- [x] **Complemento:** diagramas de classes de projeto que mostram cada padrão aplicado sobre as classes existentes.

## Principais artefatos para a avaliação

| Caminho | Conteúdo |
|---|---|
| `docs/LAB05S01_PADROES_DE_PROJETO.md` | Documento da sprint: escolha das funcionalidades, problemas, responsabilidades, padrões, integração e plano de implementação |
| `docs/LAB05S01_Padroes_de_Projeto.pdf` | O mesmo documento em PDF, com os diagramas |
| `docs/diagramas/lab05/estados_resgate.puml` e `.png` | Diagrama de Estados do resgate (2.3) |
| `docs/diagramas/lab05/visao_geral_resgate.puml` e `.png` | Diagrama de Visão Geral do resgate (2.3) |
| `docs/diagramas/lab05/estados_operacao.puml` e `.png` | Diagrama de Estados da operação de moedas (2.6) |
| `docs/diagramas/lab05/visao_geral_operacoes.puml` e `.png` | Diagrama de Visão Geral do histórico e do estorno (2.6) |
| `docs/diagramas/lab05/classes_*.puml` e `.png` | Diagramas de classes de projeto (State e Command) |

## Premissas e limitações declaradas

- O Lab05S01 é uma entrega de projeto: o código do LAB04S02 não foi alterado nesta sprint. A implementação segue o plano da seção 6 do documento.
- Duas regras de negócio ficam para confirmar com a professora:
  - na expiração do cupom, as moedas não são devolvidas;
  - a distribuição de moedas pode ser agendada, o que dá sentido ao cancelamento de operações ainda não efetivadas.
- O enunciado pede padrões GoF na seção 2 e GRASP na seção 3.1. Por isso o documento apresenta os dois.

**Histórico:** o manifesto anterior está em `referencias/LAB04S02_historico/`, e os mais antigos em `referencias/LAB04S01_historico/` e `referencias/LAB03S03_historico/`.
