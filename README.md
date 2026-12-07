# SteakUp — Gestão de Academia

## Objetivo do sistema

O SteakUp é uma aplicação para organizar a rotina de uma academia, reunindo cadastros, planos, treinos e acompanhamento de pagamentos. O sistema oferece áreas próprias para administrador, personal trainer e aluno, de acordo com o perfil da conta autenticada.

## Problema que o projeto resolve

O controle de uma academia por planilhas, cadernos e mensagens pode deixar informações dispersas, dificultar a conferência das mensalidades e tornar confuso o acompanhamento dos treinos. O SteakUp reúne esses registros em um único sistema, relacionando o aluno ao seu plano, aos treinos e aos pagamentos, com preservação do histórico.

## Integrantes da equipe

- Francisco Deivid da Silva
- Jose Matheus Gomes Silva
- Yuri Nascimento de Souza
- Guilherme Alexandre Cavalcante de Abrantes
- Pedro Daniel da Silva Paiva

## Protótipo navegável

[Acessar o SteakUp](https://steakup.vercel.app/)

O protótipo corresponde ao MVP web publicado. A tela inicial oferece acesso às áreas de administrador, personal trainer e aluno por meio do login. Para demonstrar as funções autenticadas, combine previamente com a equipe o uso das contas de avaliação; as credenciais são compartilhadas por um canal privado.

## Tecnologias utilizadas

| Tecnologia | Papel no projeto |
| --- | --- |
| React | Construção das interfaces com componentes reutilizáveis. |
| TypeScript | Tipagem dos dados e das regras da aplicação. |
| Vite | Ambiente de desenvolvimento e geração do build web. |
| Tailwind CSS | Organização dos estilos e do tema visual compartilhado. |
| Supabase | Autenticação, banco PostgreSQL, API REST e armazenamento de arquivos. |
| TypeScript / Deno | Função de backend para operações administrativas de contas. |
| Node.js e npm | Execução das ferramentas de desenvolvimento, build e testes. |
| Capacitor | Integração da aplicação web com o aplicativo Android. |
| PWA | Instalação pelo navegador nos dispositivos compatíveis. |

## Funcionalidades por perfil

| Perfil | Principais funcionalidades |
| --- | --- |
| Administrador | Gerenciar alunos, personal trainers e planos; acompanhar pendências; registrar recebimentos e analisar comprovantes. |
| Personal trainer | Acompanhar alunos e criar, editar ou desativar treinos vinculados a eles. |
| Aluno | Consultar seu plano, acompanhar a situação financeira, enviar comprovantes e visualizar os treinos disponíveis. |

## Como funciona

1. A administração cadastra os usuários e organiza os planos da academia.
2. Ao entrar, cada pessoa acessa automaticamente a interface correspondente ao seu perfil.
3. O personal prepara os treinos vinculados aos alunos.
4. O aluno pode enviar um comprovante para análise. Pagamentos presenciais também podem ser registrados pela administração.
5. A administração confere o recebimento e aprova ou rejeita o comprovante. O envio, sozinho, não confirma o pagamento.
6. A disponibilidade dos treinos considera o cadastro, o plano e a situação de pagamento do aluno.

O acompanhamento financeiro diferencia primeiro pagamento pendente, comprovante em análise, pagamento em dia e inadimplência. O histórico e os filtros ajudam a administração a consultar os recebimentos e acompanhar as pendências.

## Construção da aplicação

A interface é organizada em componentes React, com áreas separadas por perfil e elementos compartilhados, como navegação, formulários, tabelas e diálogos. Os tipos em TypeScript descrevem os dados utilizados nas telas, enquanto módulos de integração concentram a comunicação com os serviços de autenticação e dados.

| Componente ou módulo | Responsabilidade principal |
| --- | --- |
| `App.tsx` | Login, carregamento da sessão e área administrativa. |
| `RoleAreas.tsx` | Interfaces e fluxos de aluno e personal trainer. |
| `FinancePanel.tsx` e `AdminFinanceReports.tsx` | Comprovantes, recebimentos, histórico e relatórios. |
| `api.ts`, `finance.ts` e `supabase.ts` | Integração com autenticação, dados e arquivos. |
| `financialStatus.ts` e `financeReports.ts` | Regras de situação financeira e preparação dos relatórios. |
| `PwaShell.tsx` | Instalação, atualização e aviso de indisponibilidade de conexão. |

O Tailwind compõe os estilos dos componentes por meio de `@apply`. Cores e fontes são centralizadas em um tema compartilhado, mantendo a identidade visual em preto e roxo. Animações, gradientes e regras específicas também utilizam CSS.

O layout se adapta a celulares, tablets e computadores. Quando uma tabela precisa de mais espaço, a rolagem horizontal fica dentro de sua própria área para preservar a largura da página.

A autenticação identifica o usuário, e as permissões de acesso são verificadas nos serviços de dados. A interface apresenta as funções correspondentes a cada perfil.

Detalhes dos componentes, do fluxo e dos relacionamentos estão na [arquitetura mínima](docs/ARQUITETURA.md).

## Estrutura do projeto

```text
academia-app/
├── src/                  # Implementação da interface e integração com os serviços
│   ├── styles/           # Tema visual compartilhado
│   ├── App.tsx           # Entrada da aplicação, sessão e administração
│   ├── RoleAreas.tsx     # Áreas do aluno e do personal
│   ├── api.ts            # Operações de cadastro, planos e treinos
│   └── finance.ts        # Operações de pagamentos e comprovantes
├── public/               # Manifesto, ícones e página pública de aviso offline
├── supabase/             # Scripts SQL, testes de banco e função administrativa
├── scripts/              # Build, testes e preparação dos artefatos
├── android/              # Projeto Android com Capacitor
├── server/               # API Express de uma etapa anterior, fora do fluxo atual
├── docs/                 # Arquitetura e backlog do projeto
├── package.json          # Dependências e comandos de desenvolvimento
├── vite.config.ts        # Configuração do Vite e do Tailwind
└── README.md             # Apresentação e guia de execução
```

## Instruções de execução

### Pré-requisitos

- Node.js 22.12 ou superior compatível com o Vite, npm e Git.
- Conexão com a internet.
- Um ambiente Supabase compatível, com estrutura de dados, permissões, armazenamento e função administrativa configurados, além das contas de acesso.

O frontend usa os serviços do Supabase no fluxo atual. A equipe disponibiliza a configuração pública do ambiente de avaliação por um canal separado. Os arquivos SQL deste repositório incluem incrementos e testes; não constituem, sozinhos, um provisionamento completo de um banco novo.

### Preparar e iniciar o frontend

1. Clone o repositório e instale as dependências:

   ```sh
   git clone https://github.com/deivsilv/Sistema-de-Gest-o-de-Academia.git
   cd Sistema-de-Gest-o-de-Academia
   npm ci
   ```

2. Crie um arquivo `.env.local` na raiz, substituindo os exemplos pela URL e pela chave publicável do ambiente de avaliação:

   ```dotenv
   VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_SUBSTITUA_AQUI
   ```

   A chave usada no frontend deve ser a publicável. Configurações privadas e credenciais de usuários ficam fora do repositório.

3. Inicie a aplicação:

   ```sh
   npm run dev
   ```

4. Abra [http://127.0.0.1:5173](http://127.0.0.1:5173) e entre com uma conta ativa do ambiente configurado. O perfil cadastrado determina a interface apresentada.

### Build e verificações disponíveis

```sh
npm run build
npm run preview
```

O build verifica os tipos e gera a versão web/PWA em `dist/`. O preview permite conferir esse resultado localmente; use o endereço informado pelo terminal.

Os comandos `npm run test:finance`, `npm run test:edge`, `npm run test:pix` e `npm run test:pwa` verificam regras financeiras, operações administrativas com cliente simulado, geração de Pix e comportamento do PWA. Execute `npm run build` antes de `npm run test:pwa`. Esses testes não substituem a avaliação dos fluxos com contas autenticadas.

## Web e mobile

A mesma base de interface atende à versão web, ao PWA e ao aplicativo Android com Capacitor. O acesso às contas, aos treinos, aos pagamentos e aos comprovantes depende de conexão com os serviços da aplicação.

## Status atual do desenvolvimento

O projeto possui um MVP funcional com os fluxos de autenticação, gestão de alunos e personal trainers, planos e matrículas, treinos, recebimentos, análise de comprovantes e acompanhamento de pendências implementados no código. A interface é responsiva e compartilha sua base com o PWA e o aplicativo Android.

O detalhamento de histórias, prioridades e evidências de implementação está no [backlog atualizado](docs/BACKLOG.md). O status de implementação indica a existência da funcionalidade no código; o aceite depende da demonstração e da validação do fluxo no ambiente configurado.

Continuam em evolução a validação completa em diferentes navegadores e dispositivos, a comprovação de desempenho sob carga e a reprodução automatizada de um ambiente de dados novo. A arquitetura adotada e suas diferenças em relação à stack inicialmente proposta estão registradas nos documentos técnicos.

## Documentação da entrega

- [Arquitetura mínima](docs/ARQUITETURA.md): tecnologias, estrutura, responsabilidades, dados e fluxo da aplicação.
- [Backlog atualizado](docs/BACKLOG.md): histórias de usuário, priorização, requisitos relacionados e status de implementação.
