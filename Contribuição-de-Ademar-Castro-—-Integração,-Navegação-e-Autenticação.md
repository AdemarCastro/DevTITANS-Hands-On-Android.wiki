# Contribuição de Ademar Castro

## Resumo

Atuei na configuração inicial do projeto, na navegação entre telas, na autenticação do usuário e na integração das funcionalidades desenvolvidas pela equipe.

Também corrigi falhas encontradas durante a integração e completei funcionalidades que ainda estavam inacabadas.

---

## Task 1 — Baixar o repositório e instalar o Android Studio

Inicialmente, realizei a configuração do ambiente de desenvolvimento:

- Fork do repositório-base do DevTITANS.
- Configuração do repositório da equipe.
- Adição dos integrantes como colaboradores.
- Clonagem do repositório.
- Instalação e execução do Android Studio.
- Abertura do projeto `PlainText`.
- Abertura do projeto `Jetcastersample` para consulta e referência.

O projeto principal utilizado para o desenvolvimento foi o `PlainText`.

---

## Task 3.2 — Navegação para Preferences

Implementei a navegação para a tela de preferências.

As alterações realizadas foram:

- Criação do destino `Screen.Preferences`.
- Adição da rota de Preferences no `NavHost`.
- Criação da função `navigateToPreferences()` no `PlainTextAppState`.
- Integração da tela `SettingsScreen` com o fluxo de navegação.
- Disponibilização do acesso às configurações pelo menu superior.

Arquivo principal:

```text
PlainText/app/src/main/java/com/example/plaintext/ui/screens/PlainTextAppState.kt
```

A navegação passou a funcionar da seguinte forma:

```text
Tela principal → Menu → Configurações
```

---

## Task 4 — Autenticação

Implementei a validação das credenciais na tela de login.

A autenticação realiza as seguintes ações:

1. Lê o login e a senha informados pelo usuário.
2. Compara os valores com as credenciais configuradas nas preferências.
3. Exibe uma mensagem de erro quando os dados são inválidos.
4. Navega para a tela `List` quando os dados estão corretos.

Mensagem exibida para credenciais inválidas:

```text
Login/Senha invalidos
```

A validação foi implementada através da função:

```kotlin
fun checkCredentials(login: String, password: String): Boolean
```

Credenciais iniciais utilizadas no projeto:

```text
Login: devtitans
Senha: 123
```

Arquivos relacionados:

```text
PlainText/app/src/main/java/com/example/plaintext/ui/screens/login/Login.kt
PlainText/app/src/main/java/com/example/plaintext/ui/viewmodel/PreferencesViewModel.kt
```

---

## Task 6.2 — Navegação para List

Implementei a navegação para a tela que exibe a lista de senhas.

As alterações realizadas foram:

- Criação do destino `Screen.List`.
- Adição da tela `List` ao `NavHost`.
- Criação da função `navigateToList()`.
- Integração do login com a navegação para a lista.
- Configuração para remover a tela de login do histórico após o login bem-sucedido.

Fluxo implementado:

```text
Login válido → Tela List
Login inválido → Toast de erro
```

Arquivo principal:

```text
PlainText/app/src/main/java/com/example/plaintext/ui/screens/PlainTextAppState.kt
```

---

## Integração das funcionalidades

Além das tasks específicas, realizei a integração das funcionalidades desenvolvidas pela equipe.

Durante essa etapa, foram concluídas e ajustadas funcionalidades relacionadas a:

- Login Screen.
- Login ViewModel.
- Preferências.
- Preferences ViewModel.
- Lista de senhas.
- Banco de dados Room.
- List ViewModel.
- Tela de cadastro e edição de senhas.
- Navegação entre todas as telas.
- Integração entre autenticação, preferências e banco de dados.

---

## Correções de falhas

Durante os testes, identifiquei e corrigi um problema que fazia o aplicativo fechar após o login.

O erro ocorria porque o esquema do banco Room havia sido alterado, mas a versão do banco continuava como `1`.

A correção foi realizada através de:

- Atualização da versão do banco para `2`.
- Criação da migração `MIGRATION_1_2`.
- Preservação dos dados existentes.
- Registro da migração no `DataDiModule`.

Arquivo criado:

```text
PlainText/app/src/main/java/com/example/plaintext/data/Migrations.kt
```

Também foram corrigidos:

- Tela `EditList` que estava vazia.
- Campos de preferências que não atualizavam o ViewModel.
- Menu de configurações que não aparecia na tela principal.
- Preenchimento automático do login.
- Navegação que permitia retornar indevidamente para a tela de login.
- Campo opcional `notes` no banco de dados.

---

## Testes realizados

Foram adicionados testes unitários para:

- Validação de credenciais.
- Alteração do login nas preferências.
- Alteração da senha nas preferências.
- Atualização dos campos do `LoginViewModel`.
- Atualização do checkbox de salvar informações.

Também foi realizado um teste no emulador:

1. Abertura do aplicativo.
2. Preenchimento da senha.
3. Login com credenciais válidas.
4. Navegação para a tela `List`.
5. Verificação da abertura do banco Room.
6. Verificação da migração do banco sem perda dos dados.

Resultado:

```text
BUILD SUCCESSFUL
```

---

## Conclusão

Minha contribuição envolveu a configuração inicial do ambiente, a implementação das tasks 3.2, 4 e 6.2, além da integração geral do aplicativo.

Também participei da conclusão de funcionalidades inacabadas, correção de erros de navegação, autenticação, banco de dados e gerenciamento de estado.

Ao final, o aplicativo passou a apresentar o seguinte fluxo funcional:

```text
Login
  ↓
Validação das credenciais
  ↓
Lista de senhas
  ↓
Cadastro ou edição de senhas
  ↓
Persistência no banco Room
```

**Responsável:** Ademar Castro