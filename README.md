<p align="center">
  <img src="assets/capa.svg" alt="Debuga Voz: número fixo que atende, entende e anota o recado" width="100%">
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://assinar.debuga.ai"><strong>Assinar</strong></a> ·
  <a href="https://voz.debuga.ai">Conhecer o produto</a> ·
  <a href="https://app.debuga.ai/entrar">Entrar no painel</a> ·
  <a href="docs/arquitetura.md">Arquitetura</a> ·
  <a href="docs/seguranca.md">Segurança</a> ·
  <a href="docs/perguntas-frequentes.md">Perguntas</a>
</p>

# Debuga Voz

**Número fixo brasileiro com uma assistente virtual que atende por voz e por WhatsApp.**

A empresa escolhe um número fixo com o DDD da cidade. Quando alguém liga, a assistente atende na hora, entende o que a pessoa quer, responde o que a empresa ensinou, passa a ligação para a equipe quando é preciso e anota o recado. Tudo é configurado pelo painel, sem técnico e sem instalar nada.

> **Quer ouvir antes de ler?** Ligue para **(51) 2042-0008** e converse com a assistente de demonstração. Ela se apresenta como assistente virtual.

Debuga Voz é um produto da [Sperry Tecnologia](https://sperrytecnologia.com.br) (I SPERRY LTDA), de Porto Alegre/RS.

> [!NOTE]
> Este repositório é a **apresentação pública** do produto. O código do Debuga Voz é fechado e não está aqui. Aqui você encontra o que o produto faz, como ele é organizado por dentro em linhas gerais, como cuidamos da segurança e como contratar.

## Sumário

- [O problema que resolvemos](#o-problema-que-resolvemos)
- [Como funciona](#como-funciona)
- [O que o produto faz](#o-que-o-produto-faz)
- [Telas do painel](#telas-do-painel)
- [Para quem é](#para-quem-é)
- [Planos e preços](#planos-e-preços)
- [Arquitetura em alto nível](#arquitetura-em-alto-nível)
- [Segurança](#segurança)
- [Linha do tempo](#linha-do-tempo)
- [Como contratar](#como-contratar)
- [Contato](#contato)

## O problema que resolvemos

Toda empresa pequena perde ligação. O telefone toca na hora do almoço, de noite, no fim de semana, ou toca três vezes ao mesmo tempo. Quem liga e não é atendido quase nunca deixa recado depois do bipe: liga para o concorrente.

O Debuga Voz atende essas ligações. A pessoa fala normalmente, como falaria com uma recepcionista, e a empresa recebe o nome, o telefone e o assunto para ligar de volta.

## Como funciona

```mermaid
flowchart LR
    A["Cliente liga para o<br>número fixo da empresa"] --> B{"Como a empresa<br>configurou?"}
    B -->|"Assistente"| C["Assistente virtual<br>atende e conversa"]
    B -->|"Menu por teclas"| D["Digite 1 para vendas,<br>2 para financeiro..."]
    C -->|"Sabe responder"| E["Responde com o que<br>a empresa ensinou"]
    C -->|"Pediram uma pessoa"| F["Passa para o ramal<br>ou grupo certo"]
    C -->|"Ninguém pode atender"| G["Anota o recado:<br>nome, telefone e assunto"]
    D --> F
    D --> C
    F -->|"Ninguém atendeu"| H["Siga-me: toca no<br>celular da equipe"]
    E --> I["Painel: histórico,<br>resumo e recados"]
    G --> I
    H --> I
    I --> J["CRM da empresa<br>e aviso por e-mail"]
```

Em três passos, para quem contrata:

1. **Escolhe o plano e o número.** Fixo, com o DDD da cidade.
2. **Ensina a assistente.** Uma pergunta por vez, em cerca de 3 minutos. Para os ramos mais comuns, as regras e as perguntas já vêm prontas.
3. **Divulga o número.** A partir daí, a assistente atende. A empresa acompanha tudo pelo painel.

## O que o produto faz

| | Recurso | Em poucas palavras |
|---|---|---|
| 🎙️ | **Assistente virtual por voz** | Atende na hora, a qualquer hora, e conversa em português do Brasil. Responde o que a empresa ensinou e se apresenta como assistente virtual. |
| 💬 | **WhatsApp pela API oficial da Meta** | A mesma assistente que atende as ligações responde no WhatsApp da empresa. Telefone e WhatsApp num lugar só. |
| 📝 | **Recado que conversa** | Ninguém gosta de falar depois do bipe. A assistente entende o pedido, anota nome, telefone e assunto, e a empresa vê no painel com o botão de ligar de volta. |
| 🔢 | **Menu por teclas (URA)** | A empresa escreve "Digite 1 para vendas" e a assistente grava com a voz dela, sem estúdio. Cada tecla leva a um ramal, a um grupo ou a uma assistente. |
| 📱 | **Siga-me** | Se ninguém atender no ramal, a ligação toca no celular da equipe, um de cada vez. |
| ☎️ | **Ramais com áudio criptografado (SRTP)** | 15, 30 ou 60 ramais conforme o plano, sem pagar por ramal. No celular, no computador ou em telefone de mesa. Conecta lendo um QR code. |
| 📤 | **Ligar para fora** | A equipe liga pelo ramal para fixos e celulares do Brasil. Quem atende vê o número da empresa. |
| 🔗 | **Integração com CRM** | Depois da ligação, o contato e a tarefa de retorno vão para o CRM que a empresa já usa. Dez sistemas prontos e um conector para os demais. |
| 🧑‍🤝‍🧑 | **Uma assistente para cada assunto** | Cada uma com nome, voz e conhecimento próprios, por número ou por tecla do menu. |
| 🗣️ | **Oito vozes brasileiras** | Quatro femininas e quatro masculinas. Dá para ouvir antes de escolher. |
| 📊 | **Painel em tempo real** | Mostra quem está ligando agora, quem atendeu e um resumo curto do que a pessoa pediu. Relatórios em PDF e Excel. |
| 🔁 | **Traga o seu número** | Quem já tem um fixo pode trazer o número para o Debuga Voz. |

Os resumos e os recados são feitos automaticamente e podem ter erros. Na dúvida, a empresa confere com a pessoa.

### Sistemas de CRM já conectados

Agendor, Pipedrive, RD Station CRM, HubSpot, Kommo, Bitrix24, Zoho CRM, Ollow (antigo Moskit), Ploomes e Salesforce. Para outros sistemas, há um conector genérico (webhook).

<sub>As marcas citadas pertencem aos seus donos. Não há parceria, patrocínio nem endosso. Alguns desses sistemas só permitem a conexão em certos planos deles.</sub>

## Telas do painel

As telas abaixo usam dados de exemplo. Nenhum dado de cliente aparece neste repositório.

**Ensinar a assistente: uma pergunta por vez**

<img src="assets/tela-ensinar-assistente.png" alt="Tela de ativação: escolher o ramo da empresa e o nome da assistente" width="760">

**Menu por teclas: a empresa escreve, a assistente grava**

<img src="assets/tela-menu-por-teclas.png" alt="Tela do menu por teclas, com as opções e quem atende cada tecla" width="760">

**Integrações: as ligações chegam ao CRM**

<img src="assets/tela-integracoes-crm.png" alt="Tela de integrações, com os sistemas de CRM disponíveis" width="760">

## Para quem é

Para empresas que vivem de atender bem o telefone e não têm uma recepção o dia inteiro:

- **Escritórios de advocacia e de contabilidade**
- **Clínicas e consultórios**
- **Imobiliárias**
- **Assistências técnicas e prestadores de serviço**
- **Lojas e comércios**

O painel já traz regras e perguntas prontas para vinte ramos. Quem não se encaixa em nenhum escolhe "Outro" e escreve do seu jeito.

## Planos e preços

Preço por mês, sem taxa de instalação e sem fidelidade.

| | **Essencial** | **Profissional** | **Empresa** |
|---|---|---|---|
| **Preço no Brasil** | **R$ 197** | **R$ 697** | **R$ 1.597** |
| **Preço em dólar** | US$ 49 | US$ 149 | US$ 349 |
| Minutos da assistente por mês | 100 | 1.000 | 2.500 |
| Assistentes | 1 | até 3 | até 10 |
| Números fixos | 1 | 2 | 5 |
| Ramais | até 15 | até 30 | até 60 |
| Ligações ao mesmo tempo | 5 | 10 | 15 |

**Em todos os planos:** menu por teclas, siga-me e grupos, recados e histórico, integração com CRM, WhatsApp pela API oficial da Meta e áudio criptografado (SRTP) nos ramais.

- Os minutos que sobram acumulam para o mês seguinte.
- Se os minutos acabarem, a linha não fica muda: a ligação toca na equipe ou cai no menu.
- Dá para comprar mais minutos quando quiser, a partir de R$ 35.
- A Meta pode cobrar à parte pelas mensagens do WhatsApp.
- Precisa de mais do que o plano Empresa? Há um formulário para plano sob medida no site.

Os valores e as regras que valem são sempre os publicados em [assinar.debuga.ai](https://assinar.debuga.ai) e nos [termos de uso](https://voz.debuga.ai/termos).

## Arquitetura em alto nível

O produto tem duas partes que rodam separadas e conversam por um canal privado e criptografado.

```mermaid
flowchart TB
    subgraph Publico["Quem usa"]
        P1["Quem liga"]
        P2["Quem escreve<br>no WhatsApp"]
        P3["Empresa cliente<br>(painel no navegador)"]
        P4["Equipe da empresa<br>(ramais)"]
    end

    subgraph Loja["Loja e painel"]
        L1["Página de venda<br>e contratação"]
        L2["Painel do cliente"]
        L3["Cobrança e saldo<br>de minutos"]
    end

    subgraph Central["Central de voz"]
        C1["Atendimento<br>das ligações"]
        C2["Assistente virtual<br>em tempo real"]
        C3["Menu por teclas,<br>ramais e siga-me"]
    end

    subgraph Externos["Serviços externos"]
        E1["Rede de telefonia"]
        E2["WhatsApp<br>(API oficial da Meta)"]
        E3["Pagamentos<br>(Stripe)"]
        E4["CRM do cliente"]
    end

    P1 --> E1 --> C1
    C1 --> C2
    C1 --> C3
    C3 <-->|"áudio criptografado"| P4
    P2 --> E2 --> C2
    P3 --> L1
    P3 --> L2
    L1 --> E3
    E3 -->|"confirmação assinada"| L3
    L2 <-->|"canal privado"| C1
    L3 <-->|"canal privado"| C1
    C2 -->|"resumo e recado"| L2
    L2 --> E4
```

- **Loja e painel:** onde a empresa contrata, paga, configura a assistente e acompanha as ligações.
- **Central de voz:** onde as ligações são atendidas, a assistente conversa e os ramais tocam.
- **Separação por empresa:** cada cliente só enxerga e só altera o que é dele.

Mais detalhes, ainda sem código, em [docs/arquitetura.md](docs/arquitetura.md).

## Segurança

Em linhas gerais:

- **Áudio criptografado nos ramais (SRTP)** e conexão protegida, ligados por padrão em todos os planos.
- **Entrada no painel sem senha:** por código enviado ao e-mail ou pela conta Google, com verificação em duas etapas opcional.
- **Pagamento pela Stripe:** os dados do cartão não passam pelos nossos servidores e não ficam guardados conosco.
- **Cada empresa isolada das outras** no painel e na central.
- **As ligações não são gravadas.** O histórico guarda quem ligou, quando e um resumo curto.
- **Cópias de segurança diárias,** criptografadas, guardadas também fora dos servidores.
- **Monitoramento contínuo,** com aviso automático quando algo sai do normal.

Leia mais em [docs/seguranca.md](docs/seguranca.md). Para avisar sobre uma falha, veja [SECURITY.md](SECURITY.md).

## Linha do tempo

| Quando | O que aconteceu |
|---|---|
| Dezembro de 2026, início | Começo do projeto e primeira ligação real atendida pela assistente |
| Dezembro de 2026 | Loja no ar: contratação, pagamento e escolha do número sem falar com ninguém |
| Dezembro de 2026 | Painel do cliente, ramais com áudio criptografado e menu por teclas |
| Dezembro de 2026 | Recado por conversa, resumo das ligações e integração com dez sistemas de CRM |
| Dezembro de 2026 | Ligar para fora e siga-me abertos a todos os planos |
| Dezembro de 2026, fim | WhatsApp pela API oficial da Meta e opção de trazer o número que a empresa já tem |

A versão com datas está em [docs/linha-do-tempo.md](docs/linha-do-tempo.md).

## Como contratar

1. Acesse **[assinar.debuga.ai](https://assinar.debuga.ai)**.
2. Escolha o plano e preencha os dados da empresa.
3. Pague com cartão, boleto ou Pix.
4. Escolha o número e ensine a assistente.

Quer conhecer melhor antes? Veja **[voz.debuga.ai](https://voz.debuga.ai)** ou ligue para **(51) 2042-0008**.

## Contato

- **Site do produto:** [voz.debuga.ai](https://voz.debuga.ai)
- **Assinar:** [assinar.debuga.ai](https://assinar.debuga.ai)
- **Painel do cliente:** [app.debuga.ai](https://app.debuga.ai/entrar)
- **Demonstração por telefone e WhatsApp:** (51) 2042-0008
- **Empresa:** [Sperry Tecnologia](https://sperrytecnologia.com.br)
- **Termos de uso e privacidade:** [termos](https://voz.debuga.ai/termos) · [privacidade](https://voz.debuga.ai/privacidade)

Mais respostas em [docs/perguntas-frequentes.md](docs/perguntas-frequentes.md).

---

<sub>© 2026 Sperry Tecnologia (I SPERRY LTDA), CNPJ 48.370.867/0001-65, Porto Alegre/RS. Todos os direitos reservados. Debuga Voz é um produto de código fechado. Veja <a href="LICENSE.md">LICENSE.md</a>.</sub>
