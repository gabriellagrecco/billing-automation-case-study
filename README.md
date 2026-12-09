# Automated payment reminders on WhatsApp

🇺🇸 English · [🇧🇷 Português](README.pt-BR.md)

**How I turned collections for a high-ticket mentoring program, which were manual and reactive,
into an automatic process that delivers the payment code at the tap of a button.**

A daily routine reads the installment base, decides who needs a reminder, sends the right
message through the official WhatsApp channel, and returns the code for that specific invoice
when the student taps a button.

> **About this repository:** the system runs in a live operation and the underlying data is
> confidential. This space documents the problem, the decisions, and what running it taught me.
> Client figures omitted.

`n8n` · `WhatsApp Business API` · `Google Sheets` · `Python` · `CNAB 400`

**In operation since September 2026.**

---

## The context

The mentoring program was sold on long payment plans: high monthly installments, with bank
slips already issued through 2027. The bank sends a single due-date notice. After that, every
bit of follow-up was manual: check who paid, spot who was late, find the right person's invoice
and chase them one by one on WhatsApp.

| | |
|---|---|
| **105** | payment-booklet PDFs turned into structured data |
| **54** | installments tracked through 2027 |
| **8** | possible touchpoints per installment: 3 before the due date, 5 after |
| **1** | daily routine, no human involvement |

---

## The diagnosis

Looking at the cases one by one, it became clear that most delays did not come from people who
would not or could not pay. They came from people who **forgot**, who **lost the invoice in
their inbox**, or who **could not find the code** when it was time to pay and left it for later.

That changed the target of the project. The goal stopped being *to collect better* and became
**to remove the friction between the intention to pay and the payment itself**. Different
problems, different solutions.

---

## The decisions

The hard part was not technical. It was deciding what the system should **not** do.

### Preventive first, and a limit on the corrective

The first version only sent reminders about upcoming installments, on principle: automating
collections for someone already in difficulty turns a relationship problem into a robot
problem.

Two months of operation showed the cost of that boundary, because anyone who fell behind
dropped off the system's radar and depended on someone remembering. I revised the decision, but
with an explicit edge: the automation now chases overdue installments at **3, 7, 14, 21 and 28
days**, and **stops there**. Past a month, it is no longer a case for a robot to insist, it is
a case for a conversation.

The value of the original decision was never the preventive part. It was the limit. The limit
is still there, it just moved.

### Three touchpoints before the due date, not four

The initial plan was to send reminders at 15 days, 7 days, 1 day and on the day. I cut it to
**7 days, 1 day and on the day**. Fifteen days out is too early to trigger action and too close
to becoming noise. Every extra message wears the channel down.

### A button instead of the code pasted into the message

When the payment code arrives inside a block of text, WhatsApp's press-and-copy grabs the
surrounding text too and breaks the paste in the banking app. With a button, the code arrives
**alone in its own message** and copying works the first time. A small detail that decides
whether someone pays now or leaves it for later.

### No opening for negotiation in the automated message

I deliberately removed lines like "if money is tight this month, reach out". Negotiation is a
**human decision, case by case**, and offering flexibility automatically invites people who
would have paid normally to postpone.

### An "already paid" button

It gives the student a one-tap way out when they have already paid, and it hands me the payment
signal **ahead of bank reconciliation**. The notice lands in a spreadsheet flagged as "to
confirm".

### Tone above everything

No signature announcing who is writing, no explaining to an adult how to make a transfer, no
procedural language, and **never signalling distrust** toward someone who says they paid. The
reply to "already paid" thanks them and asks for the receipt, instead of saying it will be
checked against the bank.

---

## The build

### 1. Turning invoices into data

The invoices existed only as booklet PDFs. From **105 files** I extracted the data for each
installment: payer, due date, amount, the barcode line and the instant-payment code. That code
was not available in the text layer and had to be read from each invoice's QR code. The result
was verified **installment by installment against the bank's report**, 54 out of 54 matching.

### 2. The spreadsheet as the single source of truth

All the data moved into one spreadsheet, with separate tabs for installments, students,
payments and a send log. It is something anyone in the operation can open and understand,
without depending on me.

### 3. The automation

A routine reads the spreadsheet every morning, compares it against the date, decides who needs
a reminder, and sends the right message through the official WhatsApp channel. When a student
taps a button, the system identifies **which specific installment** that tap came from and
returns the code for that invoice, not a generic one.

![Daily send workflow in n8n](img/n8n-envio-diario.png)

*Daily send, exported from n8n (data removed): reads the installments, picks who to remind, finds the CRM contact, sends the template.*

![Reply handling workflow in n8n](img/n8n-respostas.png)

*Reply handling, exported from n8n (data removed): reads the tapped button, logs payment notices, sends the replies one at a time.*

### 4. The path back

Tapping "already paid" writes straight into the spreadsheet, with name, amount, due date and
the date of the notice.

### 5. The platform changed mid-flight, and the process kept running

During the operation, the company's WhatsApp number migrated to a different customer-service
platform. That platform's public API **does not deliver inbound messages**, which meant a
student's button tap simply never reached the system.

Rather than wait on the vendor, I designed a bridge: one automation per button inside the
platform itself, each identifying which button was tapped and passing that signal on to the
process. The reminder flow came back up without anyone on the student's side noticing the
switch.

### 6. The data the bank was already sending, and nobody used

Checking who had paid depended on someone exporting a report from the bank and reading it. On
investigating, I found that the bank **was already generating, automatically and every day, a
machine-readable settlement file** with the invoice number, the amount paid, interest and the
credit date. I wrote the reader for that file, which now feeds the spreadsheet with the exact
reconciliation.

With one caveat I want on the record: downloading the file is still manual, so this cut work
and error but **did not become end-to-end automation**. Direct integration with the bank is the
next step.

---

## The cost

| Item | Cost |
|---|---|
| Automation platform | A platform subscription, in the low hundreds of reais |
| Official WhatsApp messages | Cents per message, a few reais a month at current volume |
| Spreadsheet and storage | No additional cost |

Total monthly cost comes to a fraction of **a single installment** out of the 54 the process
tracks.

---

## Measurement

The process has run daily since September and remains in operation. I would rather record what
is verifiable than present a conversion rate the history cannot support yet.

**What is demonstrated:**

- **Continuous operation**, with an automatic daily run and no open installment outside the
  radar within the defined window
- **A reminder converted into payment the same day:** in the first cycle of the overdue
  reminders, a student received the notice, requested the code through the button, and paid a
  few hours later. The payment was confirmed in the bank's settlement file, with the interest
  for the period, with no manual step between the notice and the reconciliation.
- **No wrongful reminders** sent to people who had already paid, because the system checks the
  payments base before every run and logs what it sent
- **Renegotiated agreements absorbed by the same process**, including payment plans outside the
  original booklet

The baseline for punctuality, average delay and manual chases was recorded before the start, so
the comparison can be made from real data when there is enough history.

---

## What I took from it

### Automation that fails silently is worse than a manual process

A manual process fails visibly: someone forgets and notices. An automation can stop working
without raising an error, without an alert, without leaving a trace, and nobody finds out until
the metric worsens weeks later.

I wrote that as a principle in September, and in October it proved itself against my own code:
one step of the process had been handling **only the first send of the day and discarding the
rest, with no error at all**. It stayed invisible for as long as there was one reminder a day.
On the first day with three, two vanished. Since then, validating anything I build includes the
volume scenario, not just the working one.

### Accepted is not delivered

During rollout, a batch of messages was accepted by the platform with a success confirmation
and **was delivered to nobody**. Verification moved to the final destination, never the
acceptance receipt.

### Every change needs a full revalidation

Small copy edits silently broke an integration that was already working. Cosmetic changes and
structural changes demand the same level of checking afterwards.

### The most valuable decision was about scope, not technology

Defining where the automation stops, and from which point the human takes over, is what made
the project viable and safe. That limit moved during the operation, but it never stopped
existing. The technology was the easy part.

### Operating teaches what building does not

The most expensive failures were not in the code, they were at the edge between the system and
the way people work. Replying manually to a student through the platform suspends that
conversation's automations for half an hour, without telling anyone. A student who replies from
a different company number is reached by no automation at all. None of this appears in vendor
documentation and none of it raises an error: it shows up in operation, and only to whoever is
watching.

---

**Gabriella Grecco** · [LinkedIn](https://linkedin.com/in/gabriellagrecco)
Built for a high-ticket mentoring operation. Client figures omitted for confidentiality.
