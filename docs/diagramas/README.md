# Diagramas

Todas as versões dos modelos ficam no repositório, como pede o enunciado. Fontes editáveis (`.puml`, `.dot`, `.mmd`) e exportações (`.png`, `.svg`, `.pdf`).

| Diagrama | Arquivos | Versão |
| --- | --- | --- |
| **Estados (UML): resgate e operação** | `lab05/estados_resgate.puml` · `.png` · `lab05/estados_operacao.puml` · `.png` | **LAB05S01**: ciclo de vida do resgate (2.3, State) e da operação de moedas (2.6, Command) |
| **Visão geral (UML): resgate e operações** | `lab05/visao_geral_resgate.puml` · `.png` · `lab05/visao_geral_operacoes.puml` · `.png` | **LAB05S01**: atividades com raias e `ref` para os diagramas de sequência |
| **Classes de projeto (UML): State e Command** | `lab05/classes_state_resgate.puml` · `.png` · `lab05/classes_command_operacoes.puml` · `.png` | **LAB05S01**: padrões aplicados sobre as classes existentes |
| **Implantação (UML)** | `implantacao.puml` · `.png` · `.svg` · `.pdf` | **LAB04S02**: Vercel (interface), Render (API e PostgreSQL), GitHub e SMTP |
| **Arquitetura MVC na nuvem** | `arquitetura_lab04.dot` · `.png` · `.svg` · `.pdf` | **LAB04S02**: interface em `frontend/` e proxy `/api` |
| **Sequência (10 diagramas, um por caso de uso)** | `sequencia/sd01…sd10_*.puml` · `.png` · `.svg` | **LAB04S01** |
| **Visão geral de interação** | `visao_geral_interacao.puml` · `.png` · `.svg` · `.pdf` | **LAB04S01** |
| Arquitetura MVC final | `arquitetura_final.dot` · `.png` · `.svg` · `.pdf` | LAB03S03 (interface com templates Jinja2) |
| Fluxo das transações | `fluxo_transacoes.dot` · `.png` · `.svg` · `.pdf` | LAB03S03 |
| Modelo ER | `modelo_er.puml` · `.mmd` · `.dot` · `.png` · `.svg` · `.pdf` | LAB03S02 (continua válido: as mesmas 12 tabelas no SQLite e no PostgreSQL) |
| Arquitetura MVC inicial | `arquitetura_mvc.puml` | LAB03S02 |

Os diagramas de sequência são verificados contra o código por `tests/test_diagramas_interacao.py` (veja `docs/LAB04S01_DIAGRAMAS_INTERACAO.md`).

O código SQLAlchemy em `app/models.py` é a fonte de verdade da estrutura física; `docs/esquema_sqlite.sql` e `docs/esquema_postgresql.sql` contêm o DDL gerado a partir desse código para cada banco.
