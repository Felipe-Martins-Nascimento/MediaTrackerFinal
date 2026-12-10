# Media Tracker
 
Aplicativo Android para acompanhar livros, filmes e séries. Cada item tem progresso (páginas, minutos ou episódios),
nota e anotações. Os livros podem ser buscados na [Open Library](https://openlibrary.org/dev/docs/api/search)
e salvos na biblioteca pessoal, que fica guardada no próprio aparelho.
 
Trabalho individual da disciplina AC322A (Programação Mobile), UNAERP. Prova final (Jetpack Compose).
 
Autor: Felipe Martins Nascimento, RA 842399
 
## Objetivo
 
Saber em que ponto parei em cada livro, filme ou série. Fluxo principal: buscar um livro, adicionar à biblioteca,
abrir o detalhe e atualizar o progresso e a nota. Ao fechar e abrir o app, os dados continuam salvos.
 
## Como rodar
 
Pré-requisitos:
 
- Android Studio atual (o projeto usa AGP 9.3.1 e Kotlin 2.2.10, as mesmas versões do projeto-base da disciplina).
- JDK 25 (o Android Studio já traz o `jbr-25`).
- Emulador ou aparelho com Android 13 (API 33) ou superior.
- Internet para o Gradle baixar as dependências e para a busca de livros.
 
Passos:
 
1. Clone o repositório e abra a pasta no Android Studio.
2. Aguarde o Gradle Sync terminar.
3. Escolha um emulador ou aparelho e rode a configuração `app`.
 
Pela linha de comando: `./gradlew assembleDebug`. Testes unitários: `./gradlew testDebugUnitTest`.
 
O app não usa chave de API nem senha (a Open Library é pública), então não há arquivo de configuração local para enviar.
O `.gitignore` já bloqueia `.env`, keystores e `secrets.properties`.
 
## Itens da avaliação
 
| Item | Onde está |
|---|---|
| Três telas ou mais em Compose, sem XML | biblioteca, busca, detalhe e formulário, em `ui/library`, `ui/search`, `ui/detail` e `ui/form` |
| Lista com `LazyColumn` ou `LazyRow` | resultados da busca (`LazyColumn`), filtros (`LazyRow`) e biblioteca (`LazyVerticalGrid`) |
| `ViewModel` | `LibraryViewModel`, `SearchViewModel`, `DetailViewModel` e `MediaFormViewModel` |
| Operação assíncrona com coroutines | busca na Open Library (`SearchViewModel`) e leitura e gravação no DataStore |
| Feedback de cada estado | carregando, resultado, lista vazia e erro, em `ui/components/StateViews.kt` e nos `UiState` |
| Navigation 3 em uma única Activity | `MainActivity` e `ui/navigation/AppNavigation.kt` |
| Valores opcionais (`String?`, `Int?`) | `MediaItem` e `BookDto` |
| `kotlinx.serialization` | resposta da API (`BookDto`), biblioteca salva em JSON (`MediaItem`) e rotas de navegação |
| Sem dados sensíveis | o projeto não tem chaves nem senhas, e nada é escrito no Logcat |
 
Também tem formulário com validação (`domain/MediaFormValidator.kt`) e testes unitários em `app/src/test`.
 
## Como o código está organizado
 
```
app/src/main/java/com/felipe/mediatracker/
├── domain/   modelos e regras (MediaItem, MediaFormValidator)
├── data/     repositório, fonte local (DataStore) e remota (Open Library)
├── ui/       telas em Compose, ViewModels, navegação e tema
├── AppContainer.kt   criação manual das dependências
└── MainActivity.kt
```
 
Cada tela tem um ViewModel que expõe um `UiState` por `StateFlow`. A tela só mostra o estado e avisa o ViewModel
quando o usuário faz algo. O ViewModel conversa com o `MediaRepository`, que junta a fonte local e a remota.
 
## Decisões técnicas
 
- **DataStore em vez de Room:** a biblioteca é uma lista pequena e sem consultas complexas. Guardar a lista em JSON
  no DataStore evita esquema e migrações.
- **`HttpURLConnection` com kotlinx.serialization em vez de Retrofit:** só existe uma chamada GET. Menos dependências.
- **Open Library em vez de TMDB ou Google Books:** não exige chave de API, então o projeto roda sem configuração.
- **Status calculado:** "quero acompanhar", "em andamento" e "concluído" são calculados a partir do progresso,
  nunca gravados, para não existir estado inconsistente.
- **Progresso gravado ao soltar o slider:** evita muitas escritas no disco durante o arraste.
 
## Bibliotecas
 
| Biblioteca | Uso |
|---|---|
| Jetpack Compose e Material 3 | interface |
| Navigation 3 | navegação entre telas |
| Lifecycle (ViewModel e `collectAsStateWithLifecycle`) | estado das telas |
| DataStore Preferences | persistência local |
| kotlinx.serialization | JSON da API e da biblioteca |
| kotlinx.coroutines | operações assíncronas e `Flow` |
| Coil 3 | capas dos livros |
| JUnit e kotlinx-coroutines-test | testes unitários |
 
## Fonte dos dados
 
Livros e capas: [Open Library](https://openlibrary.org).
 
