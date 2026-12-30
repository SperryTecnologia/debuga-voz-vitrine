<p align="center">
  <img src="assets/capa.svg" alt="Debuga Voz: the landline number that answers, understands and takes messages" width="100%">
</p>

<p align="center">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://assinar.debuga.ai"><strong>Subscribe</strong></a> ·
  <a href="https://voz.debuga.ai/en">Product site</a> ·
  <a href="https://app.debuga.ai/entrar">Customer panel</a> ·
  <a href="docs/en/architecture.md">Architecture</a> ·
  <a href="docs/en/security.md">Security</a> ·
  <a href="docs/en/faq.md">FAQ</a>
</p>

# Debuga Voz

**A Brazilian landline number with a virtual assistant that answers by voice and on WhatsApp.**

A business picks a landline number with its city's area code. When someone calls, the assistant answers right away, understands what the caller wants, replies with what the business taught it, hands the call to the team when needed, and takes a message. Everything is set up in a web panel, with no technician and nothing to install.

> **Want to hear it first?** Call **+55 (51) 2042-0008** and talk to the demo assistant. It introduces itself as a virtual assistant and speaks Brazilian Portuguese.

Debuga Voz is a product by [Sperry Tecnologia](https://sperrytecnologia.com.br) (I SPERRY LTDA), based in Porto Alegre, Brazil.

> [!NOTE]
> This repository is the **public overview** of the product. Debuga Voz is closed source and its code is not here. Here you will find what the product does, how it is organized at a high level, how we handle security, and how to subscribe.

## Contents

- [The problem we solve](#the-problem-we-solve)
- [How it works](#how-it-works)
- [What the product does](#what-the-product-does)
- [Panel screens](#panel-screens)
- [Who it is for](#who-it-is-for)
- [Plans and pricing](#plans-and-pricing)
- [High-level architecture](#high-level-architecture)
- [Security](#security)
- [Timeline](#timeline)
- [How to subscribe](#how-to-subscribe)
- [Contact](#contact)

## The problem we solve

Every small business misses calls. The phone rings at lunch, at night, on weekends, or three times at once. A caller who gets no answer rarely leaves a message after the beep: they call a competitor.

Debuga Voz answers those calls. The caller speaks naturally, as they would to a receptionist, and the business gets the name, the phone number and the subject so it can call back.

## How it works

```mermaid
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

Three steps for a new customer:

1. **Pick a plan and a number.** A landline with your city's area code.
2. **Teach the assistant.** One question at a time, in about 3 minutes. For the most common lines of business, rules and questions come ready.
3. **Share the number.** From then on the assistant answers, and the business follows everything in the panel.

## What the product does

| | Feature | In a few words |
|---|---|---|
| 🎙️ | **Voice virtual assistant** | Answers right away, at any hour, in Brazilian Portuguese. Replies with what the business taught it and introduces itself as a virtual assistant. |
| 💬 | **WhatsApp through Meta's official API** | The same assistant that answers calls replies on the business WhatsApp. Phone and WhatsApp in one place. |
| 📝 | **Messages by conversation** | Nobody likes talking after the beep. The assistant understands the request, writes down name, phone and subject, and the business sees it in the panel with a call-back button. |
| 🔢 | **Keypad menu (IVR)** | The business types "Press 1 for sales" and the assistant records it in its own voice, no studio needed. Each key leads to an extension, a group or an assistant. |
| 📱 | **Follow-me** | If nobody picks up the extension, the call rings the team's mobile phones, one at a time. |
| ☎️ | **Extensions with encrypted audio (SRTP)** | 15, 30 or 60 extensions depending on the plan, with no per-extension fee. On mobile, on a computer or on a desk phone. Connect by scanning a QR code. |
| 📤 | **Outbound calls** | The team calls Brazilian landlines and mobiles from an extension. The person called sees the business number. |
| 🔗 | **CRM integration** | After the call, the contact and a call-back task go to the CRM the business already uses. Ten systems ready, plus a connector for the rest. |
| 🧑‍🤝‍🧑 | **One assistant per subject** | Each with its own name, voice and knowledge, per number or per menu key. |
| 🗣️ | **Eight Brazilian voices** | Four female and four male. You can listen before you choose. |
| 📊 | **Real-time panel** | Shows who is calling now, who answered, and a short summary of what the caller asked for. Reports in PDF and Excel. |
| 🔁 | **Bring your number** | A business that already has a Brazilian landline can move it to Debuga Voz. |

Summaries and messages are produced automatically and may contain mistakes. When in doubt, the business checks with the caller.

### CRM systems already connected

Agendor, Pipedrive, RD Station CRM, HubSpot, Kommo, Bitrix24, Zoho CRM, Ollow (formerly Moskit), Ploomes and Salesforce. For other systems there is a generic connector (webhook).

<sub>The brands mentioned belong to their owners. No partnership, sponsorship or endorsement is implied. Some of these systems only allow the connection on certain plans of theirs.</sub>

## Panel screens

The screens below use sample data and are shown in Portuguese, the language of the panel today. No customer data appears in this repository.

**Teaching the assistant: one question at a time**

<img src="assets/tela-ensinar-assistente.png" alt="Activation screen: choosing the line of business and the assistant's name" width="760">

**Keypad menu: the business types, the assistant records**

<img src="assets/tela-menu-por-teclas.png" alt="Keypad menu screen, with the options and who answers each key" width="760">

**Integrations: calls reach the CRM**

<img src="assets/tela-integracoes-crm.png" alt="Integrations screen, with the available CRM systems" width="760">

## Who it is for

Businesses that depend on answering the phone well and do not have a full-time front desk:

- **Law and accounting firms**
- **Clinics and medical offices**
- **Real estate agencies**
- **Repair shops and service providers**
- **Shops and local commerce**

The panel ships with ready-made rules and questions for twenty lines of business. Anyone who does not fit picks "Other" and writes their own.

## Plans and pricing

Monthly price, with no setup fee and no lock-in contract.

| | **Essential** | **Professional** | **Business** |
|---|---|---|---|
| **Price in US dollars** | **US$ 49** | **US$ 149** | **US$ 349** |
| **Price in Brazil** | R$ 197 | R$ 697 | R$ 1,597 |
| Assistant minutes per month | 100 | 1,000 | 2,500 |
| Assistants | 1 | up to 3 | up to 10 |
| Landline numbers | 1 | 2 | 5 |
| Extensions | up to 15 | up to 30 | up to 60 |
| Simultaneous calls | 5 | 10 | 15 |

**In every plan:** keypad menu, follow-me and groups, messages and history, CRM integration, WhatsApp through Meta's official API, and encrypted audio (SRTP) on extensions.

- Unused minutes roll over to the next month.
- If the minutes run out, the line does not go silent: the call rings the team or goes to the keypad menu.
- You can buy more minutes whenever you want.
- Meta may charge separately for WhatsApp messages.
- Need more than the Business plan? There is a custom plan form on the site.

The prices and rules that apply are always the ones published at [assinar.debuga.ai](https://assinar.debuga.ai) and in the [terms of use](https://voz.debuga.ai/termos).

## High-level architecture

The product has two parts that run separately and talk over a private, encrypted channel.

```mermaid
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

- **Store and panel:** where a business signs up, pays, sets up the assistant and follows its calls.
- **Voice core:** where calls are answered, the assistant talks and extensions ring.
- **Per-business separation:** each customer only sees and changes what belongs to it.

More detail, still without code, in [docs/en/architecture.md](docs/en/architecture.md).

## Security

In general terms:

- **Encrypted audio on extensions (SRTP)** and a protected connection, on by default in every plan.
- **Passwordless sign-in:** a code sent by e-mail or a Google account, with optional two-step verification.
- **Payments by Stripe:** card data does not pass through our servers and is not stored by us.
- **Each business isolated from the others** in the panel and in the voice core.
- **Calls are not recorded.** The history keeps who called, when, and a short summary.
- **Daily encrypted backups,** also kept outside the servers.
- **Continuous monitoring,** with automatic alerts when something is off.

Read more in [docs/en/security.md](docs/en/security.md). To report an issue, see [SECURITY.md](SECURITY.md).

## Timeline

| When | What happened |
|---|---|
| Early December 2026 | Project start and first real call answered by the assistant |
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

Want to know more first? See **[voz.debuga.ai/en](https://voz.debuga.ai/en)** or call **+55 (51) 2042-0008**.

## Contact

- **Product site:** [voz.debuga.ai/en](https://voz.debuga.ai/en)
- **Subscribe:** [assinar.debuga.ai](https://assinar.debuga.ai)
- **Customer panel:** [app.debuga.ai](https://app.debuga.ai/entrar)
- **Demo by phone and WhatsApp:** +55 (51) 2042-0008
- **Company:** [Sperry Tecnologia](https://sperrytecnologia.com.br)
- **Terms of use and privacy:** [terms](https://voz.debuga.ai/termos) · [privacy](https://voz.debuga.ai/privacidade)

More answers in [docs/en/faq.md](docs/en/faq.md).

---

<sub>© 2026 Sperry Tecnologia (I SPERRY LTDA), Porto Alegre, Brazil. All rights reserved. Debuga Voz is a closed-source product. See <a href="LICENSE.md">LICENSE.md</a>.</sub>
