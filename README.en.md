<h1 align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/capa-compacta-en.svg" />
    <img src="assets/capa-en.svg" alt="Debuga Voz: the landline that answers, understands and takes messages" width="100%" />
  </picture>
</h1>

<p align="center">
  <a href="https://assinar.debuga.ai"><b>Subscribe</b></a> ·
  <a href="https://voz.debuga.ai/en"><b>Website</b></a> ·
  <a href="https://app.debuga.ai/entrar"><b>Panel</b></a> ·
  <a href="docs/en/architecture.md"><b>Architecture</b></a> ·
  <a href="docs/en/security.md"><b>Security</b></a> ·
  <a href="docs/en/faq.md"><b>FAQ</b></a>
  <br />
  <a href="README.md">Português (Brasil)</a> · English
</p>

<h3 align="center">A Brazilian landline number with a virtual assistant that answers by voice and on WhatsApp.</h3>

<p align="center">
  A business picks a landline with its city's area code. When someone calls, the assistant answers right away,<br />
  understands the request, replies with what the business taught it, hands off to the team and takes a message.<br />
  All from a web panel, with no technician and nothing to install.
</p>

<p align="center">
  <a href="https://assinar.debuga.ai"><img src="assets/botao-subscribe.svg" alt="Subscribe" height="46" /></a>
  &nbsp;
  <a href="https://voz.debuga.ai/en"><img src="assets/botao-product.svg" alt="See the product" height="46" /></a>
  &nbsp;
  <a href="https://wa.me/555120420008"><img src="assets/botao-demo-en.svg" alt="Demo by phone and WhatsApp: +55 51 2042-0008" height="46" /></a>
</p>

<p align="center">
  <sub>Want to hear it first? Call <b>+55 (51) 2042-0008</b> and talk to the demo assistant. It speaks Brazilian Portuguese.</sub>
</p>

> [!NOTE]
> This repository is the **public overview** of Debuga Voz, a product by [Sperry Tecnologia](https://github.com/SperryTecnologia). The product is closed source and its code is not here. Here you will find what it does, how it is organized at a high level, how we handle security, and how to subscribe.

<p align="center"><img src="assets/divisor.svg" alt="" width="100%" /></p>

## In three steps

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/passos-compacto-en.svg" />
    <img src="assets/passos-en.svg" alt="1. Pick a plan and a number: a landline with your city's area code. 2. Teach the assistant: one question at a time, in about 3 minutes. 3. Share the number: it answers, hands off to the team and takes messages." width="100%" />
  </picture>
</p>

## The problem we solve

Every small business misses calls. The phone rings at lunch, at night, on weekends, or three times at once. A caller who gets no answer rarely leaves a message after the beep: they call a competitor.

Debuga Voz answers those calls. The caller speaks naturally, as they would to a receptionist, and the business gets the name, the phone number and the subject so it can call back.

## What the product does

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/recursos-compacto-en.svg" />
    <img src="assets/recursos-en.svg" alt="Voice assistant, WhatsApp through Meta's official API, messages by conversation, keypad menu, extensions with encrypted audio and follow-me, CRM integration." width="100%" />
  </picture>
</p>

<details>
<summary><b>See every feature as text</b></summary>
<br />

| Feature | In a few words |
|---|---|
| **Voice virtual assistant** | Answers right away, at any hour, in Brazilian Portuguese. Replies with what the business taught it and introduces itself as a virtual assistant. |
| **WhatsApp through Meta's official API** | The same assistant that answers calls replies on the business WhatsApp. |
| **Messages by conversation** | The assistant understands the request, writes down name, phone and subject, and the business sees it in the panel with a call-back button. |
| **Keypad menu (IVR)** | The business types "Press 1 for sales" and the assistant records it in its own voice, no studio needed. Each key leads to an extension, a group or an assistant. |
| **Follow-me** | If nobody picks up the extension, the call rings the team's mobile phones, one at a time. |
| **Extensions with encrypted audio (SRTP)** | 15, 30 or 60 extensions depending on the plan, with no per-extension fee. On mobile, on a computer or on a desk phone. Connect by scanning a QR code. |
| **Outbound calls** | The team calls Brazilian landlines and mobiles from an extension. The person called sees the business number. |
| **CRM integration** | After the call, the contact and a call-back task go to the CRM the business already uses. |
| **One assistant per subject** | Each with its own name, voice and knowledge, per number or per menu key. |
| **Eight Brazilian voices** | Four female and four male. You can listen before you choose. |
| **Real-time panel** | Shows who is calling now, who answered, and a short summary of the request. Reports in PDF and Excel. |
| **Bring your number** | A business that already has a Brazilian landline can move it to Debuga Voz. |

</details>

**CRM systems already connected:** Agendor, Pipedrive, RD Station CRM, HubSpot, Kommo, Bitrix24, Zoho CRM, Ollow (formerly Moskit), Ploomes and Salesforce. For the rest there is a generic connector (webhook).

<sub>Summaries and messages are automatic and may contain mistakes. The brands mentioned belong to their owners, with no partnership, sponsorship or endorsement. Some of these systems only allow the connection on certain plans of theirs.</sub>

## How a call is answered

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
flowchart LR
    A["Customer calls the<br>business landline"] --> B{"How did the business<br>set it up?"}
    B -->|"Assistant"| C["Virtual assistant<br>answers and talks"]
    B -->|"Keypad menu"| D["Press 1 for sales,<br>2 for billing..."]
    C -->|"Knows the answer"| E["Replies with what<br>the business taught it"]
    C -->|"Caller asks for a person"| F["Transfers to the right<br>extension or group"]
    C -->|"Nobody is available"| G["Takes a message:<br>name, phone and subject"]
    D --> F
    D --> C
    F -->|"No answer"| H["Follow-me: rings the<br>team's mobile phones"]
    E --> I["Panel: history,<br>summary and messages"]
    G --> I
    H --> I
    I --> J["The business CRM<br>and e-mail alerts"]
```

## Panel screens

<table>
  <tr>
    <td width="33%" valign="top"><a href="assets/tela-ensinar-assistente.png"><img src="assets/tela-ensinar-assistente.png" alt="Activation screen: choosing the line of business and the assistant's name" /></a></td>
    <td width="33%" valign="top"><a href="assets/tela-menu-por-teclas.png"><img src="assets/tela-menu-por-teclas.png" alt="Keypad menu screen, with the options and who answers each key" /></a></td>
    <td width="33%" valign="top"><a href="assets/tela-integracoes-crm.png"><img src="assets/tela-integracoes-crm.png" alt="Integrations screen, with the available CRM systems" /></a></td>
  </tr>
  <tr>
    <td valign="top"><b>Teaching the assistant</b><br /><sub>One question at a time. Each line of business ships with ready rules.</sub></td>
    <td valign="top"><b>Keypad menu</b><br /><sub>The business types, the assistant records.</sub></td>
    <td valign="top"><b>Integrations</b><br /><sub>Calls reach the CRM.</sub></td>
  </tr>
</table>

<sub>Screens use sample data. These screenshots come from the Portuguese version of the panel, which also has an English version. No customer data appears in this repository. Click to enlarge.</sub>

## Who it is for

Businesses that depend on answering the phone well and do not have a full-time front desk.

| Law and accounting firms | Clinics and medical offices | Real estate agencies | Repair and services | Shops and commerce |
|:---:|:---:|:---:|:---:|:---:|

The panel ships with ready-made rules and questions for twenty lines of business. Anyone who does not fit picks "Other" and writes their own.

## Plans and pricing

<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/planos-compacto-en.svg" />
    <img src="assets/planos-en.svg" alt="Monthly plans. Essential: US$ 49. Professional: US$ 149. Business: US$ 349." width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://assinar.debuga.ai/?plano=essencial"><b>Subscribe to Essential</b></a> ·
  <a href="https://assinar.debuga.ai/?plano=profissional"><b>Subscribe to Professional</b></a> ·
  <a href="https://assinar.debuga.ai/?plano=empresa"><b>Subscribe to Business</b></a>
</p>

**In every plan:** keypad menu, follow-me and groups, messages and history, CRM integration, WhatsApp through Meta's official API, and encrypted audio (SRTP) on extensions. No setup fee and no lock-in contract.

<details>
<summary><b>See the table and the rules as text</b></summary>
<br />

| | **Essential** | **Professional** | **Business** |
|---|---|---|---|
| **Price in US dollars** | **US$ 49** | **US$ 149** | **US$ 349** |
| **Price in Brazil** | R$ 197 | R$ 697 | R$ 1,597 |
| Assistant minutes per month | 100 | 1,000 | 2,500 |
| Assistants | 1 | up to 3 | up to 10 |
| Landline numbers | 1 | 2 | 5 |
| Extensions | up to 15 | up to 30 | up to 60 |
| Simultaneous calls | 5 | 10 | 15 |

- Unused minutes roll over to the next month.
- If the minutes run out, the line does not go silent: the call rings the team or goes to the keypad menu.
- You can buy more minutes whenever you want.
- Meta may charge separately for WhatsApp messages.
- Need more than the Business plan? There is a custom plan form on the site.

</details>

<sub>The prices and rules that apply are always the ones published at <a href="https://assinar.debuga.ai">assinar.debuga.ai</a> and in the <a href="https://voz.debuga.ai/termos">terms of use</a>.</sub>

## High-level architecture

The product has two parts that run separately and talk over a private, encrypted channel.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
flowchart TB
    subgraph People["Who uses it"]
        P1["Callers"]
        P2["People writing<br>on WhatsApp"]
        P3["Customer business<br>(panel in the browser)"]
        P4["The business team<br>(extensions)"]
    end

    subgraph Store["Store and panel"]
        L1["Sales and<br>sign-up pages"]
        L2["Customer panel"]
        L3["Billing and<br>minute balance"]
    end

    subgraph Voice["Voice core"]
        C1["Call handling"]
        C2["Real-time<br>virtual assistant"]
        C3["Keypad menu,<br>extensions, follow-me"]
    end

    subgraph External["External services"]
        E1["Telephone network"]
        E2["WhatsApp<br>(Meta's official API)"]
        E3["Payments<br>(Stripe)"]
        E4["Customer CRM"]
    end

    P1 --> E1 --> C1
    C1 --> C2
    C1 --> C3
    C3 <-->|"encrypted audio"| P4
    P2 --> E2 --> C2
    P3 --> L1
    P3 --> L2
    L1 --> E3
    E3 -->|"signed confirmation"| L3
    L2 <-->|"private channel"| C1
    L3 <-->|"private channel"| C1
    C2 -->|"summary and message"| L2
    L2 --> E4
```

| Part | What it does |
|---|---|
| **Store and panel** | Where a business signs up, pays, sets up the assistant and follows its calls. |
| **Voice core** | Where calls are answered, the assistant talks and extensions ring. |
| **Per-business separation** | Each customer only sees and changes what belongs to it. |

More detail, still without code, in [docs/en/architecture.md](docs/en/architecture.md).

## Security

| | |
|---|---|
| **Encrypted audio on extensions (SRTP)** | On by default in every plan, over a protected connection. |
| **Passwordless sign-in** | A code sent by e-mail or a Google account, with optional two-step verification. |
| **Payments by Stripe** | Card data does not pass through our servers and is not stored by us. |
| **Each business isolated from the others** | In the panel and in the voice core. |
| **Calls are not recorded** | The history keeps who called, when, and a short summary. |
| **Daily backups** | Encrypted, also kept outside the servers. |
| **Continuous monitoring** | Automatic alerts when something is off. |

Read more in [docs/en/security.md](docs/en/security.md). To report an issue, see [SECURITY.md](SECURITY.md).

## Timeline

| When | What happened |
|---|---|
| Early December 2026 | Cloud edition start, on top of a phone system that had been in an internal pilot since November 2026, and first real call answered by the assistant |
| December 2026 | Store live: sign-up, payment and number choice with no human in the loop |
| December 2026 | Customer panel, extensions with encrypted audio, and keypad menu |
| December 2026 | Messages by conversation, call summaries, and integration with ten CRM systems |
| December 2026 | Outbound calls and follow-me open to every plan |
| Late December 2026 | WhatsApp through Meta's official API, and the option to bring an existing number |

The dated version is in [docs/en/timeline.md](docs/en/timeline.md).

## How to subscribe

1. Go to **[assinar.debuga.ai](https://assinar.debuga.ai)**.
2. Pick a plan and fill in the business details.
3. Pay by card. In Brazil, boleto and Pix are also accepted.
4. Choose the number and teach the assistant.

<p align="center">
  <a href="https://assinar.debuga.ai"><img src="assets/botao-subscribe.svg" alt="Subscribe" height="46" /></a>
  &nbsp;
  <a href="https://voz.debuga.ai/en"><img src="assets/botao-product.svg" alt="See the product" height="46" /></a>
</p>

## Contact

| | |
|---|---|
| **Product site** | [voz.debuga.ai/en](https://voz.debuga.ai/en) |
| **Subscribe** | [assinar.debuga.ai](https://assinar.debuga.ai) |
| **Customer panel** | [app.debuga.ai](https://app.debuga.ai/entrar) |
| **Demo by phone and WhatsApp** | +55 (51) 2042-0008 |
| **Company** | [Sperry Tecnologia](https://www.sperrytecnologia.com.br) · [GitHub profile](https://github.com/SperryTecnologia) |
| **Terms and privacy** | [terms](https://voz.debuga.ai/termos) · [privacy](https://voz.debuga.ai/privacidade) |
| **More answers** | [FAQ](docs/en/faq.md) |
| **Debuga ecosystem** | [debuga-ecosystem](https://github.com/SperryTecnologia/debuga-ecosystem) |

<p align="center"><img src="assets/divisor.svg" alt="" width="100%" /></p>

<p align="center">
  <sub>© 2026 Sperry Tecnologia (I SPERRY LTDA), Porto Alegre, Brazil. All rights reserved.<br />Debuga Voz is a closed-source product. See <a href="LICENSE.md">LICENSE.md</a>.</sub>
</p>
