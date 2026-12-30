# Security

[Back to overview](../../README.en.md) · [Português](../seguranca.md)

How Debuga Voz handles security, in general terms. We do not publish configuration details, protection limits or anti-fraud rules, because that would help anyone trying to abuse the service.

## Calls and extensions

- **Encrypted audio (SRTP) on extensions,** on by default in every plan.
- **Protected extension connection (TLS).** Desk phones must support TLS and SRTP to work.
- **Calls are not recorded.** The history keeps who called, when, who answered and a short summary of the request.
- **The assistant only transfers calls to destinations the business registered.**
- **The assistant introduces itself as a virtual assistant.** Callers know who they are talking to.

## Account and panel

- **Passwordless sign-in:** a code sent by e-mail or a Google account. There is no password to leak.
- **Optional two-step verification** with an authenticator app.
- **Protected sessions** that expire and can be ended by the customer.
- **Each business only reaches what belongs to it.** Separation between customers is checked on the server on every request.
- **Sensitive actions ask for confirmation,** such as cancelling the plan or closing the account.

## Payments

- **Handled by Stripe.** Card data is typed directly into Stripe's environment and is not stored by us.
- **Only what Stripe confirms counts as paid,** through a signed notification. The return page alone unlocks nothing.
- **The minute balance comes from a ledger:** every credit and every debit is recorded and can be checked.

## WhatsApp

- **Connected through Meta's official API.**
- **The assistant replies to text.** It does not listen to audio messages or open photos.

## Data and privacy

- **We keep the minimum needed** for the service to work and for the business to follow its calls.
- **Call history for up to 12 months.**
- **Only call data goes to the CRM:** contact, call and call-back task.
- **Customers delete their own data** in the panel and can close the account on their own.
- The full policy is at [voz.debuga.ai/privacidade](https://voz.debuga.ai/privacidade).

## Operations

- **Separate environments** for the store and the voice core, linked by a private, encrypted channel.
- **Services run with the least permissions needed.**
- **Daily encrypted backups,** with a copy kept outside the servers.
- **Continuous monitoring,** with automatic alerts for outages, errors and unusual usage.
- **Abuse protection** on calls, on the site and on purchases. The details are not public.
- **Regular security reviews,** with fixes before each release.
- **Secrets kept out of the code.** Keys and passwords are not in the repository.

## What the service does not do

To be clear with anyone evaluating the product:

- **It does not call emergency numbers** (190, 192, 193 in Brazil). For emergencies, use another phone.
- **It does not replace a person on sensitive matters.** The business decides what the assistant answers and what it hands to the team.
- **Summaries and messages are automatic and may contain mistakes.**

## Reporting an issue

Found something that looks like a security issue? See how to report it in [SECURITY.md](../../SECURITY.md). We thank those who report responsibly.
