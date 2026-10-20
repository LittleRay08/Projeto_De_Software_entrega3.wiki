**Rayane Yumi** | RA: 10410892

---

## 1. Visão Geral da Entrega

Esta etapa detalha a modelagem **dinâmica** (Diagrama de Sequência) e **estática**
(Diagrama de Classes de Projeto) do cenário de caso de uso **"Assinar Plano de
Marmitas"** da plataforma *Minha Refeição*, estabelecendo a correspondência direta
entre o protótipo de telas e a arquitetura de software.

O cenário parte do estímulo inicial do Assinante (informar celular) e segue até a
ativação da assinatura com geração do protocolo, passando pela escolha do plano,
seleção das marmitas do cardápio semanal e pagamento.

---

## 2. Cenário de Uso e Estímulos do Ator

### 2.1 Descrição

O **Assinante** acessa o app, identifica-se pelo celular e confirma um código SMS.
Em seguida escolhe um plano de marmitas, monta seu pedido selecionando itens do
cardápio semanal por categoria (prato principal, acompanhamento, sobremesa),
informa preferências alimentares, endereço e cartão, e finaliza a assinatura. O
sistema solicita a autorização à **Operadora de Cartão** (ator secundário) e, uma
vez aprovado, ativa a assinatura e gera o número de protocolo com a previsão da
primeira entrega.

### 2.2 Estímulos gerados pelo Ator × Resposta do Sistema

| # | Estímulo do Assinante | Resposta esperada do sistema |
|---|-----------------------|------------------------------|
| 1 | Informa celular | Valida o acesso e envia código SMS |
| 2 | Informa código SMS | Confirma o código e libera a seleção de planos |
| 3 | Seleciona plano de marmitas | Lista planos ativos e inicia a assinatura (cria `Assinatura`) |
| 4 | Escolhe marmitas por categoria | Lista itens do cardápio da semana e inclui no pedido |
| 5 | Informa endereço e cartão | Registra endereço, autoriza pagamento e gera protocolo |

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
    participant Ctrl as CtrlAssinarMarmitas
    participant DB as Banco de Dados
    participant Assin as Assinatura: Entidade
    participant Oper as Operadora de Cartão: Ator Secundário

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
    Note right of U: Montagem do Pedido
    loop Categorias (Prato Principal, Acompanhamento, Sobremesa)
        App->>Ctrl: buscarItensCardapio(categoria)
        Ctrl->>DB: listarDisponiveis(categoria, semana)
        DB-->>App: Marmitas Disponíveis
        U->>App: Escolhe Marmitas
        App->>Ctrl: adicionarItens(lista)
        Ctrl->>Assin: incluirNoPedido(lista)
    end
    end

    Note over App, Oper: Pagamento e Protocolo
    U->>App: Preferências, Endereço e Cartão
    App->>Ctrl: finalizarAssinatura(prefs, end, cartao)
    Ctrl->>Assin: registrarEndereco(end)
    Ctrl->>Assin: mudarStatus("Aguardando Pagamento")
    Ctrl->>Oper: autorizarTransacao(valor)
    Oper-->>Ctrl: Autorizado
    Ctrl->>Assin: setStatus("Ativa")
    Assin->>Assin: gerarProtocolo()
    Ctrl-->>App: Sucesso, Protocolo e Previsão de Entrega
```

### 3.1 Objetos participantes e responsabilidades

| Objeto | Tipo | Responsabilidade no cenário |
|--------|------|-----------------------------|
| `Interface (App)` | Fronteira (Boundary) | Captura os estímulos do ator e exibe respostas |
| `CtrlAssinarMarmitas` | Controlador (Control) | Orquestra o fluxo e distribui as mensagens |
| `Banco de Dados` | Repositório/Collection | Lista planos ativos e marmitas do cardápio |
| `Assinatura` | Entidade (Entity) | Cria o pedido, registra dados e gera o protocolo |
| `Operadora de Cartão` | Ator Secundário | Autoriza a transação do pagamento |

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
        -String nome
        +vincularEndereco(EnderecoEntrega end)
    }
    class EnderecoEntrega {
        -String logradouro
        -String numero
        -String bairro
        -String cidade
        -String cep
    }
    class PlanoAssinatura {
        -String nome
        -int quantidadeRefeicoes
        -String periodicidade
        -double valor
    }
    class Pedido {
        -Date dataPedido
        -String status
        -double valorTotal
        +adicionarItem(ItemCardapio item, int qtd)
        +validarRegrasPlano(PlanoAssinatura p)
        +calcularTotal() double
    }
    class Assinatura {
        -String numeroProtocolo
        -String status
        -Date previsaoPrimeiraEntrega
        +gerarPedido() Pedido
        +ativar()
    }
    class Pagamento {
        -String statusAutorizacao
        +autorizar(double valor) boolean
    }
    class ControladorAssinatura {
        +iniciarProcesso(celular)
        +confirmarEscolhas(listaItens)
        +executarPagamento(dadosCartao)
    }
    class ItemCardapio {
        -String nome
        -String descricao
        -String categoria
        -boolean disponivel
        +verificarDisponibilidade() boolean
        +getDadosDetalhados() String
    }

    Assinante "1" *-- "1..*" EnderecoEntrega
    Assinante "1" --> "0..*" Assinatura
    Assinatura "1" o-- "1" PlanoAssinatura
    Assinatura "1" *-- "0..*" Pedido
    Pedido "*" --> "1..*" ItemCardapio
    Pedido "1" -- "1" Pagamento
    ControladorAssinatura ..> Assinatura : orquestra
    ControladorAssinatura ..> Pagamento : solicita
```

### 4.1 Classes de projeto novas (geradas a partir do sequência)

| Classe | Estereótipo / Papel | Origem no diagrama de sequência |
|--------|---------------------|----------------------------------|
| `ControladorAssinatura` | Controlador (Invenção Pura) | Centraliza `validarAcesso`, `iniciarAssinatura`, `finalizarAssinatura` |
| `Pedido` | Entidade/Processadora | Surge do `create(plano)` e do `incluirNoPedido(lista)` |
| `Pagamento` | Entidade de apoio | Surge da interação `autorizarTransacao(valor)` com a Operadora |

### 4.2 Mapeamento método → classe

| Mensagem no Diagrama de Sequência | Método | Classe responsável |
|-----------------------------------|--------|--------------------|
| `validarAcesso(celular)` / `confirmarCodigo(codigo)` | `iniciarProcesso(celular)` | `ControladorAssinatura` |
| `iniciarAssinatura(plano)` / `create(plano)` | `gerarPedido()` | `Assinatura` |
| `incluirNoPedido(lista)` | `adicionarItem(ItemCardapio item, int qtd)` | `Pedido` |
| (regras do plano) | `validarRegrasPlano(PlanoAssinatura p)` / `calcularTotal()` | `Pedido` |
| `listarDisponiveis(categoria, semana)` | `verificarDisponibilidade()` | `ItemCardapio` |
| `autorizarTransacao(valor)` | `autorizar(double valor)` | `Pagamento` |
| `registrarEndereco(end)` | `vincularEndereco(EnderecoEntrega end)` | `Assinante` |
| `gerarProtocolo()` / `setStatus("Ativa")` | `gerarProtocolo()` / `ativar()` | `Assinatura` |

### 4.3 Relacionamentos e seus tipos

| Relacionamento | Tipo | Significado |
|----------------|------|-------------|
| `Assinante *-- EnderecoEntrega` | Composição | O endereço só existe vinculado ao assinante |
| `Assinante --> Assinatura` | Associação | Um assinante possui várias assinaturas |
| `Assinatura o-- PlanoAssinatura` | Agregação | A assinatura referencia um plano existente |
| `Assinatura *-- Pedido` | Composição | Os pedidos pertencem ao ciclo da assinatura |
| `Pedido --> ItemCardapio` | Associação | O pedido referencia as marmitas escolhidas |
| `Pedido -- Pagamento` | Associação | Cada pedido gera um pagamento |
| `ControladorAssinatura ..> Assinatura / Pagamento` | Dependência | O controlador orquestra e solicita, sem conter a lógica pesada |

---

## 5. Padrões de Projeto (GRASP) Aplicados

| Elemento | Padrão | Justificativa |
|----------|--------|---------------|
| `Assinatura.gerarPedido()` | **Criador** | A `Assinatura` é responsável por criar o `Pedido`. |
| `Pedido.validarRegrasPlano()` / `adicionarItem()` | **Especialista da Informação** | O pedido detém os dados, então valida a si mesmo. |
| `ControladorAssinatura` | **Invenção Pura (Controlador)** | Orquestra o fluxo sem conter a lógica de negócio pesada. |

---

## 6. Correspondência com o Protótipo

- **Tela de login/celular** → estímulos `Informa celular` e `Código SMS`.
- **Tela de planos** → `buscarPlanos()` / `listarPlanosAtivos()`.
- **Tela de montagem do pedido (cardápio da semana)** → loop de `buscarItensCardapio(categoria)` e `adicionarItens(lista)`.
- **Tela de preferências/endereço/pagamento** → `finalizarAssinatura(prefs, end, cartao)` e autorização da operadora.
- **Tela de confirmação** → retorno `Sucesso, Protocolo e Previsão de Entrega`.
