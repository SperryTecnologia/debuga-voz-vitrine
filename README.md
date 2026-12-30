<h1 align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/capa-compacta.svg" />
    <img src="assets/capa.svg" alt="Debuga Voz: número fixo que atende, entende e anota o recado" width="100%" />
  </picture>
</h1>

<p align="center">
  <a href="https://assinar.debuga.ai"><b>Assinar</b></a> ·
  <a href="https://voz.debuga.ai"><b>Site</b></a> ·
  <a href="https://app.debuga.ai/entrar"><b>Painel</b></a> ·
  <a href="docs/arquitetura.md"><b>Arquitetura</b></a> ·
  <a href="docs/seguranca.md"><b>Segurança</b></a> ·
  <a href="docs/perguntas-frequentes.md"><b>Perguntas</b></a>
  <br />
  Português (Brasil) · <a href="README.en.md">English</a>
</p>

<h3 align="center">Número fixo brasileiro com uma assistente virtual que atende por voz e por WhatsApp.</h3>

<p align="center">
  A empresa escolhe um número fixo com o DDD da cidade. Quando alguém liga, a assistente atende na hora,<br />
  entende o pedido, responde o que a empresa ensinou, passa para a equipe e anota o recado.<br />
  Tudo pelo painel, sem técnico e sem instalar nada.
</p>

<p align="center">
  <a href="https://assinar.debuga.ai"><img src="assets/botao-assinar.svg" alt="Assinar agora" height="46" /></a>
  &nbsp;
  <a href="https://voz.debuga.ai"><img src="assets/botao-conhecer.svg" alt="Conhecer o produto" height="46" /></a>
  &nbsp;
  <a href="https://wa.me/555120420008"><img src="assets/botao-demo.svg" alt="Demonstração por telefone e WhatsApp: (51) 2042-0008" height="46" /></a>
</p>

<p align="center">
  <sub>Quer ouvir antes de ler? Ligue para <b>(51) 2042-0008</b> e converse com a assistente de demonstração.</sub>
</p>

> [!NOTE]
> Este repositório é a **apresentação pública** do Debuga Voz, um produto da [Sperry Tecnologia](https://github.com/SperryTecnologia). O código é fechado e não está aqui. Aqui você encontra o que o produto faz, como ele é organizado por dentro em linhas gerais, como cuidamos da segurança e como contratar.

<p align="center"><img src="assets/divisor.svg" alt="" width="100%" /></p>

## Em três passos

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/passos-compacto.svg" />
    <img src="assets/passos.svg" alt="1. Escolha o plano e o número: fixo, com o DDD da sua cidade. 2. Ensine a assistente: uma pergunta por vez, em cerca de 3 minutos. 3. Divulgue o número: ela atende, passa para a equipe e anota recado." width="100%" />
  </picture>
</p>

## O problema que resolvemos

Toda empresa pequena perde ligação. O telefone toca na hora do almoço, de noite, no fim de semana, ou toca três vezes ao mesmo tempo. Quem liga e não é atendido quase nunca deixa recado depois do bipe: liga para o concorrente.

O Debuga Voz atende essas ligações. A pessoa fala normalmente, como falaria com uma recepcionista, e a empresa recebe o nome, o telefone e o assunto para ligar de volta.

## O que o produto faz

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/recursos-compacto.svg" />
    <img src="assets/recursos.svg" alt="Assistente por voz, WhatsApp pela API oficial da Meta, recado que conversa, menu por teclas, ramais com áudio criptografado e siga-me, integração com CRM." width="100%" />
  </picture>
</p>

<details>
<summary><b>Ver todos os recursos em texto</b></summary>
<br />

| Recurso | Em poucas palavras |
|---|---|
| **Assistente virtual por voz** | Atende na hora, a qualquer hora, e conversa em português do Brasil. Responde o que a empresa ensinou e se apresenta como assistente virtual. |
| **WhatsApp pela API oficial da Meta** | A mesma assistente que atende as ligações responde no WhatsApp da empresa. |
| **Recado que conversa** | A assistente entende o pedido, anota nome, telefone e assunto, e a empresa vê no painel com o botão de ligar de volta. |
| **Menu por teclas (URA)** | A empresa escreve "Digite 1 para vendas" e a assistente grava com a voz dela, sem estúdio. Cada tecla leva a um ramal, a um grupo ou a uma assistente. |
| **Siga-me** | Se ninguém atender no ramal, a ligação toca no celular da equipe, um de cada vez. |
| **Ramais com áudio criptografado (SRTP)** | 15, 30 ou 60 ramais conforme o plano, sem pagar por ramal. No celular, no computador ou em telefone de mesa. Conecta lendo um QR code. |
| **Ligar para fora** | A equipe liga pelo ramal para fixos e celulares do Brasil. Quem atende vê o número da empresa. |
| **Integração com CRM** | Depois da ligação, o contato e a tarefa de retorno vão para o CRM que a empresa já usa. |
| **Uma assistente para cada assunto** | Cada uma com nome, voz e conhecimento próprios, por número ou por tecla do menu. |
| **Oito vozes brasileiras** | Quatro femininas e quatro masculinas. Dá para ouvir antes de escolher. |
| **Painel em tempo real** | Mostra quem está ligando agora, quem atendeu e um resumo curto do pedido. Relatórios em PDF e Excel. |
| **Traga o seu número** | Quem já tem um fixo pode trazer o número para o Debuga Voz. |

</details>

**Sistemas de CRM já conectados:** Agendor, Pipedrive, RD Station CRM, HubSpot, Kommo, Bitrix24, Zoho CRM, Ollow (antigo Moskit), Ploomes e Salesforce. Para os demais, há um conector genérico (webhook).

<sub>Os resumos e os recados são automáticos e podem ter erros. As marcas citadas pertencem aos seus donos, sem parceria, patrocínio nem endosso. Alguns desses sistemas só permitem a conexão em certos planos deles.</sub>

## Como uma ligação é atendida

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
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

## Telas do painel

<table>
  <tr>
    <td width="33%" valign="top"><a href="assets/tela-ensinar-assistente.png"><img src="assets/tela-ensinar-assistente.png" alt="Tela de ativação: escolher o ramo da empresa e o nome da assistente" /></a></td>
    <td width="33%" valign="top"><a href="assets/tela-menu-por-teclas.png"><img src="assets/tela-menu-por-teclas.png" alt="Tela do menu por teclas, com as opções e quem atende cada tecla" /></a></td>
    <td width="33%" valign="top"><a href="assets/tela-integracoes-crm.png"><img src="assets/tela-integracoes-crm.png" alt="Tela de integrações, com os sistemas de CRM disponíveis" /></a></td>
  </tr>
  <tr>
    <td valign="top"><b>Ensinar a assistente</b><br /><sub>Uma pergunta por vez. O ramo já traz regras prontas.</sub></td>
    <td valign="top"><b>Menu por teclas</b><br /><sub>A empresa escreve, a assistente grava.</sub></td>
    <td valign="top"><b>Integrações</b><br /><sub>As ligações chegam ao CRM.</sub></td>
  </tr>
</table>

<sub>As telas usam dados de exemplo. Nenhum dado de cliente aparece neste repositório. Clique para ampliar.</sub>

## Para quem é

Para empresas que vivem de atender bem o telefone e não têm uma recepção o dia inteiro.

| Advocacia e contabilidade | Clínicas e consultórios | Imobiliárias | Assistência técnica e serviços | Lojas e comércio |
|:---:|:---:|:---:|:---:|:---:|

O painel já traz regras e perguntas prontas para vinte ramos. Quem não se encaixa em nenhum escolhe "Outro" e escreve do seu jeito.

## Planos e preços

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/planos-compacto.svg" />
    <img src="assets/planos.svg" alt="Planos por mês. Essencial: R$ 197 ou US$ 49. Profissional: R$ 697 ou US$ 149. Empresa: R$ 1.597 ou US$ 349." width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://assinar.debuga.ai/?plano=essencial"><b>Assinar o Essencial</b></a> ·
  <a href="https://assinar.debuga.ai/?plano=profissional"><b>Assinar o Profissional</b></a> ·
  <a href="https://assinar.debuga.ai/?plano=empresa"><b>Assinar o Empresa</b></a>
</p>

**Em todos os planos:** menu por teclas, siga-me e grupos, recados e histórico, integração com CRM, WhatsApp pela API oficial da Meta e áudio criptografado (SRTP) nos ramais. Sem taxa de instalação e sem fidelidade.

<details>
<summary><b>Ver a tabela e as regras em texto</b></summary>
<br />

| | **Essencial** | **Profissional** | **Empresa** |
|---|---|---|---|
| **Preço no Brasil** | **R$ 197** | **R$ 697** | **R$ 1.597** |
| **Preço em dólar** | US$ 49 | US$ 149 | US$ 349 |
| Minutos da assistente por mês | 100 | 1.000 | 2.500 |
| Assistentes | 1 | até 3 | até 10 |
| Números fixos | 1 | 2 | 5 |
| Ramais | até 15 | até 30 | até 60 |
| Ligações ao mesmo tempo | 5 | 10 | 15 |

- Os minutos que sobram acumulam para o mês seguinte.
- Se os minutos acabarem, a linha não fica muda: a ligação toca na equipe ou cai no menu.
- Dá para comprar mais minutos quando quiser, a partir de R$ 35.
- A Meta pode cobrar à parte pelas mensagens do WhatsApp.
- Precisa de mais do que o plano Empresa? Há um formulário para plano sob medida no site.

</details>

<sub>Os valores e as regras que valem são sempre os publicados em <a href="https://assinar.debuga.ai">assinar.debuga.ai</a> e nos <a href="https://voz.debuga.ai/termos">termos de uso</a>.</sub>

## Arquitetura em alto nível

O produto tem duas partes que rodam separadas e conversam por um canal privado e criptografado.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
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

| Parte | O que faz |
|---|---|
| **Loja e painel** | Onde a empresa contrata, paga, configura a assistente e acompanha as ligações. |
| **Central de voz** | Onde as ligações são atendidas, a assistente conversa e os ramais tocam. |
| **Separação por empresa** | Cada cliente só enxerga e só altera o que é dele. |

Mais detalhes, ainda sem código, em [docs/arquitetura.md](docs/arquitetura.md).

## Segurança

| | |
|---|---|
| **Áudio criptografado nos ramais (SRTP)** | Ligado por padrão em todos os planos, com conexão protegida. |
| **Entrada no painel sem senha** | Código enviado ao e-mail ou conta Google, com verificação em duas etapas opcional. |
| **Pagamento pela Stripe** | Os dados do cartão não passam pelos nossos servidores e não ficam guardados conosco. |
| **Cada empresa isolada das outras** | No painel e na central. |
| **Ligações não são gravadas** | O histórico guarda quem ligou, quando e um resumo curto. |
| **Cópias de segurança diárias** | Criptografadas, guardadas também fora dos servidores. |
| **Monitoramento contínuo** | Aviso automático quando algo sai do normal. |

Leia mais em [docs/seguranca.md](docs/seguranca.md). Para avisar sobre uma falha, veja [SECURITY.md](SECURITY.md).

## Linha do tempo

| Quando | O que aconteceu |
|---|---|
| Dezembro de 2026, início | Começo da edição na nuvem, sobre uma central que já tinha piloto interno desde novembro de 2026, e primeira ligação real atendida pela assistente |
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

<p align="center">
  <a href="https://assinar.debuga.ai"><img src="assets/botao-assinar.svg" alt="Assinar agora" height="46" /></a>
  &nbsp;
  <a href="https://voz.debuga.ai"><img src="assets/botao-conhecer.svg" alt="Conhecer o produto" height="46" /></a>
</p>

## Contato

| | |
|---|---|
| **Site do produto** | [voz.debuga.ai](https://voz.debuga.ai) |
| **Assinar** | [assinar.debuga.ai](https://assinar.debuga.ai) |
| **Painel do cliente** | [app.debuga.ai](https://app.debuga.ai/entrar) |
| **Demonstração por telefone e WhatsApp** | (51) 2042-0008 |
| **Empresa** | [Sperry Tecnologia](https://www.sperrytecnologia.com.br) · [perfil no GitHub](https://github.com/SperryTecnologia) |
| **Termos e privacidade** | [termos](https://voz.debuga.ai/termos) · [privacidade](https://voz.debuga.ai/privacidade) |
| **Mais respostas** | [perguntas frequentes](docs/perguntas-frequentes.md) |
| **Ecossistema Debuga** | [debuga-ecosystem](https://github.com/SperryTecnologia/debuga-ecosystem/blob/main/README.pt-BR.md) |

<p align="center"><img src="assets/divisor.svg" alt="" width="100%" /></p>

<p align="center">
  <sub>© 2026 Sperry Tecnologia (I SPERRY LTDA), CNPJ 48.370.867/0001-65, Porto Alegre/RS. Todos os direitos reservados.<br />Debuga Voz é um produto de código fechado. Veja <a href="LICENSE.md">LICENSE.md</a>.</sub>
</p>
