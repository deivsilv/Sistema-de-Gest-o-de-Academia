# Arquitetura mínima do SteakUp

Este documento descreve a organização atual do MVP, o papel dos seus componentes e o caminho percorrido pelos dados. O mesmo front-end atende à versão web, ao PWA e ao aplicativo Android.

## Tecnologias e responsabilidades

| Tecnologia | Responsabilidade |
| --- | --- |
| React e TypeScript | Construir as telas, controlar os formulários e representar os dados com tipos compartilhados. |
| Vite e Node.js | Executar o ambiente de desenvolvimento e gerar os arquivos estáticos da aplicação. |
| Tailwind CSS e CSS | Compor os estilos, o tema compartilhado, as adaptações de tamanho e as animações. |
| Supabase Auth | Autenticar as contas e manter suas sessões. |
| PostgreSQL e API do Supabase | Persistir os dados, consultar registros e executar operações do domínio por REST e funções do banco. |
| Supabase Storage | Armazenar os arquivos de comprovantes com acesso autorizado. |
| Supabase Edge Functions | Executar as operações administrativas de criação e manutenção de contas, em TypeScript com runtime Deno. |
| Capacitor | Empacotar a interface web para Android e integrar recursos do dispositivo. |
| Manifesto e service worker | Apoiar a instalação do PWA, o aviso de atualização e a apresentação do estado sem conexão. |

A interface é uma SPA: o React atualiza as áreas da aplicação sem precisar carregar uma página HTML diferente para cada tela. A comunicação funcional atual ocorre com os serviços do Supabase. O diretório `server/` contém uma implementação Express anterior, mantida como referência, e não participa desse fluxo.

## Estrutura de pastas

```text
academia-app/
├── src/                     # Interface, integrações e regras usadas pelas telas
│   ├── main.tsx             # Inicialização do React
│   ├── App.tsx              # Login, sessão e área administrativa
│   ├── RoleAreas.tsx        # Áreas do personal trainer e do aluno
│   ├── FinancePanel.tsx     # Pagamentos e comprovantes
│   ├── api.ts               # Integração de contas, cadastros, planos e treinos
│   ├── finance.ts           # Integração financeira e envio de arquivos
│   ├── supabase.ts          # Cliente compartilhado dos serviços
│   └── styles/              # Tokens do tema visual
├── public/                  # Manifesto, ícones e página de aviso sem conexão
├── supabase/                # Scripts SQL e função administrativa de contas
│   └── functions/           # Código das Edge Functions
├── scripts/                 # Build, testes e preparação dos artefatos
├── android/                 # Projeto nativo gerado e integrado com Capacitor
├── server/                  # Implementação anterior de API Express
├── docs/                    # Arquitetura e backlog do projeto
├── index.html               # Documento de entrada da aplicação
├── package.json             # Dependências e comandos do projeto
└── vite.config.ts           # Configuração do ambiente e do build web
```

O resultado do build web é gerado em `dist/`. Esse diretório e as dependências instaladas em `node_modules/` são artefatos locais, separados do código-fonte versionado.

## Principais componentes

| Componente ou módulo | Responsabilidade |
| --- | --- |
| `src/App.tsx` | Carrega a sessão, apresenta o login e seleciona a interface pelo perfil. Reúne o painel administrativo e o gerenciamento de alunos, personal trainers e planos. |
| `src/RoleAreas.tsx` | Apresenta a navegação do personal e do aluno, incluindo a criação e manutenção de treinos e sua consulta pelos alunos. |
| `src/FinancePanel.tsx` | Apresenta pagamentos, envio de comprovantes e ações administrativas de análise ou registro de recebimento. |
| `src/AdminFinanceReports.tsx` | Organiza a consulta ao histórico financeiro e às pendências, com busca e filtros. |
| `src/AccountAccess.tsx` e `src/RegistrationPasswords.tsx` | Reúnem os formulários de manutenção de acesso e os campos de confirmação e visualização de senha. |
| `src/api.ts` e `src/supabase.ts` | Centralizam a configuração do cliente, a comunicação com os serviços e a adaptação dos registros para os tipos usados pela interface. |
| `src/finance.ts` | Coordena a consulta de comprovantes, o envio de arquivos, a análise administrativa e o registro de pagamentos. |
| `src/academy.ts`, `src/financialStatus.ts` e `src/financeReports.ts` | Definem os tipos do domínio e calculam situações financeiras, disponibilidade e resultados dos filtros. |
| `src/PixPayment.tsx` e `src/pix.ts` | Apresentam a cópia da chave e o QR Code e constroem os dados do recurso demonstrativo de Pix. |
| `src/PwaShell.tsx` | Envolve a aplicação com os recursos de instalação, atualização e acompanhamento da conexão. |
| `src/styles/theme.css` e folhas de estilo dos componentes | Compartilham cores e fontes e aplicam os estilos e as regras responsivas de cada área. |

As operações de persistência ficam nos módulos de integração. Os componentes concentram a apresentação e a interação com o usuário. As funções de cálculo financeiro são separadas da interface para permitir sua reutilização e verificação por testes.

## Fluxo básico da aplicação

```mermaid
flowchart LR
    U[Usuário] --> R[Interface React]
    R --> I[Módulos de integração]
    I --> A[Autenticação]
    I --> D[API REST e funções do banco]
    I --> S[Armazenamento de comprovantes]
    I --> F[Função administrativa de contas]
    F --> A
    F --> D
    D --> P[(PostgreSQL)]
```

1. O usuário entra com sua conta. A aplicação consulta sua sessão e seu perfil ativo.
2. O perfil determina a área exibida: administrador, personal trainer ou aluno. As permissões também são verificadas nos serviços de dados.
3. O administrador organiza os cadastros e os planos. A matrícula relaciona cada aluno ao plano contratado.
4. O personal cria um treino associado a um aluno. A autoria é preservada na manutenção dessa rotina.
5. O aluno consulta seu plano e sua situação financeira. Pode enviar um comprovante para análise ou realizar um pagamento presencial a ser registrado pela administração.
6. A aprovação de um comprovante registra o pagamento e atualiza a análise em uma mesma transação do banco. A rejeição registra um motivo para o aluno.
7. A consulta aos treinos considera a situação do cadastro, a matrícula e o plano ativos, o pagamento recente e a situação do próprio treino.

## Organização dos dados

O modelo relacional possui seis tabelas principais:

| Entidade | Papel e relacionamentos |
| --- | --- |
| `perfis` | Representa o nome, o tipo de usuário e a situação do cadastro, vinculado à conta de autenticação. |
| `planos` | Guarda os planos oferecidos, seus valores, sua duração e sua situação. |
| `matriculas` | Relaciona aluno e plano, com datas e situação do vínculo. |
| `treinos` | Relaciona o aluno ao personal autor e guarda o conteúdo e a situação do treino. |
| `pagamentos` | Relaciona um recebimento confirmado ao aluno e, quando aplicável, ao comprovante aprovado. |
| `comprovantes` | Relaciona o envio ao aluno e registra valor, data, situação e resultado da análise administrativa. |

Os relacionamentos utilizam identificadores para preservar a ligação entre os registros. As imagens e os PDFs permanecem no Storage; a tabela de comprovantes registra seus metadados e sua localização. As regras de acesso por perfil e por registro são aplicadas também no banco com políticas RLS.

## Web, PWA e Android

O build produz os arquivos estáticos usados pelo navegador. O PWA acrescenta instalação e gerenciamento de atualização nos navegadores compatíveis. A versão Android incorpora o build web em um pacote Capacitor e utiliza os mesmos serviços de dados.

O service worker atende aos recursos estáticos e à página de aviso sem conexão. Login, consulta de treinos, pagamentos e envio de comprovantes dependem de internet. No Android, a interface é incluída no pacote instalado; sua atualização exige gerar e distribuir uma nova versão do aplicativo.

## Relação com os demais documentos

- [README do projeto](../README.md): objetivo, problema, funcionalidades, execução e demonstração.
- [Backlog](BACKLOG.md): histórias de usuário, prioridades e situação de implementação.
