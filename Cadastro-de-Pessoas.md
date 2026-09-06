# Fluxo de cadastro de pessoas

Esta é a visão funcional do cadastro de pessoas no `ui-people` e de suas integrações com `api-platform-people`, `ui-customers`, `ui-employee` e `ui-crm`.

## Conceitos que não podem ser confundidos

* **Pessoa** é o registro cadastral central (`People`), identificado como pessoa física (PF) ou pessoa jurídica (PJ).
* **Usuário** é a identidade de autenticação. Ele não é criado automaticamente para toda pessoa.
* **Contato** é uma pessoa física vinculada a uma PJ por `people_link`; o contato pode ter um usuário próprio.
* **Empresa** é uma PJ usada como contexto operacional. Uma pessoa física pode atuar em uma ou mais empresas por vínculos.
* **Vendedor** é uma pessoa física com `people_link.linkType = salesman` em uma empresa. O vínculo comercial do vendedor com um cliente é `sellers-client` e não é um cadastro de usuário nem um papel genérico de pessoa.

## Fluxograma geral

```mermaid
flowchart TD
    A[Iniciar cadastro ou selecionar pessoa existente] --> B{Tipo cadastral}
    B -->|Pessoa física| PF[Salvar People PF]
    B -->|Pessoa jurídica| PJ[Salvar People PJ]

    PF --> PF1[Dados pessoais, documentos, endereços, telefones e e-mails]
    PF1 --> PF2{Precisa acessar o sistema?}
    PF2 -->|Não| PF3[Permanece somente como pessoa]
    PF2 -->|Sim| U1[Criar ou vincular User para a pessoa]
    U1 --> PF4{Atuação na empresa}
    PF4 -->|Funcionário/gestor| L1[people_link com papel humano]
    PF4 -->|Vendedor| S1[Rota específica de vendedor]
    PF4 -->|Contato de uma PJ| C1[Vincular como contato]

    PJ --> PJ1[Dados empresariais, documentos, endereços, telefones e e-mails]
    PJ1 --> PJ2[Não criar User para a PJ]
    PJ2 --> C2[Opcional: cadastrar pessoa física como contato]
    C2 --> C3[Criar people_link entre PJ e contato]
    C3 --> C4{Contato precisa acessar o sistema?}
    C4 -->|Sim| U2[Criar ou vincular User do contato PF]
    C4 -->|Não| C5[Contato sem autenticação]
    PJ1 --> PJ3{A empresa será cliente, fornecedora ou outra relação?}
    PJ3 --> L2[Adicionar people_link comercial]

    S1 --> S2[Pessoa física vinculada à empresa como salesman]
    S2 --> S3{Cliente PJ entra sem vendedor?}
    S3 -->|Sim| S4[SalesmanService identifica vendedor]
    S4 --> S5{Usuário atual é vendedor da empresa?}
    S5 -->|Sim| S6[Usar vendedor atual]
    S5 -->|Não| S7[SalesmanDistributionService distribui]
    S6 --> S8[Persistir sellers-client]
    S7 --> S8
    S3 -->|Não| S9[Manter vendedor existente]

    L1 --> Z[API aplica escopo, permissões e serialização]
    L2 --> Z
    S8 --> Z
    Z --> F[UI atualiza listas, detalhes, abas e contexto da empresa]
```

## Fluxos separados por finalidade

Todos os fluxos abaixo terminam, quando necessário, na etapa **Criar ou vincular usuário**. Isso permite cadastrar a pessoa primeiro e decidir depois se ela terá acesso ao sistema.

### Fluxo de cadastro de cliente

1. Selecionar ou cadastrar a pessoa/empresa que será cliente.
2. Preencher dados cadastrais, documentos, endereços, telefones e e-mails.
3. Para PJ, opcionalmente cadastrar seus contatos PF.
4. Criar o `PeopleLink` comercial com `linkType=client` no contexto da empresa.
5. Se não existir vendedor, executar o fluxo específico de vendedor/distribuição.
6. **Último passo opcional:** criar ou vincular `User` para a pessoa física que usará o painel; nunca criar usuário para a PJ.

### Fluxo de cadastro de fornecedor

1. Selecionar ou cadastrar a pessoa/empresa fornecedora.
2. Preencher dados cadastrais, documentos, endereços, telefones e e-mails.
3. Para PJ, cadastrar contatos PF responsáveis quando necessário.
4. Criar o `PeopleLink` comercial com `linkType=provider`.
5. **Último passo opcional:** criar ou vincular `User` para a PF responsável/contato; a PJ continua sem usuário próprio.

### Fluxo de cadastro de vendedor

1. Selecionar ou cadastrar uma pessoa física.
2. Preencher e validar seus dados cadastrais e meios de contato.
3. Criar o vínculo direto `PeopleLink` com `linkType=salesman` na empresa.
4. Configurar a estratégia de distribuição da empresa, quando aplicável.
5. Quando um cliente entrar sem vendedor, usar o vendedor autenticado ou a distribuição configurada.
6. Persistir a relação comercial `PeopleLink` com `linkType=sellers-client`, sem confundir com `salesman` ou `employee`.
7. **Último passo opcional:** criar ou vincular `User` para o vendedor PF, caso ele precise acessar o CRM/painel.

### Fluxo de cadastro de funcionário

1. Selecionar ou cadastrar uma pessoa física.
2. Preencher dados pessoais, documentos e informações necessárias ao RH.
3. Criar o vínculo `PeopleLink` de funcionário na empresa.
4. Completar perfil, agenda, ausências e demais dados de RH nos módulos específicos.
5. **Último passo opcional:** criar ou vincular `User` para o funcionário PF, conforme a necessidade de acesso operacional.

### Fluxo de cadastro de empresa e contatos

1. Selecionar ou cadastrar uma pessoa jurídica.
2. Preencher dados empresariais, documentos, endereços, telefones e e-mails.
3. Não criar `User` para a PJ.
4. Cadastrar cada contato como uma pessoa física separada.
5. Criar o `PeopleLink` entre a PJ e cada contato.
6. Reutilizar o contato em fluxos de cliente, fornecedor, funcionário ou responsável comercial, quando aplicável.
7. **Último passo de cada contato, opcional:** criar ou vincular `User` para o contato PF.

### Fluxo de cadastro de usuário

Esta é sempre a última etapa do tipo de cadastro escolhido, não o ponto de partida:

1. Confirmar que a pessoa física já existe.
2. Confirmar o vínculo e o contexto de empresa que justificam o acesso.
3. Criar ou vincular `User` à PF.
4. Aplicar credenciais, permissões e recuperação de conta sem expor dados sensíveis em `people:read`.
5. Testar o acesso no papel correto (`client`, `salesman`, `employee` ou outro vínculo humano).

Uma mesma PF pode receber um usuário e participar de mais de um grupo por vínculos diferentes. Uma PJ pode ter muitos contatos com usuários, mas não tem um usuário próprio.

## Regras por tipo

### Pessoa física

1. O cadastro cria ou reutiliza um `People` PF.
2. A PF pode possuir `User`, mas isso é uma decisão do fluxo de acesso; cadastro cadastral e autenticação são coisas separadas.
3. A tela de PF **não exibe aba de contatos**. Uma PF pode ser o contato de uma PJ, mas não possui contatos subordinados no sentido empresarial.
4. Para ser funcionário, gestor ou vendedor, a PF recebe o vínculo correspondente com a empresa.

### Pessoa jurídica

1. O cadastro cria ou reutiliza um `People` PJ.
2. A PJ **não possui cadastro de usuário próprio**. Não criar `User` para a empresa.
3. A PJ pode possuir contatos: cada contato é uma PF separada, com vínculo para a PJ.
4. O contato pode ter `User` próprio. A autenticação representa a pessoa física do contato, nunca a PJ.
5. A tela de PJ exibe a área/aba de contatos; a tela de PF não.

### Vendedores — fluxo diferente

O vendedor não deve ser tratado como cliente, funcionário ou contato apenas porque também é uma pessoa PF. O fluxo tem duas relações independentes:

* `salesman`: PF que trabalha para a empresa e pode receber clientes.
* `sellers-client`: relação comercial entre o vendedor e o cliente da empresa.

Ao criar um vínculo `client`, a API verifica se o cliente já tem vendedor daquela empresa. Se não tiver, usa o vendedor autenticado quando ele próprio é vendedor; caso contrário, aplica a estratégia configurada (`random`, `round_robin`, `least_clients` ou `last_received`). A API então cria `sellers-client` e pode gerar a notificação/tarefa comercial. A UI pode administrar vendedores e comissões somente no contexto autorizado de gestão; a proteção não depende da UI.

## Responsabilidade dos módulos

| Módulo | Responsabilidade |
| --- | --- |
| `ui-people` | Formulários cadastrais, perfil, empresas do usuário, contatos, documentos, endereços, mídias e seleção de contexto. |
| `api-platform-people` | `People`, `PeopleLink`, usuários relacionados, regras de acesso, persistência, soft-delete, contatos e serviços de vendedor/distribuição. |
| `ui-customers` | Detalhe de cliente/empresa, abas de usuários, contatos, funcionários, vendedores, franquias e comissões. |
| `ui-employee` | Operação de funcionários e dados de RH sobre uma PF já vinculada à empresa. |
| `ui-crm` | Oportunidades, tarefas, distribuição e consumo comercial do vínculo vendedor-cliente. |

## Sequência técnica resumida

1. A UI coleta os dados e envia `People` e seus recursos relacionados.
2. A API valida o contexto e grava o cadastro; contatos são pessoas PF e o vínculo PJ-contato é representado em `PeopleLink`.
3. A criação/alteração de usuário ocorre no fluxo de autenticação/conta para uma pessoa física, nunca para uma PJ.
4. Relações com empresas são persistidas como `PeopleLink`; papéis humanos, relações comerciais e `sellers-client` não devem ser misturados.
5. A leitura respeita `securityFilter`, empresa selecionada e grupos de serialização; soft-delete deixa o registro fora das listas operacionais.
6. A UI recarrega detalhe/listas e preserva o contexto da empresa.

## Casos que devem permanecer visíveis nos testes

* PF sem usuário e PF com usuário.
* PJ sem usuário, com contato PF sem usuário e com contato PF com usuário.
* PF sem aba de contatos e PJ com aba de contatos.
* Vendedor autenticado criando/assumindo cliente.
* Cliente criado sem vendedor autenticado, usando distribuição configurada.
* Cliente que já possui vendedor, sem duplicar `sellers-client`.
* Comissões e gestão de vendedores bloqueadas fora do contexto autorizado.
* Acesso e listas filtrados pela empresa correta.

## Código relacionado

* Backend: [api-platform-people](https://github.com/ControleOnline/api-platform-people) e [fluxo na wiki da API](https://github.com/ControleOnline/api-platform-people/wiki/Cadastro-de-Pessoas).
* Cliente/empresa: [ui-customers](https://github.com/ControleOnline/ui-customers/wiki).
* CRM/vendedor: [ui-crm](https://github.com/ControleOnline/ui-crm/wiki/Cliente-Vendedor-Vinculo-e-Permissoes).
* RH/funcionários: [ui-employee](https://github.com/ControleOnline/ui-employee/wiki).
