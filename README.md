<div align="center">
  <img src="./assets/doce-ajuda-logo-transparente.png" alt="Logo do DoceAjuda" width="180" />

  <h1>🍫 DoceAjuda</h1>

  <p><strong>Gestão de confeitarias artesanais, do estoque à venda.</strong></p>

  <p>
    <img alt="Expo SDK 54" src="https://img.shields.io/badge/Expo-SDK%2054-000020?style=flat-square&logo=expo">
    <img alt="React Native 0.81" src="https://img.shields.io/badge/React%20Native-0.81-61DAFB?style=flat-square&logo=react&logoColor=black">
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white">
    <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Banco%20local-003B57?style=flat-square&logo=sqlite">
    <img alt="Firebase Auth" src="https://img.shields.io/badge/Firebase-Authentication-FFCA28?style=flat-square&logo=firebase&logoColor=black">
  </p>
</div>

---

## 📖 Sobre o projeto

O **DoceAjuda** é um aplicativo mobile desenvolvido para auxiliar micro e pequenos negócios de confeitaria artesanal na organização e no controle das principais rotinas de gestão.

O sistema integra clientes, estoque, compras, receitas, precificação, produtos para venda, orçamentos, vendas, agenda de encomendas, contas a receber e relatórios em uma única aplicação. Seu objetivo é facilitar o acompanhamento dos custos, o planejamento da produção e o controle das operações comerciais, fornecendo informações que auxiliem a tomada de decisões.

O projeto foi desenvolvido no contexto do curso de **Ciência da Computação**, com foco na aplicação de conceitos de engenharia de software, gestão de estoques e precificação.

A aplicação adota uma abordagem de persistência local, utilizando **Expo SQLite** para as rotinas operacionais e **Firebase Authentication** para autenticação de usuários. O armazenamento dos dados no dispositivo reduz a dependência de conexão durante o uso dos módulos de gestão.

> A autenticação depende dos serviços do Firebase. O armazenamento local não implica sincronização entre dispositivos, backup em nuvem ou isolamento de bancos de dados por conta de usuário.

---

## 📱 Funcionalidades

### 🔐 Autenticação

- Login por e-mail e senha utilizando Firebase Authentication.
- Gerenciamento do estado de autenticação e encerramento da sessão.
- Validação de credenciais e tratamento de erros.

### 🏠 Dashboard e menu principal

- Indicadores de vendas do dia e do mês, quantidade de vendas e ticket médio diário.
- Acompanhamento de clientes cadastrados, orçamentos pendentes, estoque baixo e valores a receber.
- Visualização de vendas recentes, evolução das vendas na semana e produtos mais vendidos.
- Calendário de encomendas e acompanhamento de contas a receber.
- Navegação centralizada entre os módulos e barra inferior de acesso rápido.

### 👥 Clientes

- Cadastro, edição, consulta e ativação ou inativação de clientes.
- Registro de nome, telefone e endereço.
- Busca por nome ou ID e ordenação da listagem.
- Visualização detalhada do cadastro e do total de compras.

### 📦 Estoque

- Cadastro e edição de ingredientes, insumos e embalagens.
- Registro de unidade de medida, quantidade mínima e código de barras.
- Acompanhamento da quantidade disponível.
- Busca por nome, ID ou código de barras.
- Leitura de código de barras pela câmera.
- Controle de preço da última entrada e **Custo Médio Ponderado (CMP)**.
- Ativação e inativação de itens.
- Atualização dos saldos por meio das operações de compras e vendas.

### 🛒 Compras

- Registro de compras, datas, observações e itens adquiridos.
- Informações sobre quantidade de embalagens, conteúdo por embalagem e valores.
- Conversão das quantidades adquiridas para a unidade de medida do estoque.
- Entrada automática dos insumos e atualização do custo médio e da última entrada.
- Consulta, busca e ordenação das compras.
- Cancelamento com reversão das movimentações, sujeito às validações do estoque.

### 🧾 Receitas e fichas técnicas

- Cadastro e edição de receitas e seus ingredientes.
- Associação dos ingredientes aos itens cadastrados no estoque.
- Definição de quantidades, unidades de medida e rendimento.
- Registro de modo de preparo.
- Consulta detalhada da ficha técnica e remoção de registros.

### 🍰 Produtos para venda e precificação

- Cadastro e edição dos produtos comercializados.
- Associação de receitas, ingredientes diretos e embalagens.
- Configuração da remuneração desejada, horas de trabalho, custos fixos, custos variáveis e margem de lucro.
- Cálculo dos custos de receitas, insumos, mão de obra e operação conforme o tempo de produção.
- Conversão entre unidades de medida compatíveis.
- Sugestão automática de preço de venda e definição manual do preço final.
- Recálculo dos custos e do preço sugerido na consulta dos produtos, sem alterar o preço de venda cadastrado ou o histórico comercial.
- Indicação visual quando o preço de venda estiver abaixo do preço sugerido.

### 📋 Orçamentos

- Cadastro de orçamentos vinculados a clientes.
- Inserção de produtos para venda, quantidades e valores.
- Cálculo automático do subtotal e do total.
- Registro de validade, data da encomenda, finalidade e observações.
- Consulta, edição e exclusão conforme a situação do orçamento.
- Geração e compartilhamento de orçamentos em PDF.
- Lista de necessidades com os insumos requeridos, estoque disponível e quantidades faltantes.
- Conversão de orçamento pendente em venda.

### 💰 Vendas

- Registro de vendas diretas e conversão de orçamentos.
- Registro de cliente, itens, quantidades, valor total, forma de pagamento e sinal.
- Informações de encomenda, quando aplicáveis.
- Validação da disponibilidade dos insumos e baixa automática no estoque ao concluir a venda.
- Integração com o módulo de contas a receber.
- Cancelamento com estorno das quantidades anteriormente baixadas.
- Proteções contra baixa duplicada, estorno duplicado e conversão repetida de orçamento.

### 📅 Agenda de encomendas

- Organização das encomendas em **lista e calendário mensal**.
- Consulta de vendas e orçamentos pendentes com data de encomenda.
- Visualização dos dados do cliente, finalidade, itens, valores e situação de pagamento.
- Cálculo das necessidades de insumos de uma encomenda ou de todas as encomendas de um dia.
- Comparação da necessidade calculada com o estoque disponível.
- Geração e compartilhamento de PDFs por encomenda, dia e lista de necessidades.
- A listagem de encomendas ativas não exibe documentos cancelados nem orçamentos já convertidos.

### 💳 Contas a receber

- Controle de valores pendentes vinculados às vendas concluídas.
- Registro e acompanhamento de sinais e saldos a receber.
- Definição de vencimento e meio de pagamento do saldo, independentemente da data da encomenda.
- Classificação das contas em **Não definido**, **A receber**, **Atrasado** e **Finalizado**.
- Busca, filtros por situação e consulta de contas finalizadas.
- Baixa integral do saldo com registro da data de recebimento.
- Proteção contra baixa duplicada e alteração de contas já finalizadas.
- Atualização da situação financeira consultada nos módulos de vendas e agenda.

### 📊 Relatórios

- **Vendas:** faturamento, situação dos registros e formas de pagamento.
- **Compras:** entradas, valores e situação das compras.
- **Estoque:** quantidades, custos médios e valor estimado do estoque.
- **Clientes:** dados cadastrais e total de compras.
- Filtros por período nos relatórios de vendas e compras.
- Opções rápidas de seleção de datas e filtro de pagamento no relatório de vendas.
- Exibição de resultados e totalizadores, desconsiderando vendas canceladas do faturamento e compras canceladas do total confirmado.
- Geração e compartilhamento dos relatórios em PDF.

---

## 🚀 Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| React 19.1 e React Native 0.81 | Desenvolvimento da interface mobile |
| Expo SDK 54 | Ambiente de desenvolvimento e integração com recursos nativos |
| TypeScript 5.9 | Tipagem estática e organização do código |
| React Navigation 7 (Native Stack) | Navegação e gerenciamento de rotas |
| Firebase Authentication | Autenticação de usuários |
| Expo SQLite | Persistência local de dados |
| Expo Camera | Leitura de códigos de barras |
| Expo Print | Geração de documentos PDF |
| Expo Sharing | Compartilhamento de arquivos |
| Expo FileSystem | Gerenciamento dos arquivos PDF |
| Expo Font e @expo/vector-icons (Ionicons) | Fontes e ícones da interface |
| EAS Build | Compilação e distribuição do aplicativo |
| Node.js Test Runner e TypeScript | Testes automatizados de módulos e regras de negócio |

As versões das dependências estão disponíveis em [`package.json`](./package.json) e [`package-lock.json`](./package-lock.json).

---

## 🏗️ Arquitetura do software

O projeto utiliza uma arquitetura modular em camadas, com organização inspirada no padrão **MVC (Model-View-Controller)** e nos princípios **SOLID**. A separação de responsabilidades busca facilitar a manutenção, a reutilização de componentes e a evolução das funcionalidades.

| Camada | Responsabilidade |
| --- | --- |
| `domain/` | Modelos de domínio e interfaces de repositórios |
| `application/` | Serviços, validações e operações de negócio |
| `infrastructure/` | Implementações de repositórios, consultas SQLite e integração com serviços externos |
| `presentation/` | Telas, componentes, controllers e hooks |
| `di/` | Criação e composição das dependências de cada módulo |

### Fluxo simplificado

```mermaid
flowchart TD
    A["Apresentação<br/>Telas e componentes"] --> B["Hooks e controllers"]
    B --> C["Aplicação<br/>Serviços e regras de negócio"]
    C --> D["Domínio<br/>Contratos de repositórios"]
    E["Infraestrutura<br/>Implementações dos repositórios"] -. implementa .-> D
    E --> F[("SQLite local")]
    E --> G["Firebase Authentication"]
```

O diagrama representa a organização predominante dos módulos. Alguns recursos ainda utilizam funções de acesso a dados compartilhadas, especialmente nos fluxos de orçamento e venda. A arquitetura é complementada por componentes reutilizáveis, serviços de PDF, leitor de código de barras e recursos centrais de tratamento de erros e banco de dados.

### 📁 Estrutura de pastas

```text
DoceAjuda/
├── assets/                      # Imagens, logo e recursos visuais
├── src/
│   ├── app/
│   │   ├── menu/                # Menu principal
│   │   ├── navigation/          # Rotas e navegação
│   │   └── providers/           # Providers da aplicação
│   ├── components/              # Componentes compartilhados pela aplicação
│   ├── config/
│   │   └── firebase.ts          # Configuração do Firebase
│   ├── core/
│   │   ├── database/            # Conexão, inicialização e transações SQLite
│   │   ├── errors/              # Erros padronizados
│   │   ├── formatters/          # Formatação de dados
│   │   └── validators/          # Validações reutilizáveis
│   ├── modules/
│   │   ├── agenda/
│   │   ├── auth/
│   │   ├── clientes/
│   │   ├── compras/
│   │   ├── contasReceber/
│   │   ├── dashboard/
│   │   ├── documentosComerciais/ # Operações compartilhadas de orçamentos e vendas
│   │   ├── estoque/
│   │   ├── orcamentos/
│   │   ├── produtosVenda/
│   │   ├── receitas/
│   │   ├── relatorios/
│   │   └── vendas/
│   ├── services/               # Serviços de documentos PDF
│   └── shared/
│       ├── components/         # Componentes visuais reutilizáveis
│       ├── errors/
│       ├── formatters/
│       ├── hooks/
│       ├── pdf/                # Infraestrutura de geração e compartilhamento de PDFs
│       ├── scanner/            # Leitura de códigos de barras
│       ├── services/
│       └── validators/
├── tests/                     # Testes automatizados
├── App.tsx                    # Componente principal e inicialização
├── index.ts                   # Ponto de entrada
├── app.json                   # Configuração do Expo
├── eas.json                   # Perfis de build
├── package.json               # Scripts e dependências
├── package-lock.json           # Versões resolvidas das dependências
├── tsconfig.json              # Configuração TypeScript
└── README.md                  # Documentação do projeto
```

Estrutura representativa, sem listar todos os arquivos internos dos módulos.

---

## 🗄️ Banco de dados

O DoceAjuda utiliza **Expo SQLite** e o arquivo local `doceajuda.db`. A criação das tabelas, a atualização de esquemas existentes e a infraestrutura de conexão estão centralizadas em [`src/core/database/`](./src/core/database/).

As consultas e operações específicas também são organizadas nas camadas de infraestrutura dos módulos.

Entre as principais entidades estão:

| Área | Tabelas |
| --- | --- |
| Clientes | `clientes` |
| Estoque | `produtos`, `movimentacoes` |
| Compras | `compras`, `compra_itens` |
| Receitas | `receitas`, `receita_itens` |
| Precificação | `parametros_precificacao`, `custos_fixos`, `custos_variaveis` |
| Produtos para venda | `produtos_venda`, `produto_venda_receitas`, `produto_venda_itens` |
| Orçamentos e vendas | `documentos_comerciais`, `documentos_comerciais_itens` |
| Movimentações de venda | `venda_estoque_itens` |
| Financeiro | `contas_receber` |

O banco utiliza chaves estrangeiras habilitadas, migrações de esquema e transações nas operações críticas, incluindo compras, conversões de orçamento e movimentações de estoque de vendas.

> Os dados operacionais são locais. A desinstalação ou a limpeza de dados do aplicativo pode ocasionar a perda das informações.

---

## 🧮 Regras de negócio

### Custo Médio Ponderado (CMP)

Ao confirmar uma compra, o custo médio do insumo é atualizado considerando o estoque anterior e a quantidade adquirida, já convertida para a unidade de medida de estoque.

```text
Novo CMP = (Quantidade anterior × CMP anterior
            + Quantidade adquirida × Custo unitário da entrada)
           / (Quantidade anterior + Quantidade adquirida)
```

### Composição do custo e precificação

```text
Custo total = Custo das receitas + Custo dos itens diretos
              + Custo da mão de obra + Custo operacional
```

O custo das receitas leva em consideração o rendimento da ficha técnica e a quantidade utilizada na composição do produto.

A margem de lucro desejada é calculada sobre o **preço de venda**, e não como um acréscimo percentual sobre o custo:

```text
Preço sugerido = Custo total / (1 - Margem de lucro / 100)
```

Exemplo:

```text
Custo total: R$ 30,00
Margem desejada: 30%

Preço sugerido = 30 / (1 - 0,30)
Preço sugerido ≈ R$ 42,86
```

A margem deve ser igual ou superior a zero e inferior a 100%. O preço final de venda pode ser definido manualmente e não é substituído automaticamente quando os custos mudam.

### Mão de obra e rateio de custos operacionais

O tempo de produção informado em minutos é convertido para horas.

```text
Horas de produção = Minutos de produção / 60

Custo da mão de obra = (Remuneração desejada / Horas mensais)
                      × Horas de produção

Custo operacional = ((Custos fixos + Custos variáveis) / Horas mensais)
                    × Horas de produção
```

### Controle de estoque

- Uma compra confirmada atualiza a quantidade disponível e o custo dos insumos.
- O orçamento permite calcular a necessidade de ingredientes e embalagens sem movimentar o estoque.
- A conclusão de uma venda valida e desconta as quantidades necessárias de receitas, itens diretos e embalagens.
- O cancelamento de uma venda elegível estorna as quantidades efetivamente baixadas.
- O sistema mantém registros da movimentação para prevenir baixas e estornos repetidos.

### Contas a receber

O saldo financeiro é calculado pela diferença entre o valor total da venda e o sinal registrado.

```text
Saldo a receber = Valor total da venda - Sinal de pagamento
```

As regras de lançamento diferem conforme a origem da venda:

| Operação | Comportamento |
| --- | --- |
| Venda direta sem sinal | Considerada integralmente paga |
| Venda direta com sinal parcial | Cria uma conta pelo saldo restante |
| Conversão de orçamento | Cria uma conta quando existe saldo superior a zero, mesmo sem sinal |
| Sinal integral | Não cria saldo pendente |
| Baixa de recebimento | Quita o saldo e finaliza a conta |
| Cancelamento de venda | Invalida a conta vinculada para fins de acompanhamento |

O vencimento e o meio de pagamento do saldo são definidos no módulo financeiro. A data de entrega não funciona automaticamente como vencimento.

---

## ⚙️ Instalação e execução

### Pré-requisitos

- Node.js e npm. Para executar também os testes financeiros, recomenda-se Node.js com suporte a `node:sqlite` (por exemplo, versão 22.13 ou superior compatível com o projeto).
- Dispositivo Android ou iOS, ou ambiente de emulação configurado.
- Expo Go compatível com o SDK do projeto, se utilizado para desenvolvimento.
- Projeto Firebase configurado com o provedor de autenticação por e-mail e senha.

### 1. Obter o código-fonte

Clone o repositório pelo GitHub ou baixe o código-fonte e abra a pasta do projeto em seu editor.

### 2. Instalar as dependências

```bash
npm ci
```

O comando utiliza o arquivo `package-lock.json` para reproduzir as dependências registradas. Se precisar atualizar o arquivo de lock após uma alteração deliberada, utilize `npm install`.

### 3. Verificar as dependências

```bash
npx expo-doctor
```

Caso sejam identificadas incompatibilidades com o SDK do Expo, revise as recomendações e, quando necessário, utilize:

```bash
npx expo install --fix
```

### 4. Configurar a autenticação

A configuração do Firebase está localizada em:

```text
src/config/firebase.ts
```

Utilize as configurações de um projeto Firebase autorizado, habilite a autenticação por e-mail e senha e crie uma conta de teste no ambiente correspondente.

Por segurança, credenciais de usuários de teste não são publicadas neste README.

### 5. Iniciar a aplicação

```bash
npm start
```

Para iniciar limpando o cache do Metro:

```bash
npx expo start --clear
```

É possível utilizar o Expo Go quando compatível ou um ambiente de desenvolvimento nativo configurado.

Outros comandos disponíveis:

```bash
npm run android
npm run ios
```

A execução nativa por esses comandos pode exigir emulador, SDK Android ou ferramentas do iOS devidamente configurados.

---

## 🧪 Testes e qualidade

O repositório contém testes automatizados para regras de precificação, contas a receber e tratamento de arquivos PDF.

- [`contasReceber.integration.test.cjs`](./tests/contasReceber.integration.test.cjs): utiliza SQLite em memória e verifica, entre outros cenários, recálculo de preços, geração de saldos, migrações, filtros, validação de datas, baixas e cancelamento.
- [`pdfNames.test.cjs`](./tests/pdfNames.test.cjs): verifica a normalização dos nomes de arquivos PDF e o compartilhamento em diretórios isolados.

### Verificação estática de tipos

```bash
npm run typecheck
```

### Testes financeiros e de precificação

```bash
npm run test:financeiro
```

### Testes de PDF

```bash
node --test tests/pdfNames.test.cjs
```

### Executar ambos os arquivos de teste

```bash
node --test tests/contasReceber.integration.test.cjs tests/pdfNames.test.cjs
```

> Na versão atual, o script `npm test` procura arquivos `tests/**/*.test.ts`, enquanto os testes existentes possuem extensão `.cjs`. Os comandos acima executam diretamente os arquivos presentes no repositório. O script `npm run check` deve ser ajustado juntamente com o script geral de testes em uma futura revisão, caso se deseje utilizar essa rotina de validação.

Os testes automatizados complementam, mas não substituem, a validação funcional das telas e da instalação em dispositivos físicos.

---

## 📦 Gerar instalador Android (APK)

A configuração de build está em [`eas.json`](./eas.json), que possui os perfis `development`, `preview` e `production`.

Para gerar um instalador Android de distribuição interna pelo EAS Build:

```bash
npx eas-cli@latest login
npx eas-cli@latest build --platform android --profile preview
```

O perfil `preview` utiliza `distribution: "internal"`. Quando a compilação na nuvem for concluída, acesse o link fornecido pelo EAS, baixe o APK e instale-o no dispositivo Android autorizado.

Esse procedimento não exige ADB ou Android Studio para compilar na nuvem e instalar manualmente o APK. Antes de distribuir uma nova versão, verifique as dependências com o Expo Doctor, teste a inicialização e valide as principais rotinas no aplicativo instalado.

---

## 📌 Status do projeto

**Versão configurada: 1.0.0.**

O DoceAjuda possui os módulos de gestão implementados e integrados, incluindo dashboard, clientes, estoque, compras, receitas, produtos para venda, precificação, orçamentos, vendas, agenda de encomendas, contas a receber, relatórios e autenticação.

O código também inclui recursos compartilhados de geração de PDF, leitura de código de barras, persistência local, testes automatizados e configuração para distribuição Android.

O projeto está em evolução contínua, com possibilidade de melhorias na cobertura de testes, na usabilidade, na manutenção da arquitetura e em mecanismos futuros de backup e sincronização de dados.

---

## 👨‍💻 Autor

**Hiago Lucas Marculino Ferreira**  
Graduando em Ciência da Computação  
UNIPAC

---

<div align="center">
  <strong>DoceAjuda</strong> — tecnologia aplicada à gestão da confeitaria artesanal. 🍫
</div>
