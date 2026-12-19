# Gerador de Senhas

Aplicação de console em **C# (.NET 8)** que gera senhas aleatórias com o tamanho e os tipos de caracteres escolhidos pelo usuário.

---

## Funcionalidades

- Define o tamanho da senha informando um argumento na execução ou digitando quando solicitado
- Menu interativo no terminal, navegável pelo teclado, para escolher os tipos de caracteres
- Geração da senha com os tipos selecionados

### Tipos de caracteres disponíveis

| Opção | Caracteres |
|---|---|
| Letras maiúsculas | `A-Z` |
| Letras minúsculas | `a-z` |
| Números | `0-9` |
| Símbolos | `! @ # $ % ^ & * ( ) - _ + = < > ?` |

---

## Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| C# | Linguagem principal |
| .NET 8 | Plataforma (aplicação de console) |

---

## Como usar

### Controles do menu

| Tecla | Ação |
|---|---|
| Seta para cima / baixo | Move entre as opções |
| Espaço | Marca a opção |
| Delete | Desmarca a opção |
| Enter | Confirma e gera a senha |

### Exemplo de uso

```
Digite o tamanho da senha a ser gerada:
12
[X] Incluir letras maiusculas
[X] Incluir letrar minusculas
[X] Incluir números
[ ] Incluir simbolos

Senha gerada: aF3kP9xQ2mLz
```

> Os valores acima são apenas ilustrativos. A senha muda a cada execução.

---

## Pré-requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

---

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/DevRicardoAndrade/gerador-senhas.git
   cd gerador-senhas/MyApp
   ```

2. Execute o programa e informe o tamanho da senha quando solicitado:
   ```bash
   dotnet run
   ```

3. Ou passe o tamanho diretamente como argumento:
   ```bash
   dotnet run -- 16
   ```

---

## Estrutura do projeto

```
gerador-senhas
 ┣ MyApp/
 ┃ ┣ MyApp.csproj
 ┃ ┗ Program.cs     # Lógica do menu e da geração da senha
 ┗ MyApp.sln
```

---

## Objetivo

Projeto simples para praticar C#, leitura de argumentos, interação com o teclado no console, uso de `Random` e tratamento de exceções.
