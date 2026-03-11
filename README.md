# BlazorDataBinding

Projeto didático para estudar **Data Binding no Blazor** (Blazor Web App / Interactive Server). A ideia é navegar pelas páginas do menu e observar, na prática, como o Blazor sincroniza valores entre a UI e o estado do componente.

## Requisitos

- .NET SDK **10.0**

## Como executar

Na raiz do repositório:

```bash
dotnet restore
dotnet run --project .\BlazorDataBinding\BlazorDataBinding.csproj
```

Depois, acesse a URL exibida no console.

## Onde está o conteúdo de estudo

Os exemplos ficam em `BlazorDataBinding/Components/Pages/`.

O menu lateral é definido em `BlazorDataBinding/Components/Layout/NavMenu.razor`.

## Conceitos (resumo rápido)

- **One-way binding (renderização)**: a UI lê valores do componente (ex.: `@nome`). Quando o estado muda por meio de um evento do Blazor, o componente é re-renderizado e a UI reflete o novo valor.
- **Two-way binding**: a UI e o estado do componente ficam sincronizados (ex.: `@bind`).
- `@bind` (padrão) usa o evento **`onchange`** (atualiza quando o input perde o foco).
- `@bind:event` permite trocar o evento que dispara a atualização (por exemplo, **`oninput`** para atualizar “em tempo real”).
- `@bind:get` e `@bind:set` permitem controlar separadamente leitura e escrita (útil para normalizar/validar antes de atualizar o estado).
- `@bind:after` executa uma ação **depois** que o valor foi aplicado ao estado.
- `@bind:format` permite exibir/editar valores formatados (como `DateTime`) mantendo o tipo original no modelo.

## Exemplos do projeto (página por página)

### 1) `Home` — visão geral

Arquivo: `BlazorDataBinding/Components/Pages/Home.razor`

Explica o que é Data Binding: conectar a interface (UI) ao código do componente para exibir valores (one-way) ou sincronizar valores (two-way).

### 2) One-Way Data Binding

Arquivo: `BlazorDataBinding/Components/Pages/OneWay.razor`

Pontos principais:

- O valor `nome` é renderizado com `@nome`.
- Ao clicar no botão, o evento `@onclick` chama `TrocarNome` e altera o estado.
- O Blazor re-renderiza o componente e a UI mostra o novo valor.

Trecho chave:

```razor
<p><b>Nome: @nome</b></p>
<button @onclick="TrocarNome">Trocar nome</button>
```

```csharp
string nome = "Maria";
private void TrocarNome() => nome = "João";
```

### 3) Two-Way Data Binding (`@bind`) e o evento padrão

Arquivo: `BlazorDataBinding/Components/Pages/TwoWay.razor`

Pontos principais:

- `@bind` faz a **sincronização em duas direções**.
- O projeto destaca o comportamento padrão: `@bind` usa **`onchange`**, ou seja, só atualiza quando o input **perde o foco** (TAB/clique fora).

Trecho chave:

```razor
<input @bind="nome" />
<p>Nome digitado: @nome</p>
```

### 4) Bind com campo (field) vs propriedade (property)

Arquivo: `BlazorDataBinding/Components/Pages/Bind.razor`

O exemplo compara:

- Binding em **campo**: `@bind="campo"`
- Binding em **propriedade**: `@bind="Propriedade"`

E demonstra por que propriedades são úteis: o `set` pode aplicar regras (no exemplo, converter para maiúsculas).

Trecho chave:

```razor
Campo: <input @bind="campo" />
Propriedade: <input @bind="Propriedade" />
```

```csharp
private string? propriedade;
private string? Propriedade
{
    get => propriedade;
    set => propriedade = value?.ToUpper();
}
```

### 5) `@bind:get` e `@bind:set`

Arquivo: `BlazorDataBinding/Components/Pages/BindGetSet.razor`

Aqui o binding é “quebrado” em duas partes:

- `@bind:get` define **como ler** o valor
- `@bind:set` define **como escrever** (e permite tratar o valor antes de salvar)

Trecho chave:

```razor
<input @bind:get="texto"
       @bind:set="AtualizarTexto" />
```

```csharp
private void AtualizarTexto(string? valor)
{
    texto = string.IsNullOrEmpty(valor)
        ? "Valor inválido"
        : valor.Trim().ToUpper();
}
```

Use esse padrão quando você precisa:

- normalizar entrada (`Trim`, `ToUpper`, etc.)
- rejeitar valores inválidos
- “interceptar” a atualização antes de persistir no estado

### 6) `@bind:event` (trocar o evento que atualiza o valor)

Arquivo: `BlazorDataBinding/Components/Pages/BindEvent.razor`

O projeto compara dois comportamentos:

1. `@bind` padrão (usa `onchange`)
2. `@bind` com `@bind:event="oninput"` (atualiza a cada tecla)

Trecho chave:

```razor
<input @bind="texto2" @bind:event="oninput" />
```

Quando usar `oninput`:

- busca/filtragem “ao digitar”
- feedback instantâneo

Quando preferir `onchange`:

- formulários tradicionais
- reduzir renders enquanto o usuário digita

### 7) `@bind:after` (executar algo após atualizar o estado)

Arquivo: `BlazorDataBinding/Components/Pages/BindAfter.razor`

Esse recurso executa um método **depois** que o valor do binding já foi aplicado.

Trecho chave:

```razor
<input @bind="Nome" @bind:after="AoAtualizarNome" />
```

No exemplo, a ação é registrar no console o valor atualizado.

### 8) `@bind:format` (formatação e parsing)

Arquivo: `BlazorDataBinding/Components/Pages/BindFormat.razor`

O exemplo usa `DateTime` com um `input` e aplica formatação:

```razor
<input type="text" @bind="dataNascimento" @bind:format="dd/MM/yyyy" />
```

Pontos importantes:

- `@bind:format` é útil quando você quer **exibir formatado** e ainda assim **editar** mantendo o tipo original.
- A **cultura atual** influencia como o texto digitado é interpretado (o projeto chama atenção para isso).

## Render mode usado nos exemplos

As páginas de exemplo usam `@rendermode InteractiveServer`. Isso indica que o componente será interativo via renderização do lado do servidor (modelo típico do Blazor Server dentro do template “Blazor Web App”).

## Sugestões de exercícios

1. Em `TwoWay.razor`, mude para `@bind:event="oninput"` e compare o comportamento com o exemplo em `BindEvent.razor`.
2. Em `Bind.razor`, aplique outra regra no `set` (ex.: remover números, limitar tamanho, etc.).
3. Em `BindGetSet.razor`, altere `AtualizarTexto` para registrar erros e manter o valor anterior quando inválido.
4. Em `BindFormat.razor`, teste valores com culturas diferentes (por exemplo, `en-US` vs `pt-BR`) e observe o parsing.

## Referências

- Documentação do Blazor: https://learn.microsoft.com/aspnet/core/blazor/
