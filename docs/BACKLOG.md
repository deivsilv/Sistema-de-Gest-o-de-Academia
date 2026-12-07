# Backlog do SteakUp

Este backlog relaciona as histórias de usuário aos requisitos funcionais RF-01 a RF-13 da especificação inicial do Sistema de Gerenciamento de Academia. As prioridades Alta e Média desses requisitos foram mantidas. Os itens de qualidade e as evoluções adicionais recebem prioridade de organização do MVP, sem representar uma aprovação anterior dos interessados.

## Critério de status

- **Implementado:** existe um fluxo correspondente no código atual, com interface e integração pertinentes. Esse status descreve implementação, não substitui o aceite completo em todas as contas, dispositivos e ambientes.
- **Parcialmente implementado:** há solução ou preparação no projeto, mas algum critério original, integração ou validação permanece pendente.
- **Não implementado:** o comportamento descrito ainda não possui implementação no projeto.

## Histórias do escopo funcional

| Requisito | História de usuário | Prioridade | Status | Evidência no projeto |
| --- | --- | --- | --- | --- |
| RF-01 | Como usuário, quero entrar e sair da minha conta para acessar a área correspondente ao meu perfil. | Alta | Implementado | [Entrada e painéis](../src/App.tsx), [integração de autenticação](../src/api.ts). |
| RF-02 | Como administrador, quero cadastrar, editar, listar e desativar alunos para manter seus cadastros atualizados. | Alta | Implementado | [Cadastros](../src/App.tsx), [operações administrativas de contas](../supabase/functions/admin-users/index.ts). |
| RF-03 | Como administrador, quero gerenciar personal trainers e seus CREFs para organizar os profissionais da academia. | Alta | Implementado | [Cadastros](../src/App.tsx), [operações administrativas de contas](../supabase/functions/admin-users/index.ts). |
| RF-04 | Como administrador, quero cadastrar, editar, listar e desativar planos para manter as opções de contratação. | Alta | Implementado | [Interface de planos](../src/App.tsx), [integração de dados](../src/api.ts). |
| RF-05 | Como administrador, quero vincular um plano ativo a um aluno para definir seu plano atual e preservar o vínculo anterior. | Alta | Implementado | [Seleção de plano](../src/App.tsx), [integração do vínculo](../src/api.ts). |
| RF-06 | Como administrador, quero registrar um recebimento com aluno, valor e data para manter o histórico financeiro. | Alta | Implementado | [Registro de recebimentos](../src/FinancePanel.tsx), [regras de registro](../supabase/comprovantes.sql). |
| RF-07 | Como administrador, quero listar e filtrar os pagamentos por aluno para consultar seus recebimentos. | Média | Implementado | [Relatórios financeiros](../src/AdminFinanceReports.tsx), [filtros](../src/financeReports.ts). |
| RF-08 | Como personal trainer, quero cadastrar um treino para um aluno ativo para disponibilizar sua rotina de exercícios. | Alta | Implementado | [Área do personal](../src/RoleAreas.tsx), [integração de treinos](../src/api.ts). |
| RF-09 | Como personal trainer, quero listar, editar e desativar treinos para manter as rotinas dos alunos atualizadas. | Média | Implementado | [Gerenciamento de treinos](../src/RoleAreas.tsx), [integração de treinos](../src/api.ts). |
| RF-10 | Como aluno, quero consultar meus treinos ativos quando estiver regularizado para acompanhar minha rotina. | Alta | Implementado | [Área do aluno](../src/RoleAreas.tsx), [condição de plano ativo](../supabase/exigir_plano_ativo.sql). |
| RF-11 | Como aluno, quero consultar meu plano, meus pagamentos e minha situação financeira para acompanhar minha matrícula. | Média | Implementado | [Meu plano](../src/RoleAreas.tsx), [área financeira](../src/FinancePanel.tsx). |
| RF-12 | Como aluno, quero que minha situação seja calculada pelos pagamentos recentes para que o acesso ao treino siga as regras da academia. | Alta | Implementado | [Regra de pagamento recente](../src/academy.ts), [situação financeira](../src/financialStatus.ts), [regras de acesso](../supabase/exigir_plano_ativo.sql). |
| RF-13 | Como administrador, quero consultar os alunos ativos sem pagamento recente e a data do último recebimento para acompanhar pendências. | Média | Implementado | [Relatório de pendências](../src/AdminFinanceReports.tsx), [seleção de alunos](../src/financeReports.ts). |

## Qualidade e validações do escopo original

| Item | Resultado esperado | Prioridade no MVP | Status | Situação atual |
| --- | --- | --- | --- | --- |
| RNF-01 | Como usuário, quero que minha senha seja protegida durante a autenticação. | Alta | Implementado | A aplicação utiliza o Supabase Auth, cujo armazenamento de senhas com hash BCrypt é descrito na [documentação oficial do serviço](https://supabase.com/docs/guides/auth/password-security#how-are-passwords-stored). |
| RNF-02 | Como usuário, quero que operações autenticadas exijam uma sessão válida. | Alta | Implementado | Há integração de sessão no [cliente](../src/supabase.ts) e verificação do usuário nas [operações administrativas](../supabase/functions/admin-users/index.ts). |
| RNF-03 | Como usuário, quero acessar apenas os dados e as funções permitidos ao meu perfil. | Alta | Implementado | O projeto combina áreas por perfil e regras de acesso nos serviços de dados; exemplos constam nos [scripts de acesso](../supabase/exigir_plano_ativo.sql) e na [função administrativa](../supabase/functions/admin-users/index.ts). |
| RNF-04 | Como usuário, quero utilizar a interface em computador e smartphone nos navegadores previstos. | Média | Parcialmente implementado | O layout responsivo e os ajustes de formulários e tabelas estão implementados. A certificação completa nas versões atuais de Chrome, Firefox e Edge e em aparelhos físicos depende de aceite específico. |
| RNF-05 | Como usuário, quero consultas rápidas mesmo com utilização simultânea. | Média | Parcialmente implementado | Existe [roteiro de teste de leitura](../scripts/load-read.mjs). A meta de até 2 segundos com 50 usuários simultâneos exige execução e registro dos resultados; não é declarada como validada por este backlog. |
| RNF-06 | Como administrador, quero persistir os dados em banco relacional e preservar o histórico. | Alta | Implementado | A integração utiliza PostgreSQL via Supabase e desativação de cadastros, planos e treinos, em vez de remoção pela interface. |
| RNF-07 | Como equipe, queremos separar responsabilidades para facilitar a manutenção. | Média | Parcialmente implementado | Há separação entre interface, integração, regras e serviços de dados. A divisão literal Controller/Service/Repository da proposta inicial não é a arquitetura adotada na versão atual. |
| RNF-08 | Como equipe, queremos manter a implementação alinhada à stack definida para o projeto. | Média | Parcialmente implementado | React e versionamento Git/GitHub estão presentes. O backend da versão atual usa serviços Supabase e funções TypeScript; a proposta inicial Java 17/Spring Boot não foi implementada. |

## Evoluções adicionais do MVP

Os itens abaixo ampliam o escopo funcional original. Sua prioridade indica a organização das melhorias nesta versão, e não altera as prioridades dos RF originais.

| Item | História de usuário | Prioridade | Status | Evidência |
| --- | --- | --- | --- | --- |
| EV-01 | Como aluno, quero enviar comprovantes em imagem ou PDF para solicitar a análise do meu pagamento. | Alta | Implementado | [Envio de comprovantes](../src/FinancePanel.tsx), [integração financeira](../src/finance.ts). |
| EV-02 | Como administrador, quero aprovar ou rejeitar comprovantes para registrar somente recebimentos conferidos. | Alta | Implementado | [Análise administrativa](../src/FinancePanel.tsx), [regras de análise](../supabase/comprovantes.sql). |
| EV-03 | Como administrador, quero gerenciar o acesso de alunos e personal trainers para corrigir seus dados de conta. | Média | Implementado | [Gerenciamento de acesso](../src/AccountAccess.tsx), [operações de contas](../supabase/functions/admin-users/index.ts). |
| EV-04 | Como usuário, quero instalar a versão web nos dispositivos compatíveis para acessar o sistema como PWA. | Média | Implementado | [Interface do PWA](../src/PwaShell.tsx), [manifesto](../public/manifest.webmanifest). |
| EV-05 | Como usuário Android, quero uma versão empacotada do sistema para utilizá-lo no celular. | Média | Implementado | [Configuração Capacitor](../capacitor.config.json), [projeto Android](../android), [guia Android](../ANDROID.md). |
| EV-06 | Como aluno, quero visualizar um QR Code e copiar a chave na demonstração de Pix para compreender o fluxo de pagamento. | Baixa | Implementado | [Interface Pix](../src/PixPayment.tsx), [geração local](../src/pix.ts). O recebimento continua sujeito à conferência administrativa. |

## Critérios para acompanhar a evolução

As pendências de validação não são classificadas como funcionalidades concluídas por existir apenas um script de teste. A revisão deve registrar o resultado obtido antes de alterar um item parcialmente implementado para implementado.

Os testes existentes em [scripts](../scripts) cobrem regras financeiras, relatórios, operações administrativas, Pix e PWA. Os testes de integração SQL ficam em [supabase](../supabase). A realização de testes com contas autenticadas ou em dispositivos reais deve ser planejada em ambiente apropriado pela equipe.

Este backlog descreve a implementação atual; os arquivos em `server/` pertencem à API Express anterior e não são evidência do backend usado pelo aplicativo atual.
