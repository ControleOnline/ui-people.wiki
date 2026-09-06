# Cadastro de Pessoas, Contatos, Usuários e Vendedores

Documentação técnica do **fluxo completo de cadastro de pessoas** nos módulos `ui-people` e `api-platform-people`, incluindo fluxos cruzados de empresas, contatos, usuários, clientes, funcionários e vendedores.

**Issue de origem:** [ui-people#16](https://github.com/ControleOnline/ui-people/issues/16)

## Objetivo

Registrar regras de negócio, contratos de API/UI, encaixe por visão (`APP_TYPE`) e pontos de código canônicos para o ciclo de vida de `People` / `PeopleLink` e dos vínculos comerciais e humanos.

## Repositórios e papéis

| Módulo | Papel no fluxo |
| --- | --- |
| **ui-people** | Listagem (`People`), criação (`AddCompanyModal`), perfil (`Profile`), My Companies, stores `people` / `people_link` / emails / phones / documents |
| **api-platform-people** | Entidades `People` / `PeopleLink`, `PeopleService`, `PeopleLinkService`, `SalesmanService`, `SalesmanDistributionService`, auto-cadastro |
| **ui-customers** | Client Details: abas por PF/PJ (General, Contacts, Users, Sellers, Employees, …) |
| **ui-crm** | Entrada comercial e handoff para detalhe / vendedor |
| **api-platform-users** | Criação e gestão de `User` vinculado a pessoa física |

## Regras obrigatórias (negócio)

1. **Pessoa jurídica (`peopleType = J`) não possui usuário próprio.**  
   Conta de login não é criada diretamente na PJ. Acesso operacional passa por **pessoas físicas** vinculadas (contatos / colaboradores) que tenham `User`.
2. **Pessoa jurídica pode ter contatos**, que são **pessoas físicas** (`peopleType = F`) ligadas via `PeopleLink` (ex.: `employee`, `owner`, `manager`, …) à empresa.
3. **O contato (PF) pode ter usuário próprio.**  
   Aba **Usuários** no detalhe da PF (`UsersTab` em `ui-customers`) cria/edita `User` com vínculo `people` em IRI.
4. **Pessoa física não possui aba de contatos.**  
   Em Client Details, `buildClientTabDefs` só inclui a chave `contacts` quando `isPessoaJuridica === true`.
5. **Vendedor** segue fluxo específico de `salesman` e `sellers-client`, com distribuição e permissões próprias (ver [Cliente × Vendedor](https://github.com/ControleOnline/api-platform-people/wiki/Cliente-Vendedor-Vinculo-e-Permissoes)).

## Modelo mental

```mermaid
flowchart TD
  subgraph PJ["Pessoa Jurídica (J)"]
    Company[People company]
    ContactsTab[Aba Contatos]
    SellersTab[Aba Vendedores / sellers-client]
  end

  subgraph PF["Pessoa Física (F)"]
    Person[People person]
    UsersTab[Aba Usuários]
    NoContacts[Sem aba Contatos]
  end

  Company -->|PeopleLink HUMAN/COMERCIAL| Person
  Person -->|User.people IRI| User[(User login)]
  Company -.->|não possui| User
  Person -->|linkType salesman| SalesmanLink[PeopleLink salesman]
  SalesmanLink -->|sellers-client| ClientLink[PeopleLink sellers-client]
```

## Tipos de pessoa e de vínculo

### `peopleType`

| Código | Significado | Documento típico |
| --- | --- | --- |
| `F` | Pessoa física | CPF |
| `J` | Pessoa jurídica | CNPJ |

Campo em `People`. UI e abas de detalhe mudam com esse valor.

### `PeopleLink.linkType` (principais)

Constantes em `PeopleLink` (`api-platform-people`):

| Grupo | linkTypes |
| --- | --- |
| **HUMAN_LINK** | `employee`, `owner`, `director`, `manager`, `admin`, `salesman`, `after-sales`, `courier` |
| **COMMERCIAL / PANEL** | `client`, `provider`, `franchisee`, `filial` |
| **Vendedor ↔ cliente** | `sellers-client` (além de `salesman` no vendedor) |

`PeopleLink.API_ROLE_MAP` mapeia linkType → role Symfony (`ROLE_SALESMAN`, `ROLE_CLIENT`, …).

## Fluxos de cadastro

### 1. Criação de empresa / pessoa na listagem (`ui-people`)

- Página `People` + modal `AddCompanyModal`.
- Helpers: `addCompanyFormHelpers.js`, `companyLinkedContact.js`, `peopleContext.js`.
- Contexto (`context` / `linkType`) define se o cadastro é cliente, colaborador, franquia, etc.
- **PJ com contato vinculado na criação:** seção `AddCompanyLinkedContactSection` grava PF + e-mail/telefone e `PeopleLink` humano na empresa.
- Backend: `POST /people` (e links). Em `PeopleService::prePersist`, payload com `linkType` + `company` força `enabled = true` para o novo contato aparecer em listagens de contatos (filtro operacional).

### 2. Contatos na PJ (Client Details)

- Aba **Contatos** só em PJ (`ui-customers` → `buildClientTabDefs`).
- Contatos são PF com `PeopleLink` para a company.
- Comunicação (e-mail/telefone) via stores `emails` / `phones` com `people` IRI da PF.

### 3. Usuário na PF

- Aba **Usuários** em PF (`UsersTab`).
- Contrato: criar usuário com `people` em **IRI** (`/people/{id}`), nunca só id solto sem IRI quando a API espera recurso.
- Documentação dedicada: [Client Details — Criar Usuário](https://github.com/ControleOnline/ui-customers/wiki/Client-Details-Criar-Usuario).
- Backend users: `api-platform-users` (fora deste módulo, mas parte do fluxo).

### 4. Colaboradores / employees-index (MANAGER)

- Rota listagem com contexto `employee` + `owner` + `courier`.
- Filtros `link.linkType` e escopo `link.company` = currentCompany.  
  Ver [People-List-LinkType-Filters-Employees-Index](People-List-LinkType-Filters-Employees-Index).

### 5. Vendedor e `sellers-client`

| Serviço | Responsabilidade |
| --- | --- |
| `SalesmanService` | Ao criar `PeopleLink` `client` sem vendedor, cria `sellers-client` (vendedor logado ou distribuição) |
| `SalesmanDistributionService` | Estratégias: `random`, `round_robin`, `least_clients`, … (config empresa) |
| `PeopleLinkService` | `securityFilter`, guards de escrita; comissão só para quem pode gerir |

Página canônica API: [Cliente-Vendedor-Vinculo-e-Permissoes](https://github.com/ControleOnline/api-platform-people/wiki/Cliente-Vendedor-Vinculo-e-Permissoes)  
CRM: [ui-crm wiki](https://github.com/ControleOnline/ui-crm/wiki/Cliente-Vendedor-Vinculo-e-Permissoes)  
UI detalhe: [ui-customers wiki](https://github.com/ControleOnline/ui-customers/wiki/Cliente-Vendedor-Vinculo-e-Permissoes)

### 6. Auto-cadastro público

- `POST /create-account` (PUBLIC_ACCESS) → `AccountRegistrationService`.  
  Ver [Auto-cadastro-Create-Account](https://github.com/ControleOnline/api-platform-people/wiki/Auto-cadastro-Create-Account).

## Abas Client Details (resumo PF × PJ)

Fonte: `ui-customers` `buildClientTabDefs`.

| Aba | PF (`F`) | PJ (`J`) |
| --- | --- | --- |
| general | sim | sim |
| fiscal | não | sim |
| media | sim | sim |
| users | sim | não (nesta montagem) |
| sellers | não | sim |
| franchise | não | sim |
| contacts | **não** | **sim** |
| products | se provider | se provider |
| contracts | sim | sim |

## Encaixe por `APP_TYPE`

| Visão | Uso típico deste fluxo |
| --- | --- |
| **MANAGER** | Cadastro administrativo de pessoas, colaboradores (`employees-index`), My Companies, detalhe completo |
| **CRM** | Clientes, contatos comerciais, vendedores e `sellers-client` |
| **POS / SHOP / outros** | Identificação de pessoa/cliente; não concentram gestão estrutural de vínculos HUMAN_LINK |

Referência de fronteiras: [MODOS_OPERACAO.md](https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md).

`ui-people` **não** deve assumir enforcement de comissão ou distribuição de vendedor — isso é **API** (`PeopleLinkService` / `Salesman*`).

## Pontos de código (referência)

### ui-people

| Área | Arquivos |
| --- | --- |
| Listagem / criação | `src/react/pages/People.js`, `src/react/components/AddCompanyModal.js`, `AddCompanyLinkedContactSection.js` |
| Contato na criação PJ | `src/react/utils/companyLinkedContact.js`, `addCompanyFormHelpers.js` |
| Contexto / filtros | `src/react/utils/peopleContext.js`, `peopleLinkFilters.js` |
| Store | `src/store/people/`, `src/store/people_link/` |

### api-platform-people

| Área | Arquivos |
| --- | --- |
| Entidades | `src/Entity/People.php`, `src/Entity/PeopleLink.php` |
| Serviços | `src/Service/PeopleService.php`, `PeopleLinkService.php`, `SalesmanService.php`, `SalesmanDistributionService.php`, `AccountRegistrationService.php` |
| Segurança de listagem | `src/Doctrine/Extension/PeopleSecurityExtension.php`, `PeopleActiveConstraint` |

Comentário de ponte sugerido no topo dos arquivos acima (inglês, uma linha):

```text
// Technical wiki: https://github.com/ControleOnline/ui-people/wiki/Cadastro-de-Pessoas-Contatos-Usuarios-e-Vendedores
```

(API: URL da wiki `api-platform-people` da página espelho abaixo.)

## Páginas relacionadas

| Página | Módulo |
| --- | --- |
| [Regras-de-Negocio](Regras-de-Negocio) | ui-people |
| [People-List-LinkType-Filters-Employees-Index](People-List-LinkType-Filters-Employees-Index) | ui-people |
| [Cliente-Vendedor-Vinculo-e-Permissoes](https://github.com/ControleOnline/api-platform-people/wiki/Cliente-Vendedor-Vinculo-e-Permissoes) | api-platform-people |
| [Auto-cadastro-Create-Account](https://github.com/ControleOnline/api-platform-people/wiki/Auto-cadastro-Create-Account) | api-platform-people |
| [Client-Details-Abas-Navegacao](https://github.com/ControleOnline/ui-customers/wiki/Client-Details-Abas-Navegacao) | ui-customers |
| [Client-Details-Criar-Usuario](https://github.com/ControleOnline/ui-customers/wiki/Client-Details-Criar-Usuario) | ui-customers |
| [Client-Details-EmployeesTab-Refresh](https://github.com/ControleOnline/ui-customers/wiki/Client-Details-EmployeesTab-Refresh) | ui-customers |

## Cópia versionada

Espelho sugerido: `docs/technical/Cadastro-de-Pessoas-Contatos-Usuarios-e-Vendedores.md` (quando houver PR de docs no Git).
