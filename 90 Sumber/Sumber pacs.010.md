---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 452
halaman_akhir: 486
msg_def: "pacs.010.001.03"
biz_svc: "swift.cbprplus.04"
---

# Sumber pacs.010

Kembali ke [[pacs.010]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0452

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=452|PDF 452]] · [[pacs.010#Buku sendiri atau pembayaran|Buku sendiri atau pembayaran]]

**pacs.010**

```text
pacs.010
Financial Institution
Direct Debit
452
```

## H0453

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=453|PDF 453]] · [[pacs.010#Buku sendiri atau pembayaran|Buku sendiri atau pembayaran]]

**pacs.010 Financial Institution Direct Debit**

```text
pacs.010 Financial Institution Direct Debit
pacs.010
Group Header
Credit Instruction
The pacs.010 has two core sets of
nested elements:
• Group Header which contains a
set of characteristics that relates to
the transaction
• Credit Instruction which contains
elements providing information
specific to direct debit transaction
information and credit instruction.
453
Typically a Direct Debit message in a many-to-many payment (FINplus
service) would be considered a point-to-point message, successfully
resulting in a payment transaction which may be exchange over various
messages.
The Financial Institution Direct Debit is designed to support both book
transfer and payment scenarios.
It allows a Central Counterpart to collect money by triggering a payment.
Whereby the pacs.010 Debit transfer the money to the Creditor using a
pacs.009. The Direct Debit message can be used for collection using the
same message model.
U
```

## H0454

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=454|PDF 454]] · [[pacs.010#Buku sendiri atau pembayaran|Buku sendiri atau pembayaran]]

**High-Level message flow – book transfer**

```text
High-Level message flow – book transfer
camt.053
pacs.002
A B C
pacs.010
The Financial Institution Direct Debit message (pacs.010) is sent by a
Financial Institution, directly or through another agent, to the Debtor
Agent. It is used to instruct the Debtor Agent to move funds from the
Debtor’s account to the Creditor, where both Debtor and Creditor are
financial institutions.
454
pacs.010
secl.010
camt.053
```

## H0455

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=455|PDF 455]] · [[pacs.010#Buku sendiri atau pembayaran|Buku sendiri atau pembayaran]]

**High-Level message flow – payment**

```text
High-Level message flow – payment
pacs.009
camt.053
pacs.002
A B C D
pacs.010
The Financial Institution Direct Debit message (pacs.010) is sent by a
Financial Institution, directly or through another agent, to the Debtor
Agent. It is used to instruct the Debtor Agent to move funds from the
Debtor’s account to the Creditor, where both Debtor and Creditor are
financial institutions.
455
pacs.010
secl.010
camt.053
```

## H0456

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=456|PDF 456]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**Group Header**

```text
Group Header
456
```

## H0457

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=457|PDF 457]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit - Message Identification**

```text
pacs.010 Financial Institution Direct Debit - Message Identification
Each ISO 20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For Payment Clearing and Settlement (pacs) messages the Message Identification has no exact
equivalent in the legacy MT payment message. However, the Sender’s Reference (Field 20)
could be considered a similar comparison where a pacs message contains a single Transaction.
Group Header Message Identification
457
Min 1 – Max 1
```

## H0458

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=458|PDF 458]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit – Creation Date Time**

```text
pacs.010 Financial Institution Direct Debit – Creation Date Time
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
458
The pacs.010 message Creation Date Time captures the date and time which the message was created.
Min 1 – Max 1
```

## H0459

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=459|PDF 459]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit - Number of Transactions**

```text
pacs.010 Financial Institution Direct Debit - Number of Transactions
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
459
The pacs.0010 message Number of Transactions captures the number of individual transaction contained
within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
```

## H0460

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=460|PDF 460]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**Credit Instruction**

```text
Credit Instruction
460
```

## H0461

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=461|PDF 461]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit – Credit Identification**

```text
pacs.010 Financial Institution Direct Debit – Credit Identification
The Financial Institution Direct Debit Credit Identification provides a mandatory element to identify the
Direct Debit instruction.
Unique reference assigned by the account servicer to
unambiguously identify the account report. Directly
comparable with the Transaction Reference Number
(Field 20) of the legacy MT Financial Markets Direct Debit
message.
Min 1 – Max 1
Credit Instruction Credit Identifier
461
```

## H0462

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=462|PDF 462]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit – Payment Type Information**

```text
pacs.010 Financial Institution Direct Debit – Payment Type Information
Payment
Type
Information
The pacs message Payment Type Information provides a set of optional elements where the payment type
can be described. These elements are applied to the pacs.009 which results from this message.
Min 0 – Max 1
Credit Instruction Payment Type Info’
A nested element which may either use an external ISO
Category Purpose code or a proprietary code. It is used to
identify the category of payment. For example, SECU
Transaction is the payment of securities.
Category
Purpose
Min 0 – Max 1
462
a choice of imbedded codes
representing the urgency considered
by the Instructing Agent, this point-to-
point information may be used by the
Instructed Agent to differentiate the
processing priority.
Instruction
Priority
Min 0 – Max 1
```

## H0463

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=463|PDF 463]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit - Instructed and Instructing Agents**

```text
pacs.010 Financial Institution Direct Debit - Instructed and Instructing Agents
pacs.009
pacs.009
Instructing Agent and Instructed Agent
represent the Agents involved in the pacs
point-to-point message exchange. These
roles therefore change on each message
leg.
A B C D
Instructing Agent and Instructed Agent elements are required in all pacs messages
and is only available in the Credit Instruction.
Credit Instruction
Instructing Agent
Instructed Agent
463
pacs.010
Instructing
Agent: Agent D
Instructed
Agent: Agent B
```

## H0464

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=464|PDF 464]] · [[pacs.010#Dari grup ke kredit|Dari grup ke kredit]]

**pacs.010 Financial Institution Direct Debit – Intermediary Agents**

```text
Credit Instruction
pacs.010 Financial Institution Direct Debit – Intermediary Agents
464
The Intermediary Agent 2 captures the second Intermediary Agent between the Intermediary Agent 1 and the
CreditorAgent. This optional element has not comparable field in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Intermediary Agent 2 Account captured the account related to this Intermediary Agent, with the
Intermediary Agent 1. This optional element has not comparable field in the legacy FIN message.
The pacs message can capture up to 3 Intermediary Agents, which play a dynamic role in the payment
between the Debtor Agent and Creditor Agent.
The Intermediary Agent 1 captures the first Intermediary Agent between the Debtor Agent and Creditor Agent
for who the Instructed Agent attempt to instruct the payment on to. This optional element is comparable with the
Field 56a in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Intermediary Agent 1 Account captured the account related to this Intermediary Agent, with the
InstructedAgent. This element can be compared to the Party Identifier of the legacy Field 56a.
The Intermediary Agent 3 captures the third Intermediary Agent between the Intermediary Agent 2 and the
CreditorAgent. This optional element has not comparable field in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Intermediary Agent 3 Account captured the account related to this Intermediary Agent, with the
Intermediary Agent 2. This optional element has not comparable field in the legacy FIN message.
1
2
3
Debtor Agent and Creditor Agent elements must be present before the Intermediary
Agent 1 element can be used
```

## H0465

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=465|PDF 465]] · [[pacs.010#Penerima|Penerima]]

**pacs.010 Financial Institution Direct Debit – Creditor Agent & Creditor Agent Account**

```text
pacs.010 Financial Institution Direct Debit – Creditor Agent & Creditor Agent Account
The Creditor Agent is a static role in the pacs messages. This agent maintain a relationship with their
customer, the Creditor. Like the pacs.009 the Creditor Agent is optional, which cover the scenario where the
Debtor and Creditor (as Financial Institutions) maintain a direct Nostro/Vostro account relationship, or where
the Debtor Agent maintain the account of both the Debtor and Creditor.
Credit Instruction
Creditor Agent
Min 0 – Max 1
465
Where the Creditor Agent is utilised the Creditor Agent Account may
optionally be used to capture the account of the Creditor Agent with the Agent
immediate before them in the transaction chain (the Agent Serving their
account)
This would only apply where the message includes a Creditor Agent, however
CBPRplus does not recommend to use this element unless mandated within a
community or bilaterally agreed.
Min 0 – Max 1
Creditor Agent Account
```

## H0466

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=466|PDF 466]] · [[pacs.010#Penerima|Penerima]]

**pacs.010 Financial Institution Direct Debit – Creditor**

```text
pacs.010 Financial Institution Direct Debit – Creditor
The ISO 20022 pacs messages describe the Agent whose account
is credited for a transaction as the Creditor. The Creditor sub
elements describe the Creditor in greater detail.
Creditor
466
Name Name by which the Agent is
known
Postal
Address
Information used to identify a
Debtor by a clearing system
identifier.
BICFI
The BIC which
identifies the Creditor
Clearing
System
Member Id
Nested element capturing either
structured or hybrid Creditor
address details
LEI
Legal entity identifier of the
financial institution.
Credit Instruction Creditor
U
```

## H0467

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=467|PDF 467]] · [[pacs.010#Penerima|Penerima]]

**pacs.010 Financial Institution Direct Debit – Creditor Account**

```text
pacs.010 Financial Institution Direct Debit – Creditor Account
The Financial Institution Direct Debit Creditor Account provides a optional element to identify the Creditor’s
Account for which the Direct Debit instruction intends to instruct the movement of money to.
Min 0 – Max 1
Min 1 – Max 1
467
Credit Instruction Creditor Account
An element which may either use an external ISO Cash Account
Type code or a proprietary code. It is used to identifier a particular
type of account.
A nested element which contains a Proxy Identifier together with the Proxy
Type represented by either use an external ISO Proxy Account Type code
or a proprietary code.
Account
Currency
The Currency for which the account is held. This is identified
using the three characters ISO currency code.
The Name of the Account, as Assigned by the servicing
institution.
Type
Name
Proxy
a unique Identification for the account, between the Account Servicer and
Account Owner. The element is further nested by choice of IBAN or Other to
capture the account.
Identification
```

## H0468

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=468|PDF 468]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit – Direct Debit Transaction Information**

```text
pacs.010 Financial Institution Direct Debit – Direct Debit Transaction Information
The Financial Institution Direct Debit message Direct Debit Transaction Information nested element
captures information related to the Debit part of the transaction, such as the Debtor, the amount and
settlement date.
Direct Debit Transaction Information
Min 1 – Max 1
It is important to recognise that the data elements contained in this part of the
Direct Debit message are identical the pacs.009 Financial Institution Credit
Transfer message which represents the next stage of the journey should the
Direct Debit be accepted.
468
i
Credit Instruction
From a business perspective authorisation of a direct debit instruction can be
predetermined in a couple of ways (as CBPR+ is not operating a Direct Debit
scheme). Either third party debt authority could be granted to the Agent
instructing of the Direct Debit, or the Payment Identification could be used to
capture a static or incremental value (i.e., a mandate) to determine if the
Agent instructing the Direct Debit has been authorised to debit the account.
```

## H0469

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=469|PDF 469]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit - Payment Identification**

```text
the end-to-end Transaction Reference created using the UUIDv4
standard. This reference must be passed unchanged throughout
the payment, it may also be created by the Creditor within their
Direct Debit Initiation request, and also included in reporting
messages.
UETR
Min 1 – Max 1
pacs.010 Financial Institution Direct Debit - Payment Identification
Payment
Identification
$
The pacs message Payment Identification provides a set of elements to identify the payment, of which
several are mandatory elements
Min 1 – Max 1
Direct Debit Transaction Info’ Payment Identification
a point-to-point reference restricted in CBPR+ to 16
character and directly comparable with the Sender’s
Reference (Field 20) of the legacy MT payment message.
Instruction
Identification
Min 1 – Max 1
an end-to-end reference provided by the Creditor
which must be passed unchanged throughout the
payment and reported back to the Creditor.
note: if the Creditor has not provide an end-
to-end identifier, the Creditor Agent may
populate “NOTPROVIDED” to comply the
mandatory need of this element.
End to End
Identification
Min 1 – Max 1
469
U
```

## H0470

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=470|PDF 470]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit - Payment Identification (continued)**

```text
pacs.010 Financial Institution Direct Debit - Payment Identification (continued)
Payment
Identification
$
The pacs message Payment Identification also provides a set of optional elements to identify the direct
debit transaction.
Min 1 – Max 1
Direct Debit Transaction Info’ Payment Identification
an end-to-end reference assigned by the first Instructing
Agent to identify the transaction.
Transaction
Identification
Min 0 – Max 1
a point-to-point reference populated by a Payment
Market Infrastructure, typically to the settlement leg of a
clearing system transaction as a reference to the settled
clearing transaction.
Clearing
System
Reference
Min 0 – Max 1
470
U
```

## H0471

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=471|PDF 471]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit - Payment Type Information**

```text
pacs.010 Financial Institution Direct Debit - Payment Type Information
The Financial Institution Direct Debit message Payment Type Information provides a set of optional elements
where the payment type can be described.
Min 0 – Max 1
Payment Type Info’
471
Credit Instruction
Direct Debit Transaction Information
Payment
Type
Information
A nested element which may either use an external
ISO Service Level code or a proprietary code. It is
used to identify a particular agreed service level which
should be applied to the payment.
Service
Level
Min 0 – Max 3
A nested element which may either use an
external ISO Local Instrument code or a
proprietary code. It is used to identify the
type of payment local instrument such as a
Standing Order.
Note: the ISO instrument codes are
registered by specific community
group (captured in the code list)
Local
Instrument
Min 0 – Max 1
A nested element which may either use an external ISO
Category Purpose code or a proprietary code. It is used to
identify the category of payment. For example, SECU
Transaction is the payment of securities.
Category
Purpose
Min 0 – Max 1
a choice of imbedded
codes representing the
urgency considered by
the Instructing Agent,
this point-to-point
Instruction
Priority
Min 0 – Max 1
information may be used by the
InstructedAgent to differentiate
the processing priority.
```

## H0472

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=472|PDF 472]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit – Currency and Amount**

```text
pacs.010 Financial Institution Direct Debit – Currency and Amount
A mandated currency amount moved between the Instructing Agent and the Instructed Agent.
This therefore is the point-to-point currency amount exchanged, comparable with the MT Field 32
The pacs.010 message (unlike the pacs.008) has one element to capture the amount of the Transfer,
Interbank Settlement Amount.
Note: the Financial Institution Direct Debit (pacs.010) has no Instructed Amount
element, Exchange Rate or Charger Bearer (like the pacs.009) as the Instructed
SettlementAmount is expected to be transferred across the end-to-end payment chain
without any charges being applied or currency conversions.
Interbank
Settlement
Amount
Interbank Settlement Amount
Min 1 – Max 1
472
Credit Instruction
Direct Debit Transaction Information
```

## H0473

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=473|PDF 473]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit – Interbank Settlement Date**

```text
pacs.010 Financial Institution Direct Debit – Interbank Settlement Date
Interbank Settlement Date
The Financial Institution Direct Debit message Interbank Settlement Date captures the Date the transaction
is completed/effected.
Min 1 – Max 1
This Date element use ISODate YYYY-MM-DD
For example: 2002-10-10 (10 October 2002) 10
473
Credit Instruction
Direct Debit Transaction Information
```

## H0474

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=474|PDF 474]] · [[pacs.010#Perintah debit|Perintah debit]]

**pacs.010 Financial Institution Direct Debit – Settlement Time Request**

```text
pacs.010 Financial Institution Direct Debit – Settlement Time Request
Settlement Time Request
The Financial Institution Direct Debit message Settlement Time Request captures the requested settlement
time as a choice of nested elements.
Min 0 – Max 1
474
Credit Instruction
Direct Debit Transaction Information
Where Settlement Time Request is used the nested:
• CLS Time
• Till Time
• From Time
• Reject Time
may be used to capture information related to this time.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
```

## H0475

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=475|PDF 475]] · [[pacs.010#Sumber uang|Sumber uang]]

**pacs.010 Financial Institution Direct Debit – Debtor**

```text
pacs.010 Financial Institution Direct Debit – Debtor
The ISO 20022 pacs messages describe the Agent whose account
is debited for a transaction as the Debtor. The Debtor sub
elements describe the Debtor in greater detail.
Debtor
Name Name by which the Agent is
known
Postal
Address
Information used to identify a
Debtor by a clearing system
identifier.
BICFI
The BIC which
identifies the Debtor
Clearing
System
Member Id
Nested element capturing either
structured or hybrid Debtor
address details
Credit Payment Direct Debit Transaction Information Debtor
475
LEI Legal entity identifier of the
financial institution.
U
```

## H0476

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=476|PDF 476]] · [[pacs.010#Sumber uang|Sumber uang]]

**pacs.010 Financial Institution Direct Debit – Debtor Account**

```text
A nested element which contains a Proxy Identifier together with the Proxy
Type represented by either use an external ISO Proxy Account Type code
or a proprietary code.
pacs.010 Financial Institution Direct Debit – Debtor Account
The Financial Institution Direct Debit message Debtor Account also provides an number of optional nested
element to identify the account for which debit and credit entries have been made.
Min 0 – Max 1
Min 1 – Max 1
476
Credit Instruction Debtor Account
An element which may either use an external ISO Cash Account
Type code or a proprietary code. It is used to identifier a particular
type of account.
Account
Currency
The Currency for which the account is held. This is identified
using the three characters ISO currency code.
The Name of the Account, as Assigned by the servicing
institution.
Type
Name
Proxy
a unique Identification for the account, between the Account Servicer and
Account Owner. The element is further nested by choice of IBAN or Other to
capture the account.
Identification
```

## H0477

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=477|PDF 477]] · [[pacs.010#Sumber uang|Sumber uang]]

**pacs.010 Financial Institution Direct Debit – Debtor Agent and Debtor Agent Account**

```text
pacs.010 Financial Institution Direct Debit – Debtor Agent and Debtor Agent Account
The Debtor Agent is a static role in the pacs messages. This agent maintain a relationship with their
customer, the Debtor. Like the pacs.009 the Debtor Agent is optional, which cover the scenario where the
Debtor and Creditor (as Financial Institutions) maintain a direct Nostro/Vostro account relationship, or where
the Debtor Agent maintain the account of both the Debtor and Creditor.
Credit Instruction
Min 0 – Max 1
477
Debtor Agent
Debtor Agent Account
Where the Debtor Agent is utilised the Debtor Agent Account may optionally
be used to capture the account of the Debtor Agent with the Agent immediate
after them in the transaction chain (the Agent Serving their account)
This would only apply where the message includes a Debtor Agent, however
CBPRplus does not recommend to use this element unless mandated within a
community or bilaterally agreed.
Min 0 – Max 1
```

## H0478

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=478|PDF 478]] · [[pacs.010#Sumber uang|Sumber uang]]

**pacs.010 Financial Institution Direct Debit – Instruction For Debtor Agent**

```text
pacs.010 Financial Institution Direct Debit – Instruction For Debtor Agent
The Instruction for Debtor Agent elements within the pacs.010 Financial Institution Direct Debit optionally
provides information related to the processing of the direct debit instruction.
Instruction for Debtor Agent
The Instruction for Debtor Agent element offers a occurrence of free format information.
The use of this element should be bilaterally agreed with the Debtor Agent to maximize the
ability to Straight Through Process the instruction.
Min 0 – Max 1
478
Credit Instruction
```

## H0479

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=479|PDF 479]] · [[pacs.010#Sumber uang|Sumber uang]]

**pacs.010 Financial Institution Direct Debit – Purpose**

```text
pacs.010 Financial Institution Direct Debit – Purpose
The Purpose elements within the pacs.010 Financial Institution Direct Debit capture the reason for the
payment transaction which would result from a successful direct debit. This element may either use an external
ISO Purpose code or a proprietary code.
The purpose is used by the capture the nature of the payment e.g. CORT Trade Settlement Payment, CFEE
Cancellation Fees etc. and should not be confused with Regulatory Reporting codes.
Purpose
Min 0 – Max 1
The externalised Purpose code set is classified by the purpose, for example commercial, for
which the numerous codes within the classification are each described by Name and
Definition.
For example:
OTCD is classified within the Collateral categorisation, with the Name OTC Derivatives
described as a Cash collateral related to over-the-counter (OTC) Derivatives - in general for
example contracts which are traded and privately negotiated.
479
Credit Instruction
```

## H0480

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=480|PDF 480]] · [[pacs.010#Sumber uang|Sumber uang]]

**pacs.010 Financial Institution Direct Debit – Remittance Information**

```text
pacs.010 Financial Institution Direct Debit – Remittance Information
The optional Remittance Information element within the pacs.010 Financial Institution Direct Debit is nested
to provide Unstructured information related to payment.
Credit Instruction Remittance Information
Unstructured
Remittance Information enable the matching/reconciliation of an entry that the payment
is intended to settle
Min 0 – Max 1
The Unstructured sub element captures free format Remittance Information which
is restricted in CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
Min 0 – Max 1
Note: like the pacs.009 Remittance Information can only be captured in an
Unstructured element.
Remittance Information is however a dedicated element used both within the pacs
and camt reporting messages, whereby this information can travel end-to-end using
ISO 20022.
480
```

## H0481

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=481|PDF 481]] · [[pacs.010#Tiga hasil|Tiga hasil]]

**Index of pacs.010 Use Cases**

```text
Index of pacs.010 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Financial Institution Direct Debit
Use Case p.10.1.1 - High-Level Payment of a Financial Institution Direct Debit (pacs.010)
Use Case p.10.1.1.a - High-Level Book movement of a Financial Institution Direct Debit (pacs.010)
Use Case p.10.1.2 - High-Level Rejection of a Financial Institution Direct Debit (pacs.010)
Use Case p.10.2.1 - High-Level Payment Of A Financial Institution Direct Debit (pacs.010)
Use Case p.10.2.2 - High-Level Rejection Of A Financial Institution Direct Debit (pacs.010)
481
U
```

## H0482

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=482|PDF 482]] · [[pacs.010#Tiga hasil|Tiga hasil]]

**High-Level Payment Of A Financial Institution Direct Debit (pacs.010)**

**Cara membaca kasus** · Tagihan lembaga memicu pembayaran antarbank. Cek referensi pembayaran kas dan status tagihan secara terpisah.

```text
Agent C processes the payment
on Agent D
High-Level Payment Of A Financial Institution Direct Debit (pacs.010)
pacs.009
pacs.010
Agent E initiates a Direct Debit
instruction to debit Agent A’s
account
2
Debtor Agent (B) initiates a
serial payment towards the
Creditor Agent (E) using
Agents B & C as intermediaries
3
1
pacs.009 camt.053
2
3
A
C D
E
Use Case p.10.1.1
482
1
B
Agent D credits the account of the
Creditor (Agent E), and may
optionally provide a notification
e.g. credit notification in addition to
an account statement (camt.053)
4
4
pacs.002
2a
camt.053
Debtor Agent (B) debits the
Debtor (Agent A) optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053)
2a
```

## H0483

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=483|PDF 483]] · [[pacs.010#Tiga hasil|Tiga hasil]]

**High-Level Book movement of a Financial Institution Direct Debit (pacs.010)**

**Cara membaca kasus** · Pemindahbukuan terjadi di buku pengelola yang sama. Bukti dapat berupa mutasi rekening tanpa perlu memperkirakan transfer keluar tambahan.

```text
High-Level Book movement of a Financial Institution Direct Debit (pacs.010)
pacs.010
Agent E initiates a Direct Debit
instruction to debit Agent A’s
account
Debtor Agent (B) debits the
Debtor (Agent A) optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053)
1
camt.053
A C
Use Case p.10.1.1.a
483
1
B
Agent B credits the account of the
Creditor (Agent C), and may
optionally provide a notification
e.g. credit notification in addition to
an account statement (camt.053)
2a
pacs.002
camt.053
2b
2a 2b
```

## H0484

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=484|PDF 484]] · [[pacs.010#Tiga hasil|Tiga hasil]]

**High-Level Rejection Of A Financial Institution Direct Debit (pacs.010)**

**Cara membaca kasus** · Penolakan instruksi penagihan harus mencapai peminta. Pertahankan alasan untuk memutuskan apakah perlu instruksi yang diperbaiki.

```text
High-Level Rejection Of A Financial Institution Direct Debit (pacs.010)
pacs.010
Agent D initiates a Direct Debit
instruction to debit Agent A’s
account
Debtor Agent (B) rejects the
instruction, using a pacs.002,
as no mandate agreement is in
place.
1
A
C D
E
Use Case p.10.1.2
484
1
B
pacs.002
```

## H0485

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=485|PDF 485]] · [[pacs.010#Penagihan margin|Penagihan margin]]

**High-Level Payment Of A Financial Institution Direct Debit Margin Payment (pacs.010)**

**Cara membaca kasus** · Tagihan margin berhasil dan pembayaran dilanjutkan dengan pacs.009. Gunakan satu profil pacs.010 yang mencakup kebutuhan ini.

```text
Agent C processes the payment
on Agent D
High-Level Payment Of A Financial Institution Direct Debit Margin Payment
(pacs.010)
pacs.009
pacs.010
Agent E initiates a Direct Debit
instruction to debit Agent A’s
account
2
3
1
pacs.009 camt.053
2
3
A
C D
E
Use Case p.10.2.1
485
1
B
Agent D credits the account of the
Creditor (Agent E), and may
optionally provide a notification
e.g. credit notification in addition to
an account statement (camt.053)
4
4
pacs.002
Debtor Agent (B) initiates a
serial payment towards the
Creditor Agent (D) using Agent
B as an intermediary.
```

## H0486

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=486|PDF 486]] · [[pacs.010#Penagihan margin|Penagihan margin]]

**High-Level Rejection Of A Financial Institution Direct Debit Margin Payment (pacs.010)**

**Cara membaca kasus** · Bandingkan penolakan margin dengan h.485. Ketiadaan keberhasilan debit berarti proses harus menelusuri tagihan terlebih dahulu.

```text
High-Level Rejection Of A Financial Institution Direct Debit Margin Payment
(pacs.010)
pacs.010
Agent D initiates a Direct Debit
instruction to debit Agent A’s
account
Debtor Agent (B) rejects the
instruction, using a pacs.002,
as no mandate agreement is in
place.
1
A
C D
E
Use Case p.10.2.2
486
1
B
pacs.002
```
