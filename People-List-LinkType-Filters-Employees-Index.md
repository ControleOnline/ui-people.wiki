# People list — filtros de `linkType` e `employees-index` (owners)

Documentação técnica da listagem genérica de pessoas (`People.js`) quando usada como **índice de colaboradores** (`employees-index`), incluindo inclusão de `owner` e o contrato dos filtros de tipo de vínculo.

Trilha de origem: [app-community#760](https://github.com/ControleOnline/app-community/issues/760).

## Como este módulo se encaixa

| Visão (`APP_TYPE`) | Uso neste fluxo |
| --- | --- |
| **MANAGER** | Rota `/employees-index` lista colaboradores da empresa ativa (`currentCompany`); filtros de tipo de vínculo (employee, owner, courier, …) controlam a consulta |
| **CRM** / outros | Podem reutilizar `People` com `context` diferente; o contrato de filtro `link.linkType` e o escopo por company são os mesmos |

- `ui-people` é o **dono** da página de lista (`People.js`), da normalização de contexto (`peopleContext.js`) e dos parâmetros de vínculo (`peopleLinkFilters.js`).
- `ui-customers` apenas **compõe** a rota de colaboradores (`src/react/pages/employees.js` → `buildEmployeesContext` → `<People />`).
- Backend de leitura: coleção de pessoas com filtro de `people_link` (`link.company` + `link.linkType`) em `api-platform-people` — esta página **não** redefine autorização nem criação/remoção de vínculos.

## Objetivo

Registrar:

1. como `employees-index` monta o contexto (tipos disponíveis, default, títulos);
2. como o filtro de tipo de vínculo dispara reconsulta;
3. por que `owner` precisa estar no `context` e no valor enviado em `link.linkType`;
4. distinção de navegação `companyId` (contexto empresa) vs `clientId` (contexto pessoa).

## Repositórios afetados

| Módulo | Papel no fluxo |
| --- | --- |
| `ui-people` | `People.js`, `peopleContext.js`, `peopleLinkFilters.js`, `MyCompaniesPage.js` (params de detalhe) |
| `ui-customers` | Wrapper `employees.js` / `buildEmployeesContext` |
| `app-community` | Rota `/employees-index`, pin dos submódulos |
| `api-platform-people` | Contrato de leitura `link.company` + `link.linkType` (inalterado no #760 quanto a authZ) |

## Regras de negócio (UI)

### Entrada — `employees-index`

Rota típica: `/employees-index` (MANAGER).

O wrapper em `ui-customers` monta o contexto assim (resumo):

```js
// buildEmployeesContext(route.params)
context: ['employee', 'owner', 'courier']   // ou override via route.params.context
defaultContext / selectedContext: 'employee' // ou selectedContext da rota
defaultPeopleType: 'J' (exceto courier → 'F')
modalTitleByType: { employee, owner, courier }
```

Consequências:

- `buildPeopleContextConfig` expõe `availableTypes` com **owner incluído**.
- `hasTypeFilter === true` (mais de um tipo) → DefaultTable mostra o seletor/filtro de `link.linkType`.
- Sem `owner` no array de contexto, a UI **não** oferece o chip/filtro e a listagem default não pede esse tipo.

### Parâmetros de leitura

`buildPeopleLinkRequestParams({ currentCompany, selectedLinkType })`:

| Param | Origem | Observação |
| --- | --- | --- |
| `link.company` | IRI de `currentCompany` (`/people/{id}`) | Escopo de tenant/company; **não** listar vínculos de outra empresa |
| `link.linkType` | `selectedLinkType` normalizado (minúsculo) | Valor escalar do tipo ativo (ex.: `owner`, `employee`) |

Montagem do filtro de colunas da tabela:

- coluna `link.linkType` usa `contextConfig.options` / tipos disponíveis;
- mudança no filtro chama `handleLinkTypeFiltersChange`.

### Normalização do valor do filtro (#760)

O controle de filtro (DefaultTable / chips) pode devolver o valor como:

- string (`'owner'`);
- objeto `{ value: 'owner' }`;
- array (`['owner']`).

`handleLinkTypeFiltersChange` **deve** extrair o escalar antes de normalizar:

```text
raw = nextFilters['link.linkType']
selectedValue = Array.isArray(raw) ? raw[0] : (raw?.value ?? raw)
nextLinkType = normalizePeopleContextType(selectedValue) || defaultType
```

Só então:

1. `setSelectedLinkType` se o tipo estiver em `availableTypes`;
2. a dependência de `selectedLinkType` reconstroi os params e **dispara nova busca**.

Sem essa normalização, clicar no filtro de tipo não atualizava `selectedLinkType` → a tabela não reconsultava e owners podiam ficar invisíveis mesmo com chip “Proprietário”.

### Inclusão de owners

Owners aparecem quando **todas** as condições abaixo são verdadeiras:

1. `owner` está em `context` / `availableTypes` (wrapper `employees.js` já inclui);
2. o filtro ativo é `owner` **ou** a consulta default do contexto cobre esse tipo conforme o contrato da API usada pela store;
3. existe `people_link` com `linkType=owner` para a `currentCompany` do usuário;
4. o payload da API retorna a pessoa no escopo da company (sem vazamento cross-company).

### Navegação para detalhe — `companyId` vs `clientId` (#760)

Ao abrir o detalhe a partir de listas de **empresa** (`MyCompaniesPage` / contexto company):

- preferir **`companyId`** nos params da rota de detalhe;
- **não** forçar `clientId` quando o destino é detalhe de pessoa jurídica no papel de company.

Em `People.js`, ao montar `detailsRouteParams`:

- se `baseParams.companyId` existir → usar `companyId` e remover `clientId`;
- caso contrário → manter `clientId` (fluxo de pessoa/cliente).

Isso alinha a seed da tela de detalhe com o contexto real (empresa vs pessoa) e evita first-paint inconsistente.

## Fluxo resumido

```mermaid
flowchart TD
  A[employees-index] --> B[buildEmployeesContext]
  B --> C["People context: employee, owner, courier"]
  C --> D[buildPeopleContextConfig]
  D --> E[DefaultTable + filtro link.linkType]
  E -->|click filtro| F[handleLinkTypeFiltersChange]
  F --> G[normaliza array/objeto → escalar]
  G --> H[setSelectedLinkType]
  H --> I[buildPeopleLinkRequestParams]
  I --> J["GET people? link.company + link.linkType"]
  J --> K[Tabela atualizada / loading / vazio / erro]
```

## Modularização

| Artefato | Responsabilidade |
| --- | --- |
| `ui-customers/.../employees.js` | Monta `context` da rota colaboradores; **não** implementa fetch |
| `ui-people/.../People.js` | Lista, estado `selectedLinkType`, handlers de filtro, navegação |
| `ui-people/.../peopleContext.js` | Único ponto de normalização de tipos/labels/default |
| `ui-people/.../peopleLinkFilters.js` | IRI company, `buildPeopleLinkRequestParams`, `HUMAN_COMPANY_LINK_TYPES` |
| `ui-people/.../MyCompaniesPage.js` | Params de detalhe com `companyId` no contexto empresa |

Não espalhar parsing de valor de filtro (`array` / `{value}`) fora de `handleLinkTypeFiltersChange` / helpers de people.

## Estados de UI preservados

- **Loading**: enquanto a store de people busca com os novos params.
- **Vazio**: resposta sem itens para o `linkType` + company atuais.
- **Erro**: falha de rede/API continua no mesmo caminho da lista genérica.
- **Paginação / busca textual**: independentes do filtro de tipo; não devem ser resetadas de forma destrutiva além do contrato já usado por `People`.

## Fora de escopo (documentado por contraste)

- Alterar regras de autorização de `people_link`.
- Criar ou remover vínculos (aba Colaboradores no Client Details — ver [Client-Details-EmployeesTab-Refresh](https://github.com/ControleOnline/ui-customers/wiki/Client-Details-EmployeesTab-Refresh)).
- Inventar parâmetros de API além de `link.company` / `link.linkType`.

## Referências

- Issue: https://github.com/ControleOnline/app-community/issues/760
- Commits de entrega (master): `ui-people@13294c43`, pin `app-community@f35c5c2` (e intermediários `d4d5d776` / `e729fa44`)
- Home deste módulo: [Home](Home)
- Regras de vínculo: [Regras-de-Negocio](Regras-de-Negocio)
- App-Home: https://github.com/ControleOnline/app-community/wiki
