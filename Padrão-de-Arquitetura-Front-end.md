> **PAD-FE-01** · Versão 1.2 · 20/10/2026 · Maria Eduarda Messias

## 1. Sobre este documento

Define a arquitetura padrão do front-end de todos os sites desenvolvidos: tecnologias, estrutura de pastas, regras entre camadas, nomes, design system, comunicação com a API, testes e fluxo de trabalho. Quem conhece um projeto entende qualquer outro em minutos, e o que foi resolvido uma vez é reaproveitado.

> Vale só para o front-end. O back-end é definido por outra pessoa; o ponto de contato entre os dois está na seção "Contrato com o back-end". Nos exemplos, &lt;área&gt; e &lt;Item&gt; são marcadores: cada sistema troca pelos nomes do seu próprio negócio.

## 2. Como aplicar este padrão

Este documento define a FORMA de organizar qualquer front-end, não uma lista de peças que todo sistema precisa ter. Cada sistema tem o tamanho que o seu negócio pede: um site institucional pode ter três componentes; um sistema de gestão, dezenas. A arquitetura é a mesma nos dois.

| Fixo em todo projeto (regra) | Adaptável a cada projeto (exemplo) |
| --- | --- |
| Separar por funcionalidade (features) | Quais features existem |
| Peças reutilizáveis em components/ui e components/domain | Quais componentes existem em cada uma |
| Visual só por tokens do tema | Nomes, cores, fontes e quantidade de tokens |
| Toda chamada à API por lib/api | Quais rotas e tipos existem |
| Regras entre camadas (importações só descem) | Grupos de rotas em app/ (área logada, páginas públicas…) |
| Convenções de nomes, testes, lint e commits | Bibliotecas de apoio (datas, ícones, PDF, gráficos) |

Os nomes das áreas, páginas, pastas de feature, rotas e tipos vêm do vocabulário de cada sistema. Uma loja terá produtos e pedidos; uma escola, alunos e turmas; uma clínica, pacientes e agenda. O padrão define onde cada coisa fica e como o nome é escrito, nunca qual é o nome.

> Regra para pessoas e para IAs: nomes de componentes, pastas, tokens, bibliotecas e rotas citados neste documento são EXEMPLOS do projeto de referência. Não crie nada só porque aparece aqui. Crie uma peça quando o sistema precisar dela, seguindo as regras de onde ela fica e de como se chama.

- Antes de criar uma peça, procure se já existe uma que resolva (ou que resolva com uma variante nova).
- Comece pequeno: o projeto ganha componentes, tokens e pastas conforme as telas pedem.
- Se o projeto precisar de algo que este padrão não prevê, siga os princípios e registre a decisão (ADR).

## 3. Princípios

- Organizado por funcionalidade, não por tipo de arquivo: tudo de uma área do sistema fica em features/&lt;área&gt;.
- Uma peça, um lugar: botão, modal, tabela, campo e paginação existem uma única vez em components/ui e são usados no site inteiro. Nunca copiar e colar uma variação.
- Nenhum valor solto no código: cores, espaçamentos, fontes e tamanhos vêm do tema (tokens); rótulos repetidos vêm de um arquivo de rótulos.
- A tela não fala direto com a API: toda chamada passa pelo cliente HTTP e pela lista de endpoints tipada.
- O front esconde, o back proíbe: esconder um botão sem permissão é conveniência; a regra de segurança vale no servidor.
- TypeScript estrito, sem any. Se o tipo não existe, cria-se o tipo.
- Acessível e responsivo desde o começo: teclado, leitor de tela e celular não são etapa final.
- Nada entra sem passar no lint, no typecheck e nos testes.

## 4. Stack padrão

Todas as peças são gratuitas e de código aberto. A base (Next.js, React, TypeScript, styled-components, TanStack Query, Vitest, ESLint e Prettier) vale para todo projeto. As demais entram só quando o sistema precisa delas: um site sem formulários não instala React Hook Form. As versões são as do projeto de referência em outubro de 2026; num projeto novo, use a versão estável mais recente da mesma linha.

| Peça | Versão | Uso | Para quê |
| --- | --- | --- | --- |
| Next.js (App Router) | 16.4 | Base | Rotas, renderização e build |
| React | 19.3 | Base | Interface em componentes |
| TypeScript (strict) | 5.9 | Base | Tipos em todo o código |
| styled-components | 6.6 | Base | Estilos com tema (tokens) |
| TanStack Query | 5 | Base* | Dados da API: cache, carregamento, erro e recarga |
| Vitest + Testing Library | 5 / 16 | Base | Testes de funções e de componentes |
| ESLint + Prettier | 9 / 3 | Base | Regras de código e formatação automática |
| React Hook Form + Zod | 7 / 4 | Se precisar | Formulários e validação |
| date-fns | 4 | Se precisar | Datas em português |
| lucide-react | 1 | Se precisar | Ícones (um só conjunto no site) |

> (*) Site sem API (só páginas estáticas) não precisa de TanStack Query. Fora do padrão sem uma decisão escrita (ADR) com o motivo: outra biblioteca de componentes visuais (MUI, Chakra), outro estado global (Redux, Zustand), Tailwind junto com styled-components, axios (o fetch nativo basta).

Scripts que todo projeto tem no package.json: dev, build, lint, typecheck, format, format:check, test e verify, que roda todos os outros em sequência e decide se algo pode entrar.

## 5. Estrutura de pastas

A árvore abaixo é a do projeto de referência. O que é fixo são as pastas de primeiro nível (app, features, components/ui, components/domain, lib, styles, test) e o papel de cada uma. O que existe dentro delas depende do sistema: grupos de rotas, features, componentes e arquivos de lib só são criados quando o projeto precisa.

```
src/
├─ app/                 Rotas do Next.js (cada page.tsx só chama uma feature)
│  ├─ (auth)/           Ex.: entrar, esqueci a senha (se o site tem login)
│  ├─ (app)/            Ex.: área logada com menu e guarda de sessão
│  ├─ (public)/         Ex.: páginas abertas (termos, privacidade)
│  ├─ layout.tsx        HTML raiz, fontes, metadados
│  └─ providers.tsx     Tema, TanStack Query, avisos e modais globais
├─ features/            Uma pasta por área do negócio
│  └─ <área>/           <Área>Page.tsx, <Item>Form.tsx, <Área>Page.test.tsx
├─ components/
│  ├─ ui/               Peças genéricas que o projeto usa (ex.: Button, Modal)
│  └─ domain/           Peças do negócio usadas por várias features (se houver)
├─ lib/
│  ├─ api/              client.ts, endpoints.ts, types.ts
│  └─ …                 Ex.: format.ts, labels.ts, permissions.ts (se houver)
├─ styles/              tokens.ts, theme.ts, GlobalStyle.ts
├─ assets/ e fonts/     Imagens e fontes importadas pelo código
├─ test/                render.tsx (render com tema e provedores)
└─ proxy.ts             Redireciona quem não tem sessão
```

| Pasta | Pode conter | Não pode conter |
| --- | --- | --- |
| app/ | Rotas, layouts, metadados | Regra de negócio, chamadas à API, estilos grandes |
| features/&lt;nome&gt;/ | Telas, formulários e hooks daquela área | Peças que outra feature também usa |
| components/ui/ | Peças visuais genéricas | Chamada à API ou palavra do negócio |
| components/domain/ | Peças do negócio compartilhadas | Telas inteiras |
| lib/ | Funções puras, cliente HTTP, tipos | Componentes visuais |
| styles/ | Tokens, tema, estilos globais | Estilo de uma tela específica |

Uma peça nasce dentro da feature. Se uma segunda feature precisar dela, sobe para components/domain. Se não depende do negócio, vai para components/ui.

## 6. Regras entre camadas

As importações só descem: uma camada usa as de baixo, nunca as de cima nem as do lado. É isso que permite copiar components/ui e lib inteiros para um site novo.

```
app/  (Rotas e layouts)
   ↓
features/  (Telas e hooks de cada área)
   ↓
components/domain/  (Peças do negócio)
   ↓
components/ui/  (Peças genéricas)
```

- lib/ e styles/ são usados por todas as camadas e não importam nenhuma delas.
- Uma feature não importa outra feature: o que duas usam sobe para components/domain ou lib.
- components/ui não importa nada do negócio: nem features, nem components/domain, nem lib/api.
- Recomendado: conferir a regra pelo ESLint (no-restricted-imports).

## 7. Nomes e código

O código (variáveis, funções, arquivos) fica em inglês; tudo que o usuário lê, comentários e documentação ficam em português. Rotas ficam em português, porque aparecem para o usuário.

| O quê | Padrão | Exemplo |
| --- | --- | --- |
| Componente e seu arquivo | PascalCase | &lt;Item&gt;Form.tsx |
| Tela de uma feature | &lt;Área&gt;Page | &lt;Área&gt;Page.tsx |
| Hook | use + camelCase | use&lt;Item&gt;List |
| Função e arquivo de funções | camelCase | format.ts, formatMoney() |
| Tipo e interface | PascalCase, sem prefixo I | &lt;Item&gt;, &lt;Item&gt;Input |
| Constante fixa | UPPER_SNAKE_CASE | PAGE_SIZE |
| Prop de estilo | prefixo $ | $tone, $compact |
| Pasta de feature | minúsculas, inglês | features/&lt;área&gt; |
| Rota | minúsculas, português, hífen | /&lt;nome-da-pagina&gt; |
| Teste | mesmo nome + .test | format.test.ts |
| Chave de consulta | array, do geral ao específico | ["&lt;itens&gt;", "list", filtro] |

- Um componente principal por arquivo; peças pequenas usadas só ali ficam abaixo dele. Estilos no fim do arquivo.
- Importações com o atalho @/, nunca ../../../.
- Exportações nomeadas; export default só onde o Next.js exige (page.tsx, layout.tsx).
- Comentário explica o porquê. Funções e componentes públicos têm uma linha /** … */ dizendo para que servem.
- Sem console.log, código comentado ou any no repositório.

## 8. Design system

O visual de cada site é definido em um só lugar: os tokens em styles/tokens.ts. Trocar a marca de um cliente é trocar os tokens; nenhum componente muda. Os GRUPOS abaixo são a regra; os nomes e valores são os do projeto de referência e mudam conforme a identidade de cada site.

| Grupo | Exemplo de nomes | Regra |
| --- | --- | --- |
| Cores | primary, primaryHover, primarySoft, text, textMuted, surface, border, danger, success, warning, info | Pelo papel, nunca pela cor |
| Fontes | display (títulos), body (textos) | Gratuitas, pelo next/font |
| Tamanhos de texto | xs, sm, md, base, lg, xl, 2xl, 3xl | Escala fixa, nada solto |
| Espaçamentos | space[1] a space[12] (múltiplos de 4 px) | Só pela escala |
| Raios e sombras | radii.sm a radii.xl, radii.pill, shadows.focus | Iguais em todo o site |
| Camadas | sidebar 100, dropdown 200, modal 300, toast 400 | Nada de z-index 9999 |
| Pontos de quebra | sm 480, md 768, lg 1024, xl 1280 | Celular primeiro |

### Componentes (components/ui)

Não existe uma lista obrigatória de componentes. Cada projeto cria os que as suas telas usam, e só esses. O que é obrigatório é COMO eles são feitos:

- Uma peça para cada função, reutilizada no site inteiro; variantes por prop (ex.: variant="primary" ou "outline"), nunca uma cópia para cada caso.
- Todo estado previsto: carregando, vazio, erro, desabilitado.
- Em components/ui só entra o que não depende do negócio; o que depende vai para components/domain.
- Antes de criar, procure um existente; se ele quase serve, acrescente uma variante.

> Exemplos do projeto de referência (um sistema de gestão grande): Button, IconButton, TextField, SelectField, Modal, ConfirmDialog, Alert, Toast, DataTable, Pagination, Tabs, Badge, Card, EmptyState, ErrorState. Um site institucional pode precisar só de Button, Card e um campo de contato.

### Acessibilidade e responsividade

- Tudo funciona só com o teclado, com foco visível; contraste mínimo de 4,5:1.
- Campo sempre com label; botão só de ícone sempre com aria-label.
- Modais prendem o foco, fecham com Esc e devolvem o foco a quem abriu.
- Toda tela testada em 375, 768 e 1440 px; tabelas largas viram cartões no celular e o menu vira gaveta.

## 9. Comunicação com a API

Toda conversa com o back-end passa por três arquivos em lib/api, e as telas usam só hooks do TanStack Query. Nenhum componente chama fetch diretamente. O código abaixo é um exemplo; as rotas e os tipos são os da API de cada projeto.

| Arquivo | Responsabilidade |
| --- | --- |
| client.ts | Único lugar que chama fetch: endereço, cookies, token CSRF e conversão de erro em ApiError (status, code, mensagem, erros por campo) |
| endpoints.ts | Objeto api com todas as rotas, agrupadas por área (api.&lt;área&gt;.list), cada uma tipada |
| types.ts | Tipos do que a API envia e recebe, iguais ao contrato do back-end |

```ts
// endpoints.ts  (troque items/Item pelo recurso do seu sistema)
export const api = {
  items: {
    list: (f: ItemFilter) => apiFetch<Page<Item>>(`/api/v1/items${qs(f)}`),
    create: (body: ItemInput) => apiPost<Item>("/api/v1/items", body),
  },
};

// Na feature
const items = useQuery({ queryKey: ["items", f], queryFn: () => api.items.list(f) });
const save = useAction(api.items.create, {
  success: "Cadastro salvo com sucesso!",
  invalidate: [["items"]],
});
```

- Leitura = useQuery. Ação (salvar, excluir, mudar status) = useAction: aviso de sucesso, tratamento de erro e atualização das consultas afetadas.
- Toda consulta trata na tela: carregando, erro (com "Tentar novamente") e vazio.
- Erro 4xx não é repetido automaticamente; erro de rede ou 5xx é repetido até 3 vezes.
- Erro com campos aparece embaixo de cada campo; erro de regra em janela de aviso; sessão expirada leva ao login.
- Datas trafegam em ISO-8601 e são formatadas só na tela. Listas grandes são paginadas no servidor.

## 10. Estado e formulários

Cada tipo de informação tem um único dono. Escolher o lugar errado é a causa mais comum de tela desatualizada.

| Informação | Onde fica | Exemplo |
| --- | --- | --- |
| Dados da API | TanStack Query (cache) | Lista vinda do servidor |
| Estado da tela | useState no componente | Modal aberto, aba ativa |
| Estado que vai no link | Parâmetros da URL | Filtro e página da lista |
| Preferência no navegador | localStorage com try/catch | Menu recolhido |
| Usado por várias telas, fora da API | React Context, com parcimônia | Tema, avisos globais |

- Nunca copiar dados da API para um useState para depois editar; nada de estado global para o que já está no cache.
- Formulários com React Hook Form + um esquema Zod; o tipo dos campos vem do esquema.
- A validação que vale é a do back-end; os erros dele aparecem nos mesmos campos.
- Botão de enviar mostra carregamento e não aceita duplo clique; modal alterado pergunta antes de descartar.

## 11. Autenticação, permissões e segurança

O front nunca guarda senha nem token de acesso: a sessão fica num cookie httpOnly criado pelo back-end, que o JavaScript não lê.

- useMe() traz o usuário logado e as permissões; o layout da área logada leva ao login quem não tem sessão, guardando a página de destino.
- Resposta 401 leva ao login; sair limpa todo o cache.
- Permissões em lib/permissions.ts, com os mesmos nomes do back-end; useCan() decide o que aparece. A proteção real é o back-end recusar (403).
- Nenhum segredo no front: tudo em NEXT_PUBLIC_* ou no código do navegador é público.
- Sem dangerouslySetInnerHTML com conteúdo do usuário; dados pessoais nunca na URL nem em console.log.
- Links externos com rel="noopener noreferrer"; links do usuário só se forem https://.
- Cabeçalhos de segurança (CSP, X-Frame-Options, Referrer-Policy) no next.config.ts; npm audit antes de cada entrega.

## 12. Testes e qualidade

Nada entra no repositório sem npm run verify verde: lint sem avisos, formatação, tipos, testes e build.

| O que testar | Como | Exemplo |
| --- | --- | --- |
| Funções de lib/ | Vitest, entrada e saída | Formatar data ou dinheiro |
| Componentes de components/ui | Testing Library | Paginação, seleção pelo teclado |
| Fluxos de cada feature | Testing Library, API simulada | Erro do servidor no campo certo |
| Jornadas completas (opcional) | Playwright | Entrar, cadastrar, sair |

- O teste fica ao lado do arquivo testado; testa o comportamento, não detalhes internos.
- Elementos buscados como a pessoa os encontra: getByRole, getByLabelText.
- Todo bug corrigido ganha um teste que falharia sem a correção.
- CI no GitHub Actions roda o verify a cada envio.

## 13. Git e commits

A main está sempre funcionando. Trabalhando sozinha, o commit vai direto para a main depois do verify verde. Com mais gente, cada trabalho vai num ramo e entra por Pull Request depois do CI verde.

| Prefixo | Quando usar | Exemplo |
| --- | --- | --- |
| feat: | Funcionalidade nova | feat: filtro por data na listagem |
| fix: | Correção de erro | fix: data exibida no fuso local |
| style: | Só visual | style: abas sem barra de rolagem |
| refactor: | Reorganização sem mudar comportamento | refactor: extrai DataTable |
| test: | Só testes | test: casos de formatação |
| docs: | Só documentação | docs: guia de ambiente local |
| chore: | Ferramentas, dependências | chore: atualiza Next.js |

- Mensagem em português, no presente, curta; um commit = uma mudança com sentido.
- Nunca no repositório: .env, senhas, node_modules, build. O .env.example mostra as variáveis com valores de exemplo.

## 14. Contrato com o back-end

Como o back-end é definido por outra pessoa, estes pontos são combinados por escrito antes de começar cada projeto.

| Ponto | O que o front espera |
| --- | --- |
| Documentação | OpenAPI (Swagger) sempre atualizado; types.ts segue ele |
| Rotas | Prefixo com versão (/api/v1/...), plural, JSON em camelCase |
| Autenticação | Sessão em cookie httpOnly + CSRF; rota que devolve o usuário logado e as permissões |
| Erros | Um formato só (Problem Details): status, code estável, detail em português, fieldErrors |
| Códigos HTTP | 400 inválido, 401 sem sessão, 403 sem permissão, 404, 409 conflito, 422 regra de negócio |
| Paginação | page e size no pedido; items, page, totalPages, totalItems na resposta |
| Datas e dinheiro | ISO-8601 (UTC para data e hora, AAAA-MM-DD para data); dinheiro decimal com 2 casas |
| Permissões | Nomes estáveis (&lt;área&gt;:read, &lt;área&gt;:write) compartilhados com o front |
| Ambiente local | Back-end sobe com um comando (Docker), com dados fictícios |

> Mudança no contrato é avisada antes e entra numa versão nova da rota, sem quebrar a anterior.

## 15. Checklists

### Ao iniciar um site novo

- [ ] Criar o projeto Next.js com TypeScript estrito e o atalho @/.
- [ ] Criar as pastas de primeiro nível e só os arquivos que o projeto vai usar (pode reaproveitar os de outro projeto, adaptando).
- [ ] Definir os tokens (cores, fontes, logo) da marca do cliente.
- [ ] Configurar ESLint, Prettier, Vitest e os scripts, incluindo verify.
- [ ] Criar .env.example e .gitignore; combinar o contrato com o back-end; configurar o CI.
- [ ] Escrever o README: como rodar, variáveis e contas de teste.

### Antes de cada entrega

- [ ] npm run verify verde.
- [ ] Tela testada em 375, 768 e 1440 px e usada só com o teclado.
- [ ] Carregando, vazio e erro aparecem certo.
- [ ] Cores e espaços vindos do tema; nada duplicado do que já existe em components/ui.
- [ ] Nenhuma peça criada sem uso no projeto.
- [ ] Botões e menus respeitam as permissões.
- [ ] Nenhum segredo, console.log ou any; commit com o prefixo certo.

## 16. Histórico de versões

- 1.0 — 20/10/2026 — Criação do documento — Maria Eduarda Messias
- 1.1 — 20/10/2026 — Separação entre regra fixa e exemplo; padrão adaptável a cada sistema — Maria Eduarda Messias
- 1.2 — 20/10/2026 — Exemplos genéricos: nomes de áreas, páginas e rotas vêm de cada sistema — Maria Eduarda Messias