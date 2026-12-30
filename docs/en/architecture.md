# High-level architecture

[Back to overview](../../README.en.md) · [Português](../arquitetura.md)

This page explains how Debuga Voz is organized inside, without showing code and without details that only matter to those who operate the service.

## The two parts of the product

Debuga Voz has two parts that run in separate environments:

| Part | What it does |
|---|---|
| **Store and panel** | Sales pages, sign-up, billing, minute balance, and the panel where a business sets up and follows everything. |
| **Voice core** | Answers calls, runs the virtual assistant, rings extensions, and handles the keypad menu and follow-me. |

The two talk over a private, encrypted channel. The voice core is not exposed to the internet beyond what telephony needs.

**Why separate them?** Because they are different jobs. The store must always be ready to sell and to show the panel. The voice core needs fast response for speech. Kept apart, a spike in site visits does not disturb a call in progress, and each part can grow on its own.

## The path of a call

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
sequenceDiagram
    autonumber
    participant Q as Caller
    participant T as Telephone network
    participant C as Voice core
    participant A as Virtual assistant
    participant R as Team extension
    participant P as Business panel
    participant S as Business CRM

    Q->>T: Calls the landline number
    T->>C: Delivers the call
    C->>C: Checks which business owns the number<br>and how it wants to be answered
    C->>A: Opens the conversation with what the business taught
    A-->>Q: Answers and talks
    alt Caller asks to speak with someone
        A->>C: Requests a transfer to a registered destination
        C->>R: Rings the extension or group (encrypted audio)
        R-->>Q: The team answers
    else Nobody is available
        A-->>Q: Takes name, phone and subject, and confirms
    end
    C->>P: Records the call, the summary and the message
    P->>S: Sends the contact and the call-back task
```

Points worth noting:

- **The assistant only transfers calls to destinations the business itself registered.** It does not dial a number someone dictated during the conversation.
- **Minute usage is counted in the voice core and checked in the store.** The balance a business sees in the panel comes from a single ledger, entry by entry.
- **If the assistant cannot answer,** the call goes on to the team or to the menu. The line does not go silent.

## The path of a WhatsApp message

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
flowchart LR
    A["Someone writes to the<br>business WhatsApp"] --> B["Meta's<br>official API"]
    B --> C["Debuga Voz checks<br>which business it is"]
    C --> D["The same assistant<br>from the calls replies"]
    D --> E{"Is a person<br>needed?"}
    E -->|"No"| F["Replies with what<br>the business taught it"]
    E -->|"Yes"| G["Takes a message or<br>hands off to the team"]
    F --> H["Business panel"]
    G --> H
```

The connection uses Meta's official API. The assistant replies to text. It does not listen to audio messages or open photos.

## The path of a sign-up

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, Segoe UI, Helvetica, Arial, sans-serif","primaryColor":"#0a0d09","primaryTextColor":"#eef0e6","primaryBorderColor":"#9caf7a","lineColor":"#71815b","textColor":"#8a9a70","secondaryColor":"#11160f","tertiaryColor":"#050705","tertiaryTextColor":"#bacd98","clusterBkg":"#050705","clusterBorder":"#2b3521","titleColor":"#bacd98","edgeLabelBackground":"#11160f","actorBkg":"#0a0d09","actorBorder":"#9caf7a","actorTextColor":"#eef0e6","actorLineColor":"#71815b","signalColor":"#71815b","signalTextColor":"#8a9a70","labelBoxBkgColor":"#11160f","labelBoxBorderColor":"#71815b","labelTextColor":"#bacd98","loopTextColor":"#8a9a70","noteBkgColor":"#11160f","noteTextColor":"#eef0e6","noteBorderColor":"#71815b","sequenceNumberColor":"#0b0e0b","cScale0":"#1c2616","cScale1":"#26331c","cScale2":"#2f3f22","cScale3":"#3a4d2a","cScale4":"#465c33","cScale5":"#536c3d","cScaleLabel0":"#eef0e6","cScaleLabel1":"#eef0e6","cScaleLabel2":"#eef0e6","cScaleLabel3":"#eef0e6","cScaleLabel4":"#eef0e6","cScaleLabel5":"#eef0e6"}}}%%
flowchart LR
    A["Business picks a plan<br>at assinar.debuga.ai"] --> B["Payment on Stripe: card,<br>or boleto and Pix in Brazil"]
    B --> C["Signed confirmation<br>reaches the store"]
    C --> D["Business chooses the number<br>and teaches the assistant"]
    D --> E["Voice core receives<br>the configuration"]
    E --> F["Number answering"]
```

Nobody on our team has to step in. From payment to a number answering calls, the business does it all on its own.

## How the project is built

- **A single repository,** split into applications (store and voice core) and smaller reusable blocks: billing, minute balance, call history, business hours, extensions, integrations and monitoring.
- **Automated tests** in every block, plus full-journey tests from sign-up to account closure.
- **Versioned releases.** Each delivery has a number, can be checked and can be rolled back.
- **New features start switched off.** Features are proven on a real call before they are opened to customers.
- **Load testing** in a test environment, before opening sales, with thousands of registered extensions and dozens of simultaneous calls.

## What is not on this page

On purpose, this repository has no code, server names, internal addresses, suppliers, protection limits or anti-fraud rules. That protects customers and the service.

Technical questions for a commercial evaluation? Reach us through the channels in the [overview](../../README.en.md#contact).
