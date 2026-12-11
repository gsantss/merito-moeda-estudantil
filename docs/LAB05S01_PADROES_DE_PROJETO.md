# LAB05S01 — Funcionalidades avançadas e padrões de projeto

> **Enunciado (3.1 Lab05S01):** selecionar duas funcionalidades entre as opções da Release 3, identificar os problemas de projeto envolvidos e definir e justificar os padrões que serão usados em cada uma. Para cada funcionalidade, apresentar:
>
> - o problema;
> - as responsabilidades;
> - a justificativa do padrão;
> - a integração com a arquitetura existente;
> - um Diagrama de Estados de um objeto relevante;
> - um Diagrama de Visão Geral do fluxo de execução.

**Projeto:** Sistema de Moeda Estudantil (Mérito+), Release 3. **Base:** versão publicada no LAB04S02 (branch `main`, commit `ef115cc`).

## Sumário

1. Funcionalidades escolhidas e por quê
2. Funcionalidade 2.3: Controle do ciclo de vida dos resgates (State)
3. Funcionalidade 2.6: Histórico e reversão de operações (Command)
4. Como as duas funcionalidades se integram
5. Diagramas entregues
6. Plano para a implementação

---

## 1. Funcionalidades escolhidas e por quê

| Opção do enunciado | Escolha | Motivo |
|---|---|---|
| **2.3 Controle do ciclo de vida dos resgates** | **Sim** | Hoje o resgate só tem dois estados implícitos: o cupom tem ou não tem `utilizado_em`. Não há cancelamento nem expiração, e a regra "um cupom usado não pode ser usado de novo" é um `UPDATE ... WHERE utilizado_em IS NULL` em `validar_cupom`. Cada novo estado aumentaria as condições espalhadas pelo serviço. |
| **2.6 Histórico e reversão de operações** | **Sim** | O extrato (`TransacaoMoedas`) já é um livro-razão imutável, mas `distribuir()` e `resgatar()` executam direto, sem registro do pedido e sem estorno. O cancelamento de resgate (2.3) precisa justamente de uma operação compensatória: as duas funcionalidades se apoiam. |
| 2.1 Configurações centralizadas | Próxima | O valor de 1.000 moedas está fixo em `creditos_semestre`, e a 2.3 introduz o prazo de validade do cupom. As duas regras dependem de uma configuração única. Proposta para a terceira funcionalidade da release (Singleton). |
| 2.2, 2.4, 2.5 | Não nesta sprint | Exigem antes um modelo de categorias e de tipos de benefício que a `Vantagem` ainda não tem. |

**Padrões GoF e GRASP.** A seção 2 do enunciado pede um padrão **GoF** por funcionalidade, e a seção 3.1 fala em padrões **GRASP**. Por isso apresentamos os dois: o padrão GoF que estrutura a solução e os princípios GRASP que justificam como as responsabilidades foram distribuídas.

| Funcionalidade | Padrão GoF | Princípios GRASP |
|---|---|---|
| 2.3 Ciclo de vida do resgate | **State** | Polimorfismo, Especialista na Informação, Controlador, Variações Protegidas |
| 2.6 Histórico e reversão | **Command** | Fabricação Pura, Indireção, Criador, Controlador, Baixo Acoplamento |

---

## 2. Funcionalidade 2.3: Controle do ciclo de vida dos resgates

### 2.1 Situação atual no código

`app/services/financeiro.py`:

- `resgatar()` debita o custo, grava `TransacaoMoedas` (tipo `resgate`), `Resgate` e `Cupom`, e enfileira dois e-mails, tudo numa única transação de banco (SD09);
- `validar_cupom(..., consumir=True)` marca `Cupom.utilizado_em` com um `UPDATE` condicional.

O estado do resgate não existe como conceito: é deduzido de `utilizado_em IS NULL`. Não há como cancelar um resgate, nem prazo de validade, nem rastrear por que um cupom deixou de valer.

### 2.2 Problema de projeto

A funcionalidade exige cinco estados (Solicitado, Aguardando utilização, Confirmado, Cancelado e Expirado) e regras de transição. Por exemplo, um resgate confirmado não volta a ser solicitado, e um expirado não pode ser confirmado.

Sem um padrão, cada operação do serviço (confirmar, cancelar, expirar) teria um `if/elif` sobre `resgate.situacao`, e cada novo estado obrigaria a revisar todos esses blocos. É exatamente o desafio do enunciado: *"organizar os comportamentos e as regras de transição sem concentrar diversas condições em estruturas condicionais extensas"*.

### 2.3 Responsabilidades envolvidas

| Responsabilidade | Quem assume | Princípio |
|---|---|---|
| Receber o evento HTTP (resgatar, cancelar, utilizar cupom) e checar sessão, CSRF e perfil | Rotas em `app/routers/financeiro.py` (existentes, mais `POST /api/resgates/{id}/cancelar`) | Controlador (GRASP): continua igual ao LAB04 |
| Coordenar o caso de uso: carregar o resgate, achar o estado atual, delegar o evento, fazer commit ou rollback | **`CicloResgate`** (novo, `app/services/resgates.py`) | Controlador de caso de uso (GRASP) |
| Decidir se um evento é aceito no estado atual e para qual estado vai | **Classes de estado** (`Solicitado`, `AguardandoUtilizacao`, `Confirmado`, `Cancelado`, `Expirado`) | Polimorfismo (GRASP) + **State** (GoF) |
| Saber a situação, o custo aplicado e o prazo do cupom | `Resgate` (coluna `situacao`) e `Cupom` (coluna `expira_em`) | Especialista na Informação (GRASP) |
| Debitar e devolver moedas | `financeiro._debitar` e `_creditar` (existentes) e, para a devolução, a operação de estorno da funcionalidade 2.6 | Reutilização, Baixo Acoplamento |
| Detectar cupons vencidos | `tarefas.executar_periodicamente` (existente), que chama `CicloResgate.expirar_vencidos()` | Indireção: o tempo é um ator, como no UC05 |
| Avisar aluno e empresa | Fila `Notificacao` (existente, SD10) | Fabricação Pura (já usada no LAB04S01) |

### 2.4 Padrão escolhido e justificativa

**State (GoF).** O objeto `Resgate` (contexto) muda de comportamento conforme o seu estado. Cada estado é uma classe que implementa os eventos `emitir_cupom`, `confirmar`, `cancelar` e `expirar`. A classe base `EstadoResgate` recusa todos os eventos por padrão, lançando `TransicaoInvalida` (HTTP 409), e cada estado concreto sobrescreve só os eventos que aceita:

| Estado | Eventos aceitos | Destino |
|---|---|---|
| Solicitado | `emitir_cupom`, `cancelar` (falha na emissão) | Aguardando utilização, Cancelado |
| Aguardando utilização | `confirmar`, `cancelar`, `expirar` | Confirmado, Cancelado, Expirado |
| Confirmado, Cancelado, Expirado | nenhum (estados finais) | — |

Esboço da estrutura (Python, a implementar):

```python
class EstadoResgate:
    nome = ''
    def emitir_cupom(self, ctx, resgate):         self._recusar('emitir_cupom')
    def confirmar(self, ctx, resgate, empresa):    self._recusar('confirmar')
    def cancelar(self, ctx, resgate, solicitante): self._recusar('cancelar')
    def expirar(self, ctx, resgate, agora):        self._recusar('expirar')
    def _recusar(self, evento):
        raise TransicaoInvalida(self.nome, evento)

class AguardandoUtilizacao(EstadoResgate):
    nome = 'aguardando_utilizacao'
    def confirmar(self, ctx, resgate, empresa):
        ctx.exigir_dono_da_vantagem(resgate, empresa)
        if ctx.agora() > resgate.cupom.expira_em:
            raise TransicaoInvalida(self.nome, 'confirmar (prazo vencido)')
        resgate.cupom.utilizado_em = ctx.agora()
        ctx.mudar_para(resgate, CONFIRMADO)
    def cancelar(self, ctx, resgate, solicitante):
        ctx.estornar_custo(resgate, solicitante)   # Command de estorno (seção 3)
        ctx.mudar_para(resgate, CANCELADO)
    def expirar(self, ctx, resgate, agora):
        ctx.mudar_para(resgate, EXPIRADO)
```

**Por que State e não alternativas:**

- *`if/elif` no serviço*: é o problema que o enunciado quer evitar. Cada evento repetiria as mesmas condições de situação.
- *Tabela de transições (dicionário estado → evento → estado)*: resolve quais transições são válidas, mas não onde ficam as **ações** de cada transição (estornar, notificar, gravar `utilizado_em`). Essas ações acabariam de novo num serviço com condicionais.
- *State*: a regra ("aceita ou não") e a ação ficam juntas na classe do estado. Um novo estado (por exemplo, "Em análise" para vantagens de alto valor) é uma classe nova, e `CicloResgate` não muda. Esse é o princípio **Variações Protegidas** (GRASP): o ponto de variação (o conjunto de estados) fica atrás da interface `EstadoResgate`.

**Justificativa GRASP:**

- **Polimorfismo:** a escolha do comportamento pelo tipo do estado substitui as condicionais.
- **Especialista na Informação:** quem conhece a situação e o prazo é o `Resgate` e o seu `Cupom`, então a transição é decidida pelo estado do próprio resgate, não pela rota.
- **Controlador:** `CicloResgate` é o único ponto de entrada dos eventos de sistema do caso de uso, e as rotas continuam finas.

### 2.5 Integração com a arquitetura existente

| Camada (MVC do LAB04) | Mudança proposta |
|---|---|
| Model: `app/models.py` | `Resgate.situacao` (texto com `CheckConstraint` dos cinco valores, padrão `aguardando_utilizacao`) e `Cupom.expira_em`. **Migração:** resgates com `utilizado_em` preenchido passam a `confirmado`, e os demais a `aguardando_utilizacao` com `expira_em = emitido_em + prazo`. |
| Model: serviços | Novo `app/services/resgates.py` (`CicloResgate` + estados). `financeiro.resgatar()` passa a delegar a `CicloResgate.solicitar()`, e `validar_cupom(consumir=True)` passa a delegar a `CicloResgate.confirmar()`. A conferência sem consumo continua igual. |
| Controller: `app/routers/financeiro.py` | Nova rota `POST /api/resgates/{id}/cancelar` (perfil aluno ou empresa, com CSRF). `GET /api/cupons` passa a devolver a `situacao`. |
| Tarefas: `app/tarefas.py` | No mesmo laço do crédito semestral e da fila de e-mails, passa a chamar `CicloResgate.expirar_vencidos()`. |
| View: `frontend/` | O painel do aluno mostra a situação de cada cupom e o botão "Cancelar" enquanto ele estiver aguardando utilização. |
| Configuração | O prazo de validade começa como uma constante em `app/config.py` (`PRAZO_VALIDADE_CUPOM_DIAS`, padrão de 30 dias) e passa para o componente de configurações quando a funcionalidade 2.1 for implementada. |

**Regra de negócio a confirmar com a professora:** na expiração, as moedas **não** são devolvidas, porque o aluno teve o prazo inteiro para usar o cupom. No cancelamento antes do uso, elas são devolvidas. Essa regra fica isolada em `AguardandoUtilizacao.expirar()` e pode mudar sem afetar o resto.

### 2.6 Diagramas

**Diagrama de Estados do resgate** (fonte: [`estados_resgate.puml`](diagramas/lab05/estados_resgate.puml)). Mostra os cinco estados, os eventos, as condições de guarda (`[empresa dona e agora <= expira_em]`, `[agora > expira_em]`) e as ações de entrada de cada estado.

![Diagrama de Estados do resgate](diagramas/lab05/estados_resgate.png)

**Diagrama de Visão Geral do resgate** (fonte: [`visao_geral_resgate.puml`](diagramas/lab05/visao_geral_resgate.puml)). Usa raias para Aluno, API, Serviço de resgates, Tarefas do servidor e Empresa parceira. Mostra as decisões (vantagem ativa, saldo, emissão do cupom, prazo), os fluxos alternativos (404, 409, falha na emissão) e os três desfechos possíveis (confirmar, cancelar, expirar), com `ref` para SD08, SD09 e SD10.

![Diagrama de Visão Geral do resgate](diagramas/lab05/visao_geral_resgate.png)

**Diagrama de Classes de projeto** (fonte: [`classes_state_resgate.puml`](diagramas/lab05/classes_state_resgate.puml)). Mostra onde o State entra nas camadas existentes.

![Diagrama de Classes: State no resgate](diagramas/lab05/classes_state_resgate.png)

---

## 3. Funcionalidade 2.6: Histórico e reversão de operações

### 3.1 Situação atual no código

O que já existe e é preservado:

- `TransacaoMoedas` registra cada movimento, com origem, destino, quantidade, tipo, motivo e data;
- não há `UPDATE` nem `DELETE` em transações;
- o crédito semestral é idempotente (`CreditoSemestral`, único por professor e semestre).

O que falta:

- **o pedido não é registrado:** só a transação resultante. Se `distribuir()` falha por saldo insuficiente, nada fica no histórico;
- **não há representação da operação independente de quem a pede:** a rota chama `financeiro.distribuir(...)` direto, e a tarefa periódica chama `creditos_semestre(...)` direto;
- **não há cancelamento** de operação não efetivada **nem estorno**.

### 3.2 Problema de projeto

O desafio do enunciado é *"encapsular as operações de negócio de maneira que possam ser registradas, executadas e administradas independentemente de quem as solicita"*. São três exigências:

1. **Registrar** cada operação como um objeto, com parâmetros, solicitante e situação, antes e depois da execução.
2. **Desacoplar** quem pede de quem executa: hoje rota, tarefa e (no futuro) administrador chamam funções diferentes do serviço, cada uma com a sua lógica de commit e rollback.
3. **Reverter** sem apagar: o estorno precisa conhecer a operação original para gerar o movimento inverso e manter o vínculo entre as duas.

### 3.3 Responsabilidades envolvidas

| Responsabilidade | Quem assume | Princípio |
|---|---|---|
| Pedir uma operação | Rotas (`/api/distribuicoes`, `/api/resgates`, novas `/api/operacoes/...`) e `tarefas.py` | Cliente do Command; Controlador (GRASP) nas rotas |
| Representar a operação com tudo o que é preciso para executá-la e revertê-la | **Comandos concretos:** `OperacaoDistribuicao`, `OperacaoResgate`, `OperacaoCreditoSemestral` e `OperacaoEstorno` | **Command** (GoF), Especialista na Informação |
| Registrar, executar, cancelar, estornar e consultar o histórico | **`ExecutorOperacoes`** (novo, `app/services/operacoes.py`) | Invoker do Command; Fabricação Pura e Indireção (GRASP) |
| Movimentar saldo com garantia de saldo suficiente | `financeiro._debitar` e `_creditar` (existentes) | Receiver do Command; Reutilização |
| Persistir o histórico | Nova tabela `operacoes` (`RegistroOperacao`) e nova coluna `TransacaoMoedas.transacao_estornada_id` | Especialista na Informação |
| Criar o estorno de uma operação | A própria operação original (`criar_estorno()`), que tem origem, destino e quantidade | **Criador** (GRASP) |
| Autorizar o estorno | Novo perfil `administrador`, checado na rota com `exigir_perfil` | Controlador e segurança existentes (HU16) |

### 3.4 Padrão escolhido e justificativa

**Command (GoF).** Cada operação de negócio vira um objeto com uma interface comum:

```python
class Operacao(Protocol):
    tipo: str
    def parametros(self) -> dict: ...                 # gravado no histórico (JSON)
    def executar(self, db) -> TransacaoMoedas: ...    # usa _debitar / _creditar
    def pode_estornar(self, db) -> bool: ...
    def criar_estorno(self, motivo: str) -> 'Operacao': ...

class OperacaoDistribuicao:
    tipo = 'distribuicao'
    def pode_estornar(self, db):
        # o aluno precisa ainda ter as moedas para devolver
        return saldo(db, self.aluno_id) >= self.quantidade
    def criar_estorno(self, motivo):
        return OperacaoEstorno(original=self, origem=self.aluno_id,
                               destino=self.professor_id, quantidade=self.quantidade,
                               motivo=motivo)

class OperacaoEstorno:
    tipo = 'estorno'
    def pode_estornar(self, db):
        return False                                  # estorno de estorno não é permitido
```

O `ExecutorOperacoes` (invoker) é o único que:

- grava o `RegistroOperacao` (situação **Pendente**);
- chama `executar()` dentro de uma transação de banco;
- marca o registro como **Executada** (com `transacao_id`) ou **Falhou** (com o motivo);
- no estorno, chama `pode_estornar()` e `criar_estorno()`, executa o estorno como uma nova operação e marca a original como **Estornada**.

Quem pede não sabe nada disso: a rota de distribuição só faz `executor.executar(OperacaoDistribuicao(...), solicitante=u)`.

**Regras de estorno por tipo de comando** (ficam no `pode_estornar()` de cada classe, sem condicionais no executor):

| Comando | Pode estornar quando | Movimento inverso |
|---|---|---|
| `OperacaoDistribuicao` | o aluno ainda tem saldo ≥ quantidade | aluno → professor |
| `OperacaoResgate` | o resgate não foi confirmado nem expirou (funcionalidade 2.3) | crédito do custo ao aluno; o resgate vai para Cancelado |
| `OperacaoCreditoSemestral` | o professor ainda tem saldo ≥ 1.000 | débito do crédito; libera o registro `CreditoSemestral` do semestre |
| `OperacaoEstorno` | nunca | — |

**Por que Command e não alternativas:**

- *Registrar só a `TransacaoMoedas`* (como hoje): não guarda operações que falharam nem as pendentes, e não tem lugar para a regra de reversão de cada tipo.
- *Um serviço `estornar(transacao_id)` com `if tipo == ...`*: concentra as regras de reversão de todos os tipos numa função e repete o problema que a funcionalidade 2.3 resolve com State.
- *Command*: cada operação carrega os seus dados e sabe se executar e se reverter. O executor trata todas do mesmo jeito (registrar, executar, cancelar, estornar). Um novo tipo de operação (por exemplo, transferência entre alunos) é uma classe nova.

**Justificativa GRASP:**

- **Fabricação Pura:** `ExecutorOperacoes` e as classes `Operacao*` não são conceitos do enunciado. São criados para concentrar o registro e o controle das operações com alta coesão.
- **Indireção e Baixo Acoplamento:** rotas e tarefas deixam de depender das funções internas do serviço financeiro e passam a depender da interface `Operacao` e do executor.
- **Criador:** a operação original cria o seu estorno, porque tem os dados de inicialização (origem, destino, quantidade).
- **Variações Protegidas:** novos tipos de operação não mudam o executor nem as rotas de histórico.

### 3.5 Integração com a arquitetura existente

| Camada | Mudança proposta |
|---|---|
| Model: `app/models.py` | Nova tabela `operacoes`: `id`, `tipo`, `situacao`, `solicitante_id`, `parametros` (JSON), `transacao_id`, `operacao_original_id`, `criada_em`, `executada_em`, `motivo_cancelamento`, `motivo_falha`. Em `TransacaoMoedas`: `tipo` aceita `'estorno'` (o `CheckConstraint` muda) e ganha `transacao_estornada_id` (FK para a própria tabela). Em `Usuario.perfil`: novo valor `administrador`, pré-cadastrado como o professor. |
| Model: serviços | Novo `app/services/operacoes.py`. `distribuir`, `resgatar` e `creditos_semestre` viram o corpo de `executar()` dos comandos, e as funções atuais passam a delegar ao executor, mantendo as assinaturas usadas pelos testes do LAB03 e do LAB04. |
| Controller | Novo `app/routers/operacoes.py`: `GET /api/operacoes` (cada usuário vê as próprias; o administrador vê todas), `POST /api/operacoes/{id}/cancelar` e `POST /api/operacoes/{id}/estornar` (só administrador). As rotas atuais continuam com o mesmo contrato. |
| Extrato | `financeiro.extrato()` passa a mostrar os estornos com a referência à movimentação original, e o saldo continua sendo o da carteira. |
| Testes | Os testes existentes (`test_api.py`, `test_sprint03.py`, `test_lab04s01.py`) servem de regressão: as rotas não mudam. Os novos testes cobrem cada transição do diagrama de estados. |

**Regra de negócio a confirmar com a professora:** "operações ainda não efetivadas" são as que ficam **Pendentes**. Com a execução imediata usada hoje, uma operação fica pendente só entre o registro e a execução. Para o cancelamento ter uso real, propomos a **efetivação agendada** da distribuição: o professor programa o envio para uma data, e a tarefa periódica executa as pendentes vencidas. Até a data, ele pode cancelar.

### 3.6 Diagramas

**Diagrama de Estados da operação** (fonte: [`estados_operacao.puml`](diagramas/lab05/estados_operacao.puml)). Mostra Pendente, Executada, Falhou, Cancelada e Estornada, com os eventos `executar`, `cancelar` e `estornar`, as condições (regras atendidas, operação não efetivada, comando permite estorno) e as ações (rollback, nova transação compensatória).

![Diagrama de Estados da operação](diagramas/lab05/estados_operacao.png)

**Diagrama de Visão Geral das operações** (fonte: [`visao_geral_operacoes.puml`](diagramas/lab05/visao_geral_operacoes.puml)). Usa raias para Solicitante, API, Executor, Serviço financeiro, Administrador e Tarefas. Mostra as decisões (cancelamento antes da efetivação, regras, estorno permitido), os fluxos alternativos (cancelamento, falha, estorno recusado) e o vínculo entre a operação original e o estorno, com `ref` para SD04, SD05, SD09 e SD10.

![Diagrama de Visão Geral das operações](diagramas/lab05/visao_geral_operacoes.png)

**Diagrama de Classes de projeto** (fonte: [`classes_command_operacoes.puml`](diagramas/lab05/classes_command_operacoes.puml)). Mostra os papéis do Command (Client, Invoker, Command, Receiver) sobre as classes existentes.

![Diagrama de Classes: Command nas operações](diagramas/lab05/classes_command_operacoes.png)

---

## 4. Como as duas funcionalidades se integram

O cancelamento de um resgate (2.3) **não devolve as moedas por conta própria**. O estado `AguardandoUtilizacao.cancelar()` pede ao `ExecutorOperacoes` o estorno da `OperacaoResgate` original (2.6). Assim:

- existe um único caminho para devolver moedas, com o histórico e o vínculo entre a original e o estorno;
- a regra "resgate confirmado não pode ser estornado" é a mesma nos dois lados: `OperacaoResgate.pode_estornar()` consulta o estado do resgate;
- o extrato do aluno mostra o resgate e o estorno como duas movimentações ligadas.

```
Aluno cancela → CicloResgate → AguardandoUtilizacao.cancelar()
                                    └→ ExecutorOperacoes.estornar(OperacaoResgate)
                                          └→ OperacaoEstorno.executar() → TransacaoMoedas('estorno')
                              ← resgate: Cancelado · operação: Estornada
```

---

## 5. Diagramas entregues

Todos estão em `docs/diagramas/lab05/`: o fonte em PlantUML (`.puml`, como os diagramas anteriores, com o estilo comum `_estilo.iuml`) e a imagem em PNG.

| Diagrama | Tipo (UML) | Funcionalidade |
|---|---|---|
| `estados_resgate` (`.puml` e `.png`) | Diagrama de Estados (máquina de estados) | 2.3 |
| `visao_geral_resgate` (`.puml` e `.png`) | Diagrama de Visão Geral (atividades com raias e `ref` para os SDs) | 2.3 |
| `classes_state_resgate` (`.puml` e `.png`) | Diagrama de Classes de projeto | 2.3 |
| `estados_operacao` (`.puml` e `.png`) | Diagrama de Estados (máquina de estados) | 2.6 |
| `visao_geral_operacoes` (`.puml` e `.png`) | Diagrama de Visão Geral (atividades com raias e `ref` para os SDs) | 2.6 |
| `classes_command_operacoes` (`.puml` e `.png`) | Diagrama de Classes de projeto | 2.6 |

Para gerar as imagens de novo (Java e PlantUML):

```bash
cd docs/diagramas/lab05
java -jar plantuml.jar -charset UTF-8 -tpng *.puml
```

---

## 6. Plano para a implementação

| Etapa | Conteúdo | Verificação |
|---|---|---|
| 1 | Migração: `resgates.situacao`, `cupons.expira_em`, tabela `operacoes`, `transacoes_moedas.transacao_estornada_id`, perfil `administrador` | Testes de esquema no SQLite e no PostgreSQL, como no LAB04S02 |
| 2 | `ExecutorOperacoes` e os comandos; `distribuir`, `resgatar` e `creditos_semestre` passam a delegar a eles | Os 61 testes atuais continuam passando; novos testes de execução, falha, cancelamento e estorno |
| 3 | `CicloResgate` e os estados; rota de cancelamento; expiração em `tarefas.py` | Um teste por transição de `estados_resgate.puml`, incluindo as transições recusadas (409) |
| 4 | Interface: situação do cupom, botão Cancelar e histórico de operações | Teste de alinhamento interface × API (`test_implantacao.py`) |
| 5 | Terceira funcionalidade (2.1, Singleton): prazo do cupom e crédito semestral lidos do componente de configurações | Teste de instância única e de atualização restrita ao administrador |
