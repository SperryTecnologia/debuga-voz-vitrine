# Arquitetura em alto nível

[Voltar ao início](../README.md) · [English](en/architecture.md)

Esta página explica como o Debuga Voz é organizado por dentro, sem mostrar código e sem detalhes que só interessam a quem opera o serviço.

## As duas partes do produto

O Debuga Voz tem duas partes que rodam em ambientes separados:

| Parte | O que faz |
|---|---|
| **Loja e painel** | Página de venda, contratação, cobrança, saldo de minutos e o painel onde a empresa configura e acompanha tudo. |
| **Central de voz** | Atende as ligações, roda a assistente virtual, toca os ramais, faz o menu por teclas e o siga-me. |

As duas conversam por um canal privado e criptografado. A central não fica exposta para a internet além do que a telefonia precisa.

**Por que separar?** Porque são trabalhos diferentes. A loja precisa estar sempre pronta para vender e mostrar o painel. A central precisa de resposta rápida para a voz. Separadas, um pico de visitas no site não atrapalha uma ligação em andamento, e cada parte pode crescer sozinha.

## O caminho de uma ligação

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
sequenceDiagram
    autonumber
    participant Q as Quem liga
    participant T as Rede de telefonia
    participant C as Central de voz
    participant A as Assistente virtual
    participant R as Ramal da equipe
    participant P as Painel da empresa
    participant S as CRM da empresa

    Q->>T: Liga para o número fixo
    T->>C: Entrega a ligação
    C->>C: Confere de qual empresa é o número<br>e como ela quer ser atendida
    C->>A: Abre a conversa com o que a empresa ensinou
    A-->>Q: Atende e conversa
    alt A pessoa pede para falar com alguém
        A->>C: Pede a passagem para o destino cadastrado
        C->>R: Toca o ramal ou o grupo (áudio criptografado)
        R-->>Q: A equipe atende
    else Ninguém pode atender
        A-->>Q: Anota nome, telefone e assunto e confirma
    end
    C->>P: Registra a ligação, o resumo e o recado
    P->>S: Envia o contato e a tarefa de retorno
```

Pontos que vale destacar:

- **A assistente só passa a ligação para destinos que a própria empresa cadastrou.** Ela não disca para um número que alguém ditou na conversa.
- **O gasto de minutos é contado na central e conferido na loja.** O saldo que a empresa vê no painel vem de um registro único, lançamento por lançamento.
- **Se a assistente não puder atender,** a ligação segue para a equipe ou para o menu. A linha não fica muda.

## O caminho de uma mensagem no WhatsApp

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
flowchart LR
    A["Pessoa escreve no<br>WhatsApp da empresa"] --> B["API oficial<br>da Meta"]
    B --> C["Debuga Voz confere<br>de qual empresa é"]
    C --> D["A mesma assistente<br>das ligações responde"]
    D --> E{"Precisa de<br>uma pessoa?"}
    E -->|"Não"| F["Responde com o que<br>a empresa ensinou"]
    E -->|"Sim"| G["Anota o recado ou<br>passa para a equipe"]
    F --> H["Painel da empresa"]
    G --> H
```

A conexão é feita pela API oficial da Meta. A assistente responde texto. Ela não ouve áudios e não abre fotos.

## O caminho de uma contratação

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
flowchart LR
    A["Empresa escolhe o plano<br>em assinar.debuga.ai"] --> B["Pagamento na Stripe:<br>cartão, boleto ou Pix"]
    B --> C["Confirmação assinada<br>chega à loja"]
    C --> D["Empresa escolhe o número<br>e ensina a assistente"]
    D --> E["Central recebe a<br>configuração"]
    E --> F["Número atendendo"]
```

Ninguém da nossa equipe precisa entrar no meio. Do pagamento ao número atendendo, a empresa faz tudo sozinha.

## Como o projeto é construído

- **Um repositório só,** dividido em aplicações (loja e central) e em blocos menores reutilizáveis: cobrança, saldo de minutos, histórico de ligações, horários de atendimento, ramais, integrações e monitoramento.
- **Testes automáticos** em cada bloco e testes do caminho inteiro, da contratação até o encerramento da conta.
- **Publicação com versão.** Cada entrega tem número, pode ser conferida e pode ser desfeita.
- **Recurso novo nasce desligado.** Os recursos são provados em ligação real antes de serem abertos aos clientes.
- **Teste de carga** em ambiente de teste, antes de abrir as vendas, com milhares de ramais registrados e dezenas de ligações ao mesmo tempo.

## O que não está nesta página

De propósito, este repositório não traz código, nomes de servidores, endereços internos, fornecedores, limites de proteção nem regras contra fraude. Isso protege os clientes e o serviço.

Dúvidas técnicas para uma avaliação comercial? Fale com a gente pelos canais do [início](../README.md#contato).
