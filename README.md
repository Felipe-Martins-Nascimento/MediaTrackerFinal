# Media Tracker

Aplicativo Android para acompanhar o que estou lendo e assistindo: **livros, filmes e séries**.
Cada item tem progresso (páginas, minutos ou episódios), nota e anotações. Os livros podem ser
buscados na [Open Library](https://openlibrary.org/dev/docs/api/search) e salvos na biblioteca pessoal.

Trabalho individual da disciplina AC322A (Programação Mobile), UNAERP — **Prova final (Jetpack Compose)**.

> **Autor:** Felipe Martins Nascimento — RA 842399

## Objetivo

Resolver um problema simples: saber em que ponto parei em cada livro, filme ou série.
O fluxo principal é: **buscar um livro → adicionar à biblioteca → abrir o detalhe → atualizar o progresso e a nota →
fechar o app e abrir de novo e continuar de onde parou** (os dados ficam salvos no aparelho).

## Como rodar

**Requisitos**

- Android Studio atual (o projeto usa AGP 9.3.1 e Kotlin 2.2.10 — as mesmas versões do projeto-base da disciplina).
- JDK 25 (o Android Studio já traz o `jbr-25`; o `gradle-daemon-jvm.properties` pede o toolchain 25).
- Aparelho ou emulador com **Android 13 (API 33) ou superior** (`minSdk = 33`).
- Internet na primeira sincronização do Gradle e para usar a busca de livros.

**Passos**

1. Clone o repositório e abra a pasta no Android Studio.
2. Aguarde o _Gradle Sync_ terminar.
3. Escolha um emulador/aparelho e rode a configuração `app`.

Pela linha de comando: `./gradlew assembleDebug` (ou `./gradlew installDebug` com um aparelho conectado).

**Testes unitários:** `./gradlew testDebugUnitTest`

**Verificação automática:** o arquivo `.github/workflows/build.yml` faz o GitHub compilar o projeto e rodar os
testes a cada push (aba *Actions* do repositório). Um ✔ verde significa que ele compila numa máquina limpa.
O APK de debug fica disponível como artefato da execução.

**Chaves e senhas:** o app **não usa nenhuma**. A Open Library é pública e não pede cadastro, então não há
arquivo `.env` para enviar. O `.gitignore` também bloqueia `.env`, keystores e `secrets.properties` por precaução.

## Onde está cada item da avaliação (Final — Jetpack Compose)

| Item | Onde |
|---|---|
| Pelo menos 3 telas em Compose, sem XML, conectadas entre si (1 pt) | biblioteca, busca, detalhe e formulário em `ui/library`, `ui/search`, `ui/detail`, `ui/form`. O app não tem nenhum layout XML. |
| Lista com `LazyColumn`/`LazyRow` (0,5 pt) | resultados da busca (`LazyColumn`), filtros (`LazyRow`) e biblioteca (`LazyVerticalGrid`) |
| `ViewModel` para o estado da interface (1 pt) | `LibraryViewModel`, `SearchViewModel`, `DetailViewModel`, `MediaFormViewModel`, com `UiState` em `StateFlow` e `collectAsStateWithLifecycle` |
| Operação assíncrona com coroutines (1 pt) | busca de livros na Open Library em `SearchViewModel` (uma nova busca cancela a anterior) e leitura/gravação da biblioteca no DataStore |
| Feedback para cada estado da operação (1 pt) | carregando, sucesso, lista vazia, erro de rede e erro desconhecido em `ui/components/StateViews.kt` e nos `UiState` de cada tela |
| Navigation 3 em uma única `Activity` (1 pt) | `MainActivity` + `ui/navigation/AppNavigation.kt` (rotas `NavKey`, `NavDisplay`, back stack salvo) |
| Valores opcionais (`String?`, `Int?`) (0,5 pt) | `MediaItem` (`author`, `year`, `rating`, `notes`...) e `BookDto` |
| `kotlinx.serialization` (1 pt) | `BookDto` (resposta da API), `MediaItem` (biblioteca gravada em JSON no DataStore) e as rotas de navegação |
| Nenhum dado sensível no repositório nem nos logs (obrigatório) | o app não usa chave de API nem senha; nada é escrito no Logcat |

**Outros itens implementados**

- Formulário com validação (`ui/form/MediaFormScreen.kt` + `domain/MediaFormValidator.kt`).
- `Repository` como única porta de dados da interface, com cache da busca (TTL de 5 min).
- Persistência local com DataStore, exposta como `Flow`.
- Testes unitários (regra de negócio, validação, repositório com fakes e ViewModels) em `app/src/test`.
- Acessibilidade: `contentDescription`, áreas de toque de 48dp, tipografia em `sp`, telas com rolagem.

## Arquitetura

```
ui (Compose)  →  ViewModel  →  Repository (interface)  →  fontes de dados
 telas "burras"   UiState        DefaultMediaRepository     local: DataStore (Flow)
 recebem estado   StateFlow      cache TTL da busca         remota: Open Library (HttpURLConnection)
 e emitem ações
```

- **domain/**: modelos e regras puras, sem Android (por isso são testáveis na JVM).
  O status (`PLANNED/IN_PROGRESS/COMPLETED`) é **calculado** a partir do progresso, nunca gravado,
  para não existir estado inconsistente.
- **data/**: `MediaRepository` é a única porta de dados da UI. As fontes (`LibraryDataSource`,
  `BookRemoteDataSource`) são interfaces, então os testes usam fakes em memória.
- **ui/**: cada tela tem um `*Route` (liga ao ViewModel) e um `*Screen` (só recebe estado e callbacks, fácil de
  pré-visualizar e testar). Eventos de uso único (voltar após excluir/salvar) usam `Channel`, para não
  repetir após rotação.
- **Navegação**: cada tela da pilha tem seu próprio ViewModel, descartado ao sair dela.

### Decisões que preciso saber explicar

- **DataStore em vez de Room.** A biblioteca é uma lista pequena, sem consultas relacionais. Guardar a lista em
  JSON num DataStore evita esquema e migrações. Se a lista crescesse muito, Room seria melhor.
- **`HttpURLConnection` + kotlinx.serialization em vez de Retrofit.** Só existe uma chamada GET. Menos dependências,
  e `runInterruptible` garante o cancelamento da requisição.
- **Total de páginas pode ser 0.** A API nem sempre informa páginas; nesse caso o detalhe pede para o usuário informar
  o total, em vez de inventar um valor.
- **Progresso do slider só é gravado ao soltar.** Evita centenas de escritas no disco durante o arraste.
- **Open Library em vez de TMDB/Google Books.** Não exige chave de API, então o projeto roda para qualquer pessoa
  sem arquivo `.env` — importante porque o professor precisa compilar e executar sem alterações.

## Bibliotecas externas

| Biblioteca | Para que serve |
|---|---|
| Jetpack Compose (BOM) + Material 3 | interface declarativa das telas da Etapa 2 |
| Navigation 3 (`navigation3-runtime`, `navigation3-ui`) | navegação entre telas, com back stack e argumentos |
| Lifecycle (`viewmodel-compose`, `runtime-compose`, `viewmodel-navigation3`) | `ViewModel`, `collectAsStateWithLifecycle` e ViewModels por entrada de navegação |
| DataStore Preferences | persistência local da biblioteca |
| kotlinx.serialization (JSON) | ler a resposta da API e gravar a biblioteca |
| kotlinx.coroutines | operações assíncronas e `Flow` |
| Coil 3 (`coil-compose`, `coil-network-okhttp`) | carregar as capas dos livros pela internet |
| Material Components, AppCompat | tema base da janela do app |
| JUnit, kotlinx-coroutines-test | testes unitários |

## Estrutura de pastas

```
app/src/main/java/com/felipe/mediatracker/
├── domain/        modelos e regras (MediaItem, MediaFormValidator)
├── data/          Repository, fonte local (DataStore) e remota (Open Library)
├── ui/            Compose: library, search, detail, form, components, navigation, theme
├── AppContainer.kt  injeção manual de dependências
└── MainActivity.kt
```

## Fonte dos dados

Livros e capas: [Open Library](https://openlibrary.org) (API aberta, sem chave).
