# 🥬 Especificação do Design de Projeto - Assinar Serviço de Feira

## 👤 Integrante

* **Rayane Yumi** | RA: 10410892

---

## 1. Visão Geral da Entrega

Esta etapa detalha a modelagem **dinâmica** (Diagrama de Sequência) e **estática**
(Diagrama de Classes de Projeto) do cenário de caso de uso **"Assinar Serviço de
Feira"**, estabelecendo a correspondência direta entre o protótipo de telas e a
arquitetura de software.

O cenário parte do estímulo inicial do Assinante (informar celular) e segue até a
ativação da assinatura com geração do protocolo, passando pela seleção de plano,
montagem da cesta semanal e pagamento.

---

## 2. Cenário de Uso e Estímulos do Ator

### 2.1 Descrição

O **Assinante** acessa o app, identifica-se pelo celular e confirma um código SMS.
Em seguida escolhe um plano de feira, monta a cesta semanal selecionando produtos
por categoria (frutas, legumes, verduras), informa endereço e cartão, e finaliza a
assinatura. O sistema solicita a autorização à **Operadora** (ator secundário) e,
uma vez aprovado, ativa a assinatura e gera o número de protocolo.

### 2.2 Estímulos gerados pelo Ator × Resposta do Sistema

| # | Estímulo do Assinante | Resposta esperada do sistema |
|---|-----------------------|------------------------------|
| 1 | Informa celular | Valida o acesso e envia código SMS |
| 2 | Informa código SMS | Confirma o código e libera a seleção de planos |
| 3 | Seleciona plano | Lista planos ativos e inicia a assinatura (cria `Assinatura`) |
| 4 | Escolhe itens por categoria | Lista produtos sazonais e inclui os itens na cesta |
| 5 | Informa endereço e cartão | Registra endereço, autoriza pagamento na operadora e gera protocolo |

---

## 3. Diagrama de Sequência (Visão Dinâmica)

Mostra a resposta do sistema a cada estímulo do ator, a distribuição de
responsabilidades entre os objetos (Interface → Controlador → Entidade/Banco →
Operadora) e a troca de mensagens com suas respectivas assinaturas.

```mermaid
sequenceDiagram
    autonumber
    actor U as Assinante
    participant App as Interface (App)
    participant Ctrl as CtrlAssinarFeira
    participant DB as Banco de Dados
    participant Assin as Assinatura: Entidade
    participant Oper as Operadora: Ator Secundário

    U->>App: Informa celular
    App->>Ctrl: validarAcesso(celular)
    Ctrl-->>U: Envia SMS
    U->>App: Código SMS
    App->>Ctrl: confirmarCodigo(codigo)

    Note over App, DB: Seleção de Plano
    App->>Ctrl: buscarPlanos()
    Ctrl->>DB: listarPlanosAtivos()
    DB-->>App: Lista Planos
    U->>App: Seleciona Plano
    App->>Ctrl: iniciarAssinatura(plano)
    Ctrl->>Assin: create(plano)

    rect rgb(240, 240, 240)
    Note right of U: Montagem da Cesta
    loop Categorias (Frutas, Legumes, Verduras)
        App->>Ctrl: buscarProdutos(categoria)
        Ctrl->>DB: listarSazonais(categoria)
        DB-->>App: Itens Disponíveis
        U->>App: Escolhe Itens
        App->>Ctrl: adicionarItens(lista)
        Ctrl->>Assin: incluirNaCesta(lista)
    end
    end

    Note over App, Oper: Pagamento e Protocolo
    U->>App: Endereço e Cartão
    App->>Ctrl: finalizarAssinatura(end, cartao)
    Ctrl->>Assin: registrarEndereco(end)
    Ctrl->>Assin: mudarStatus("Aguardando Aprovação")
    Ctrl->>Oper: autorizarTransacao(valor)
    Oper-->>Ctrl: Autorizado
    Ctrl->>Assin: setStatus("Aprovado")
    Assin->>Assin: gerarProtocolo()
    Ctrl-->>App: Sucesso e Protocolo
```

### 3.1 Objetos participantes e responsabilidades

| Objeto | Tipo | Responsabilidade no cenário |
|--------|------|-----------------------------|
| `Interface (App)` | Fronteira (Boundary) | Captura os estímulos do ator e exibe respostas |
| `CtrlAssinarFeira` | Controlador (Control) | Orquestra o fluxo e distribui as mensagens |
| `Banco de Dados` | Repositório/Collection | Lista planos ativos e produtos sazonais |
| `Assinatura` | Entidade (Entity) | Cria a cesta, registra dados e gera o protocolo |
| `Operadora` | Ator Secundário | Autoriza a transação do pagamento |

---

## 4. Diagrama de Classes de Projeto (Visão Estática)

Diferente do diagrama de domínio, esta modelagem detalha a estrutura de objetos
com seus respectivos atributos (privados `-`) e métodos (públicos `+`),
garantindo a implementação da lógica de negócio. As classes novas de projeto
(ex.: `ControladorAssinatura`) nascem a partir das mensagens do diagrama de
sequência.

```mermaid
classDiagram
    class Assinante {
        -String celular
        -String email
        +vincularEndereco(Endereco end)
    }
    class Endereco {
        -String logradouro
        -String cep
    }
    class Plano {
        -String nomePlano
        -double valorMensal
        -int limiteItens
    }
    class CestaSemanal {
        -Date dataReferencia
        -String status
        +adicionarProduto(Produto p, int qtd)
        +validarRegrasPlano(Plano p)
        +calcularTotal() double
    }
    class Assinatura {
        -String idProtocolo
        -String status
        +gerarCesta() CestaSemanal
        +finalizarMes()
    }
    class Pagamento {
        -String status
        +autorizar(double valor) boolean
    }
    class ControladorAssinatura {
        +iniciarProcesso(celular)
        +confirmarEscolhas(listaProdutos)
        +executarPagamento(dadosCartao)
    }
    class Produto {
        -int idProduto
        -String nome
        -String categoria
        -double precoUnid
        -int estoqueDisponivel
        +verificarEstoque(int qtdDesejada) boolean
        +atualizarPreco(double novoPreco)
        +getDadosDetalhados() String
    }

    Assinante "1" *-- "1..*" Endereco
    Assinante "1" --> "0..*" Assinatura
    Assinatura "1" o-- "1" Plano
    Assinatura "1" *-- "0..*" CestaSemanal
    CestaSemanal "*" --> "1..*" Produto
    CestaSemanal "1" -- "1" Pagamento
    ControladorAssinatura ..> Assinatura : orquestra
    ControladorAssinatura ..> Pagamento : solicita
```

### 4.1 Classes de projeto novas (geradas a partir do sequência)

| Classe | Estereótipo / Papel | Origem no diagrama de sequência |
|--------|---------------------|----------------------------------|
| `ControladorAssinatura` | Controlador (Invenção Pura) | Centraliza as chamadas `validarAcesso`, `iniciarAssinatura`, `finalizarAssinatura` |
| `CestaSemanal` | Entidade/Processadora | Surge do `create(plano)` e do `incluirNaCesta(lista)` |
| `Pagamento` | Entidade de apoio | Surge da interação `autorizarTransacao(valor)` com a Operadora |

### 4.2 Mapeamento método → classe

| Mensagem no Diagrama de Sequência | Método | Classe responsável |
|-----------------------------------|--------|--------------------|
| `validarAcesso(celular)` / `confirmarCodigo(codigo)` | `iniciarProcesso(celular)` | `ControladorAssinatura` |
| `iniciarAssinatura(plano)` / `create(plano)` | `gerarCesta()` | `Assinatura` |
| `incluirNaCesta(lista)` | `adicionarProduto(Produto p, int qtd)` | `CestaSemanal` |
| (regras do plano) | `validarRegrasPlano(Plano p)` / `calcularTotal()` | `CestaSemanal` |
| `listarSazonais(categoria)` | `verificarEstoque(int qtd)` | `Produto` |
| `autorizarTransacao(valor)` | `autorizar(double valor)` | `Pagamento` |
| `registrarEndereco(end)` | `vincularEndereco(Endereco end)` | `Assinante` |
| `gerarProtocolo()` | `gerarProtocolo()` / `finalizarMes()` | `Assinatura` |

### 4.3 Relacionamentos e seus tipos

| Relacionamento | Tipo | Significado |
|----------------|------|-------------|
| `Assinante *-- Endereco` | Composição | O endereço só existe vinculado ao assinante |
| `Assinante --> Assinatura` | Associação | Um assinante possui várias assinaturas |
| `Assinatura o-- Plano` | Agregação | A assinatura referencia um plano existente |
| `Assinatura *-- CestaSemanal` | Composição | As cestas pertencem ao ciclo da assinatura |
| `CestaSemanal --> Produto` | Associação | A cesta referencia os produtos escolhidos |
| `CestaSemanal -- Pagamento` | Associação | Cada cesta gera um pagamento |
| `ControladorAssinatura ..> Assinatura / Pagamento` | Dependência | O controlador orquestra e solicita, sem conter a lógica pesada |

---

## 5. Padrões de Projeto (GRASP) Aplicados

| Elemento | Padrão | Justificativa |
|----------|--------|---------------|
| `Assinatura.gerarCesta()` | **Criador** | A `Assinatura` é responsável por criar a `CestaSemanal`. |
| `CestaSemanal.validarRegrasPlano()` / `incluirNaCesta()` | **Especialista da Informação** | A cesta detém os dados, então valida a si mesma. |
| `ControladorAssinatura` | **Invenção Pura (Controlador)** | Orquestra o fluxo sem conter a lógica de negócio pesada. |

---

## 6. Correspondência com o Protótipo

- **Tela de login/celular** → estímulos `Informa celular` e `Código SMS`.
- **Tela de planos** → `buscarPlanos()` / `listarPlanosAtivos()`.
- **Tela de montagem da cesta** → loop de `buscarProdutos(categoria)` e `adicionarItens(lista)`.
- **Tela de pagamento/endereço** → `finalizarAssinatura(end, cartao)` e autorização da operadora.
- **Tela de confirmação** → retorno `Sucesso e Protocolo`.
