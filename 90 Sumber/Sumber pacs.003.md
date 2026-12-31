---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 487
halaman_akhir: 527
msg_def: "pacs.003.001.08"
biz_svc: "swift.cbprplus.03"
---

# Sumber pacs.003

Kembali ke [[pacs.003]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0487

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=487|PDF 487]] · [[pacs.003#Memisahkan dua permintaan|Memisahkan dua permintaan]]

**pacs.003**

```text
pacs.003
Financial Institution to
Financial Institution
Customer Direct Debit
487
```

## H0488

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=488|PDF 488]] · [[pacs.003#Memisahkan dua permintaan|Memisahkan dua permintaan]]

**pacs.003 FI to FI Customer Direct Debit**

```text
pacs.003 FI to FI Customer Direct Debit
pacs.003
Group Header
Direct Debit Transaction
Information
Payment messages in a many-to-many payment are considered as a
single transaction.
The pacs.003 has two core sets of
nested elements:
• Group Header which contains a
set of characteristics that relates to
all individual transaction
• Direct Debit Transaction
Information which contains
elements providing information
specific to the individual direct debit
transaction.
488
```

## H0489

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=489|PDF 489]] · [[pacs.003#Memisahkan dua permintaan|Memisahkan dua permintaan]]

**High-Level serial message flow**

```text
High-Level serial message flow
pacs.002
A B
pacs.003
Debtor
*Noting in CGI-MP pain.008 may also be sent by the Initiating Party/Creditor directly to the Creditor Agent which is outside of the scope of CBPR+.
Creditor Creditor Agent
*Initiating Party may alternative represent an authorised party such as a head office
**or other proprietary method for instructing a direct debit initiation request.
pain.002
camt.053
pacs.003
Debtor Agent
pain.008**
Initiating Party*
The Financial Institution To Financial Institution Customer Direct Debit message is sent by the Creditor Agent to
the Debtor Agent, directly or through other agents and/or a payment clearing and settlement system.
It is used to collect funds from a Debtor account for a Creditor, whereby one or both of these Parties are non-
Financial Institutions.
489
```

## H0490

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=490|PDF 490]] · [[pacs.003#Setelmen|Setelmen]]

**Group Header**

```text
Group Header
490
```

## H0491

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=491|PDF 491]] · [[pacs.003#Setelmen|Setelmen]]

**pacs.003 FI to FI Customer Direct Debit – Message Identification**

```text
pacs.003 FI to FI Customer Direct Debit – Message Identification
Each ISO 20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Payment Clearing and Settlement (pacs) messages the Message Identification has no
exact equivalent in the legacy MT payment message. However, the Sender’s Reference (Field
20) could be considered a similar comparison where a pacs message contains a single
Transaction.
Group Header Message Identification
491
Min 1 – Max 1
Each transaction’s Direct Debit Transaction Information contains a variety of nested Payment
Identification elements to capture reference related to the individual transaction such as a
UETR (Unique End-to-end Transaction Reference)
```

## H0492

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=492|PDF 492]] · [[pacs.003#Setelmen|Setelmen]]

**pacs.003 FI to FI Customer Direct Debit – Creation DateTime**

```text
pacs.003 FI to FI Customer Direct Debit – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
492
The pacs.003 message Creation Date captures the date and time which the message was created.
Min 1 – Max 1
```

## H0493

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=493|PDF 493]] · [[pacs.003#Setelmen|Setelmen]]

**pacs.003 FI to FI Customer Direct Debit – Number of Transactions**

```text
pacs.003 FI to FI Customer Direct Debit – Number of Transactions
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
493
The pacs.003 message Number of Transactions captures the number of individual transaction contained
within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
```

## H0494

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=494|PDF 494]] · [[pacs.003#Setelmen|Setelmen]]

**pacs.003 FI to FI Customer Direct Debit – Settlement Information**

```text
pacs.003 FI to FI Customer Direct Debit – Settlement Information
D
2 7
494
The Settlement Method element in the pacs.003 allows a choice of an embedded code.
INDA indicate this Customer Direct Debit will be settled by the InstructedAgent (as the Account Servicing
Institution) The account held at the InstructedAgent may captured in the dedicated Settlement Account
element.
INGA indicate this Customer Direct Debit has already been settled by the InstructingAgent, who has
credited the Account they service for the InstructedAgent (as an Account Owner). The account held by
the InstructedAgent with the InstructingAgent may captured in the dedicated Settlement Account
element.
$
Settlement Method code CLRG is not part of CBPR+ specifications but instead used in
Market Infrastructure specification
The pacs.003 Settlement Method element within the Group Header Settlement Information, includes one of
the embedded codes to indicate how the payment message will be settled.
Min 1 – Max 1
Group Header Settlement Information
In the context of customer direct debit, INDA is a logical choice for the settlement
with the customer because the INDA is the agent that owns the account of the
Debtor, and the debit must be made first.
```

## H0495

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=495|PDF 495]] · [[pacs.003#Setelmen|Setelmen]]

**pacs.003 FI to FI Customer Direct Debit – Settlement Account**

```text
pacs.003 FI to FI Customer Direct Debit – Settlement Account
The pacs.003 message Settlement Account is a nested element as part of Settlement Information, this
element identifies information related to an account used to settle the direct debit instruction.
Group Header Settlement Information
495
The Settlement Account identifies the account details maintained at the account
servicing institution (Agent responsible for the settlement of the instruction as
indicated in the Settlement Method)
Min 0 – Max 1
Min 1 – Max 1 Identification identifies the account maintained at the Debtor Agent (Account Servicing
Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Account Servicing
Institution
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element
is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
```

## H0496

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=496|PDF 496]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**Direct Debit Transaction Information**

```text
Direct Debit Transaction Information
496
```

## H0497

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=497|PDF 497]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**pacs.003 FI to FI Customer Direct Debit – Payment Identification**

```text
the end-to-end Transaction Reference created using the UUIDv4
standard. This reference must be passed unchanged throughout
the payment, it may also be created by the Creditor within their
Direct Debit Initiation request, and also included in reporting
messages.
UETR
Min 0 – Max 1
pacs.003 FI to FI Customer Direct Debit – Payment Identification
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
497
```

## H0498

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=498|PDF 498]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**pacs.003 FI to FI Customer Direct Debit – Payment Identification (continued)**

```text
pacs.003 FI to FI Customer Direct Debit – Payment Identification (continued)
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
498
```

## H0499

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=499|PDF 499]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**pacs.003 FI to FI Customer Direct Debit – Payment Type Information**

```text
A nested element which may either use an external ISO Category
Purpose code or a proprietary code. It is used to identify the
category of payment. For example, RPRE means to re-present
previously reversed or returned direct debit transaction.
Category
Purpose
Min 0 – Max 1
pacs.003 FI to FI Customer Direct Debit – Payment Type Information
Payment
Type
Information
The pacs message Payment Type Information provides a set of optional elements where the payment type
can be described.
i
Min 0 – Max 1
Direct Debit Transaction Info’ Payment Type Info’
A nested element which may either use an external ISO
Service Level code* or a proprietary code. It is used to
identify a particular agreed service level which should be
applied to the payment.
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
Clearing
Channel
Min 0 – Max 1
a choice of imbedded
codes representing
the clearing channel
to be used to process
direct debits.
499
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
*note - where a service level is not bilaterally agreed, it may be ignored.
```

## H0500

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=500|PDF 500]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**pacs.003 FI to FI Customer Direct Debit – Interbank Settlement Amount and Date**

```text
pacs.003 FI to FI Customer Direct Debit – Interbank Settlement Amount and Date
The pacs.003 message has two key element to capture the amount of the Credit Transfer, Interbank
Settlement Amount and Interbank Settlement Date.
Note: the relationship between Interbank SettlementAmount and InstructedAmount is an important
one. InstructedAmount relates to the amount Instructed to be debited from the Debtor’s account and
only need to be captured in the InstructedAmount where the Interbank SettlementAmount is not the
same currency amount.
£
$
¥
Direct Debit Transaction Information
Instructed Amount
Interbank Settlement Amount
Min 1 – Max 1 Min 1 – Max 1
500
A mandated currency amount moved between the Instructing Agent and the Instructed Agent. This
therefore is the point-to-point currency amount exchanged, comparable with the MT Field 32B
Interbank
Settlement
Amount
Interbank
Settlement
Date
A mandated date on which the Interbank Settlement should be executed between the
Instructing Agent and the Instructed Agent. This therefore is the value date comparable with
the MT Field 30
```

## H0501

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=501|PDF 501]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**pacs.003 FI to FI Customer Direct Debit – Settlement Priority & Settlement Time Indication**

```text
The pacs.003 message has two optional elements to capture the information related to the settlement of the
instructions.
501
Min 0 – Max 1
The Settlement Priority provides an optional choice of embedded codes to indicate the instruction’s
settlement priority from the perspective of the InstructingAgent. This point-to-point information may be used by
the InstructedAgent to identify the priority associated with the Settlement Method and should not be confused
with the Instruction Priority.
Note: where Settlement Priority of the pacs.003 is ‘URGT’ (Urgent) means the highest priority
possible to process the direct debit settlement and the amount of money becomes available to the
CreditorAgent.
Min 0 – Max 1
The Settlement Time Indication optionally captures the time settlement occurred at a transaction administrator
such as a Market Infrastructure.
This DateTime can be captured in two nested elements, Debit Date Time and Credit Date Time.
pacs.003 FI to FI Customer Direct Debit – Settlement Priority & Settlement Time Indication
Direct Debit Transaction Information
Settlement Time Indication
Settlement Priority
```

## H0502

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=502|PDF 502]] · [[pacs.003#Tanggal dan nilai|Tanggal dan nilai]]

**pacs.003 FI to FI Customer Direct Debit – Instructed Amount and Exchange Rate**

```text
502
pacs.003 FI to FI Customer Direct Debit – Instructed Amount and Exchange Rate
Note: a number of Cross Element Rules exist which relate to the
Instructed Amount element. For example, if the Instructed Amount is
present and the currency is different from the currency in Interbank
Settlement Amount, then Exchange Rate must be present.
The mandatory Instructed Amount captures currency and amount instructed by the Creditor, before
deduction of charges, expressed in the currency as ordered by the initiating party. This amount has
to be transported unchanged through the transaction chain.
The Exchange Rate captures the factor (rate) used to convert an amount from one currency into
another. This reflects the currency pair price at which one currency was bought with another
currency.
Min 0 – Max 1
Min 1 – Max 1
$100
£
¥
Direct Debit Transaction Information
Exchange Rate
Instructed Amount
U
```

## H0503

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=503|PDF 503]] · [[pacs.003#Biaya dan izin|Biaya dan izin]]

**pacs.003 FI to FI Customer Direct Debit – Charge Bearer**

```text
pacs.003 FI to FI Customer Direct Debit – Charge Bearer
The mandated Charge Bearer element uses an embedded code that is used to specify which party/parties
would bear any charges associated with processing the payment transaction. This element is comparable
with MT Field 71A ‘Details of Charges’
71A: Details
of Charges
Code Description
BEN Beneficiary
OUR Our Customer Charges
SHA Shared Charges
Charge
Bearer
(1.1)
Code Description
CRED Creditor
DEBT Debtor
SHAR Shared
SLEV Service Level
Note: SLEV is removed from CBPR+ usage guideline specifications.
Direct Debit Transaction Info’ Charge Bearer
Min 1 – Max 1
503
```

## H0504

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=504|PDF 504]] · [[pacs.003#Biaya dan izin|Biaya dan izin]]

**pacs.003 FI to FI Customer Direct Debit – Charges Information**

```text
pacs.003 FI to FI Customer Direct Debit – Charges Information
Charge
Information
(0.*)
Amount
Currency
Agent BICFI
Name
Postal Address
The Charges Information element provides information on the charges to be paid by the Charge Bearer.
This element is comparable with MT Fields: 71F ‘Senders Charges’ and 71G ‘Receiver’s Charges’
In addition to the legacy MT message the pacs.003 Charge
Information mandate the Agent, this represent the Agent for
who the Charges are either; due (pre-paid charges) or has
taken a charge (deduct from the transaction)
CBPR+ best practice recommends the use of the
structured Agent BIC.
Note: As the Charge Information element has the capability to capture both charges deducted and charges
included i.e. pre-paid charges, the use of the Interbank Settlement Amount and Instructed Amount elements
play an important role.
As the Charges Information element is repetitive it can capture charges related to previous legs of the
payment transaction.
Direct Debit Transaction Info’ Charge Information
Min 0 – Max * Min 1 – Max 1
504
```

## H0505

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=505|PDF 505]] · [[pacs.003#Biaya dan izin|Biaya dan izin]]

**pacs.003 FI to FI Customer Direct Debit – Requested Collection Date**

```text
It is defined by ISO Date expressed in the YYYY-MM-DD format.
10
pacs.003 FI to FI Customer Direct Debit – Requested Collection Date
Min 1 – Max 1
The pacs.003 message mandatory Requested Collection Date element, captures the date on which the
creditor requests that the amount of money is to be collected from the debtor.
Requested Collection Date
Direct Debit Transaction Information
505
```

## H0506

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=506|PDF 506]] · [[pacs.003#Biaya dan izin|Biaya dan izin]]

**pacs.003 FI to FI Customer Direct Debit – Direct Debit Transaction**

```text
Credit party that signs the mandate, may be used if
supported by the Direct Debit Schema. (see next page for
additional detail on this nested element)
The pacs.003 Direct Debit Transaction component provides information specific to the direct debit mandate.
Unique and unambiguous identification of the pre-notification which is
sent separately from the direct debit instruction.
Min 0 – Max 1
Direct
Debit
Transaction
Pre
Notification
Date
Provides further details of the direct debit mandate signed between
the creditor and the debtor. E.g., Mandate Identification, Date of
Signature and Electronic Signature.
Date on which the creditor notifies the debtor about the amount and date on
which the direct debit instruction will be presented to the debtor's agent. Direct Debit Transaction
Direct Debit Transaction Information
Pre
Notification
Identification
Creditor
Scheme
Identification
Mandate
Related
Information
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
pacs.003 FI to FI Customer Direct Debit – Direct Debit Transaction
506
```

## H0507

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=507|PDF 507]] · [[pacs.003#Biaya dan izin|Biaya dan izin]]

**pacs.003 FI to FI Customer Direct Debit – Creditor Scheme Identification**

```text
The Creditor Scheme Identification element within the pacs.003 message optionally provides information
related to the credit party that signs the mandate who is different from the Creditor.
The Creditor Scheme Identification element offers the following options:
Name
Postal Address: Not used often
Identification
Country of Residence
Contact Details
pacs.003 FI to FI Customer Direct Debit – Creditor Scheme Identification
Min 0 – Max 1
507
CGI-MP: recommends the use of Creditor Scheme Identification only if supported by the Direct Debit
Scheme.
Direct Debit Transaction
Direct Debit Transaction Information
Creditor Scheme Identification
CGI
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
507
```

## H0508

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=508|PDF 508]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Creditor**

```text
pacs.003 FI to FI Customer Direct Debit – Creditor
The ISO 20022 pacs messages describe the party credited for a
transaction as the Creditor. The Creditor sub elements describe
the Creditor in greater detail.
Creditor
Country of
Residence
Optional element to
capture the Creditor’s ISO
country code of residence
Identification
Nested element capturing the
various types of identifiers for
the party e.g. BIC, LEI etc.
Postal
Address
Nested element capturing either
structured or hybrid Creditor
address details
Direct Debit Transaction Info Creditor
Name
Mandatory Name, where a BIC
identifier is not provided, by
which the party is known
508
Min 1 – Max 1
U
```

## H0509

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=509|PDF 509]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Creditor Account**

```text
509
pacs.003 FI to FI Customer Direct Debit – Creditor Account
The pacs.003 Creditor Account is used to capture the account information for which a credit entry is
intended to be applied to the Creditor’s account, which are also reflected in their account Statement.
Min 0 – Max 1
The Creditor Account uses a variety of nested elements to capture information related to
the account.
Direct Debit Transaction Information
Min 1 – Max 1 Identification identifies the account maintained at the Creditor Agent (Account
Servicing Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Creditor Agent (Account
Servicing Institution)
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element
is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
```

## H0510

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=510|PDF 510]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Debtor Agent and Creditor Agent**

```text
pacs.003 FI to FI Customer Direct Debit – Debtor Agent and Creditor Agent
The Debtor Agent and Creditor Agent are static roles in the pacs.003 FI to FI Customer Direct Debit. These
agent maintain a relationship with their customers; the Debtor and Creditor.
Note: Although the Debtor Agent, Creditor Agent, Debtor and Creditor all maintain static roles in the
pacs messages, the description of these parties change in the reporting messages (camt) where the
Debtor Agent and Creditor Agent become the Statement Account Servicer and the Debtor and Creditor
become the Statement Account Owner. This will be explored further in the camt Cash Management
Reporting section.
Direct Debit Transaction Information
Debtor Agent
Creditor Agent
Min 1 – Max 1 Min 1 – Max 1
510
```

## H0511

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=511|PDF 511]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Debtor Agent Account and Creditor Agent Account**

```text
511
pacs.003 FI to FI Customer Direct Debit – Debtor Agent Account and Creditor Agent
Account
The pacs.003 Debtor Agent Account and Creditor Agent Account are used to capture the account
information related to these Agents. The nature of this element implies there is an Agent or Agent in
between the Debtor Agent and Creditor Agent in the direct debit transaction.
Min 0 – Max 1
The Debtor Agent Account and Creditor Agent Account use a variety of nested
elements to capture information related to the account.
Direct Debit Transaction Information
Min 1 – Max 1 Identification identifies the account maintained at the Account Servicing
Institution
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Account Servicing
Institution
Proxy captures an alternative identification of the account number such as an
email address. This element has further nested Type which is a choice of external
code list or proprietary code and Identification which are both mandatory where
the Proxy element is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Debtor Agent and Creditor Agent are a Financial Institution, therefore
the nested elements Name and Proxy are unlikely to be used.
```

## H0512

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=512|PDF 512]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Ultimate Debtor and Ultimate Creditor**

```text
pacs.003 FI to FI Customer Direct Debit – Ultimate Debtor and Ultimate Creditor
➢ CBPR+ premise is that an Ultimate Debtor has no financial
regulated direct account relationship with the corresponding Debtor.
➢ CBPR+ premise is that an Ultimate Creditor has no financial
regulated direct account relationship with the corresponding
Creditor.
The pacs.003 message introduces ultimate parties to the FI to FI Customer Direct Debit message. The
Ultimate Creditor element should not be confused with an Initiating Party who may send a direct debit
initiation request on behalf of the Creditor. (see dedication section on Initiating Party)
Note: Ultimate Debtor and Ultimate Creditor are removed
from the pacs.010 Financial Institution Direct Debit.
Ultimate
Party
Ultimate
Creditor
Ultimate
Debtor
Direct Debit Transaction Information
Ultimate Creditor
Ultimate Debtor
Min 0 – Max 1
Min 0 – Max 1
512
An account is often used a term to recognise an ongoing customer relationship. Non Agent payment provider are typically not
bound by the same regulatory oversight as an Agent (Financial Institution). They would therefore be classed as a Party to a
payment, where the account relationship with their customer would classify their customer as an Ultimate (Debtor or Creditor
depending on the payment scenario)
```

## H0513

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=513|PDF 513]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Initiating Party**

```text
pacs.003 FI to FI Customer Direct Debit – Initiating Party
The Initiating Party of a direct debit is often the Creditor themselves and
therefore this optional element is not necessary. More often the Initiating
Party is a third party providing direct debit collection services on behalf of the
Creditor (often referred to as a Third Party Provider) whereby the Creditor
maintains an account with the Creditor Agent but the Third Party Provider
has authority to initiate collection on behalf of the Creditor. This is distinctly
different from an Ultimate Party (such as Ultimate Creditor) who instructs the
Creditor to initiate a collection on their behalf.
In the context of a Direct Debit (pacs.003) or Request to Payment (pain.013) the Initiating Party is often the
Creditor, however the same context of a Third Party Provider can exist where the third party is responsible
for collecting funds on behalf of the Creditor.
A
Debtor Agent
Initiating Party
Debtor Third Party
Direct Debit Transaction Info’ Initiating Party
Min 0 – Max 1 Min 1 – Max 1
513
```

## H0514

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=514|PDF 514]] · [[pacs.003#Dua sisi|Dua sisi]]

**pacs.003 FI to FI Customer Direct Debit – Instructed and Instructing Agents**

```text
pacs.003 FI to FI Customer Direct Debit – Instructed and Instructing Agents
pacs.003
Instructed
Agent: Agent B
Instructing
Agent: Agent A
Instructing Agent and Instructed Agent
represent the Agents involved in the pacs
point-to-point message exchange. These
roles therefore change on each payment
leg.
B A
Instructing Agent and Instructed Agent elements are required in all pacs messages
and are available in the Direct Debit Transaction Information Direct Debit Transaction Information
Instructing Agent
Instructed Agent
514
```

## H0515

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=515|PDF 515]] · [[pacs.003#Debitur|Debitur]]

**pacs.003 FI to FI Customer Direct Debit – Intermediary Agents**

```text
Direct Debit Transaction Information
pacs.003 FI to FI Customer Direct Debit – Intermediary Agents
515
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
```

## H0516

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=516|PDF 516]] · [[pacs.003#Debitur|Debitur]]

**pacs.003 FI to FI Customer Direct Debit – Debtor**

```text
pacs.003 FI to FI Customer Direct Debit – Debtor
The ISO 20022 pacs messages describe the party debited for a
transaction as the Debtor. The Debtor sub elements describe the
Debtor in greater detail.
Debtor
Name
Mandatory Name (where a BIC
identifier is not provided) by
which the party is known
Identification
Nested element capturing the
various types of identifiers for
the party e.g. BIC, LEI etc.
Country of
Residence
Optional element to
capture the Debtor’s ISO
country code of residence
Postal
Address
Nested element capturing either
structured or hybrid Debtor
address details
Direct Debit Transaction Info’ Debtor
516
Min 1 – Max 1
U
```

## H0517

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=517|PDF 517]] · [[pacs.003#Debitur|Debitur]]

**pacs.003 FI to FI Customer Direct Debit – Debtor Account**

```text
517
pacs.003 FI to FI Customer Direct Debit – Debtor Account
The pacs.003 mandatory Debtor Account is used to capture the account information for which debit entry
is/has been applied to the Debtor’s account, which are also reflected in their account Statement.
Min 1 – Max 1
The Debtor Account uses a variety of nested elements to capture information related to
the account.
Direct Debit Transaction Information
Min 1 – Max 1 Identification identifies the account maintained at the Debtor Agent (Account Servicing
Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Debtor Agent (Account
Servicing Institution)
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element
is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
```

## H0518

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=518|PDF 518]] · [[pacs.003#Debitur|Debitur]]

**pacs.003 FI to FI Customer Direct Debit – High-Level Use Case involving an Ultimate Debtor**

```text
pacs.003 FI to FI Customer Direct Debit – High-Level Use Case involving an Ultimate Debtor
2
Agent A, the Creditor Agent,
initiates a direct debit
instruction by sending a
pacs.003 message to the
Debtor Agent (B).
3
Debtor, receives a statement
from their bank confirming the
monthly Debt Debit, for their
child (Ultimate Debtors) sports
club membership fee, has
debited either account,
A children sports clubs (Creditor), collects its monthly membership fee via direct debit, against the parents
(Debtor) of one of it members (Ultimate Debtor).
pacs.003
4
4
Debtor Agent (B) debits the
account of the Debtor, credits
the account of the Creditor
Agent and confirms the direct
debit status using a pain.002.
2
A B
518
*Mandate: the Creditor has a mandate, the right to collect funds from the Debtor’s account which is pre-defined for debits.
pacs.002
DR / CR
3
pain.008
pain.002
Sports club, the Creditor who
has a mandate* with the
Debtor, initiates a direct debit
instruction by sending a
pain.008 message to their
bank, Creditor Agent (A).
1
1
camt.053
```

## H0519

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=519|PDF 519]] · [[pacs.003#Tujuan dan pencocokan|Tujuan dan pencocokan]]

**pacs.003 FI to FI Customer Direct Debit – Purpose**

```text
pacs.003 FI to FI Customer Direct Debit – Purpose
The Purpose element within the pacs.003 FI to FI Customer Direct Debit captures the reason for the direct
debit transaction which may either use an external ISO Purpose code or a proprietary code.
The purpose is used to capture the nature of the payment e.g. IVPT Invoice Payment, FEES Payment of Fees
etc. and should not be confused with Regulatory Reporting codes. By definition this information is typically
defined by the Creditor.
Direct Debit Transaction Information
Purpose
Min 0 – Max 1
The externalised Purpose code set is classified by the purpose, for example commercial, for
which the numerous codes within the classification are each described by Name and
Definition.
For example, LOAR is classified within the Finance categorisation, with the Name Loan
Repayment described as a repayment of loan to lender.
519
Category Purpose also captures a High-Level purpose, which unlike Purpose is less granular but can trigger
special processing e.g. Category Purpose code SALA ‘Salary Payment’ may trigger a reporting process
which restricts sensitive data i.e., individual salary names.
```

## H0520

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=520|PDF 520]] · [[pacs.003#Tujuan dan pencocokan|Tujuan dan pencocokan]]

**pacs.003 FI to FI Customer Direct Debit – Regulatory Reporting**

```text
pacs.003 FI to FI Customer Direct Debit – Regulatory Reporting
The Regulatory Reporting element within the pacs.003 FI to FI Customer Direct Debit is nested to capture
regulatory and statutory information needed to report to the appropriate authority/s.
Min 0 – Max 10
Direct Debit Transaction Information Regulatory Reporting
Debit Credit Reporting Indicator
Authority
Details
The Debit Credit Reporting Indicator utilises an embedded choice of code
to indicate whether the regulatory reporting information applies to the:
• DEBT (debit)
• CRED (credit) or
• BOTH
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max *
The Authority element captures the Name and Country code of the
Authority/Entity requiring the regulatory reporting information.
The Details element provides the detail on the regulatory reporting
information.
520
```

## H0521

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=521|PDF 521]] · [[pacs.003#Tujuan dan pencocokan|Tujuan dan pencocokan]]

**pacs.003 FI to FI Customer Direct Debit – Related Remittance Information**

```text
pacs.003 FI to FI Customer Direct Debit – Related Remittance Information
The Related Remittance Information element within the pacs.003 FI to FI Customer Direct Debit is nested to
provide information related to the handling of remittance information. This information is typically provided by
the Creditor in the direct debit initiation request.
Direct Debit Transaction Info’ Related Remittance Information
Remittance Identification
Remittance Location Details
Min 0 – Max 1
Remittance advices are typically considered as a traditional value added service provided by the Creditor Agent to the Creditor, in order to
facilitate reconciliation for the Creditor. By nature this element can travel end-to-end within the pain, pacs and camt reporting messages.
Remittance Information is a dedicated element used both within the pacs and camt reporting messages, whereby this information can
travel end-to-end using ISO 20022. Related Remittance Information and Remittance Information are mutually exclusive (can’t both be
present)
Business examples are emerging where information is externalised using a URL repository solution.
The Remittance Identification captures a unique reference assigned by the initiating party of the collection to
identify the remittance information sent separately from the direct debit instruction.
The Remittance Location Details uses a set of nested elements to provide information on either the location
of or the delivery of remittance information.
• Method requires a code from an embedded list to detail the method used to deliver the remittance
advise information e.g. EMAL (email)
• Electronic Address provides an electronic address for which an agent is to send the remittance
information to e.g. the email address. It may also reference a URL where remittance information may
be deposited or retrieved.
• Postal Address provides the postal address to which an agent is to send the remittance information
Min 0 – Max 1
Min 0 – Max 2
521
```

## H0522

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=522|PDF 522]] · [[pacs.003#Tujuan dan pencocokan|Tujuan dan pencocokan]]

**pacs.003 FI to FI Customer Direct Debit – Remittance Information**

```text
pacs.003 FI to FI Customer Direct Debit – Remittance Information
The optional Remittance Information element within the pacs.003 FI to FI Customer Direct Debit is nested to
provide either Structured or Unstructured information related to direct debit collections, such as invoices.
Direct Debit Transaction Info’ Remittance Information
Structured
Unstructured
Remittance Information enable the matching/reconciliation of an entry that the direct
debit is intended to settle
Min 0 – Max 1
The Unstructured sub element captures free format Remittance Information which
is restricted in CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
Min 0 – Max 1
The Structured element is nested capturing rich structured Remittance Information,
and is unlimited in its multiplicity, but must not exceed 9,000 characters of business
information (does not include the xml element identification)
The use of this nested element should be bilaterally/multilaterally agreed, to ensure
end-to-end transportation of this data.
Min 0 – Max *
522
Related Remittance Information and Remittance Information are
mutually exclusive (can’t both be present)
```

## H0523

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=523|PDF 523]] · [[pacs.003#Tujuan dan pencocokan|Tujuan dan pencocokan]]

**pacs.003 FI to FI Customer Direct Debit – Structured Remittance Information**

```text
Structured <Strd>
Reference Document
Information
<RfrdDocInf>
Type <Tp>
Code Or Proprietary <CdOrPrtry>
Code <Cd> CINV
Number <Nb> A0000101
Related Date <Dt> 2019-10-29
In this example Referred Document
Information and it nested elements has
multiplicity which support up to 9,000
character of information. Whereby this
element can be repeated to include more
coded information such as another invoice.
element names
xml tag
business
information
example of Structured invoice information
pacs.003 FI to FI Customer Direct Debit – Structured Remittance Information
The bilaterally/multilaterally agreed Remittance Information which is Structured must not exceed 9,000 characters of business
content (i.e. the information). This nested element is used to capture a variety of structured remittance information.
The Creditor Remittance Information is provided to
the Creditor in the Cash Management Reporting
messages’ Remittance Information component, for
example, the camt.053 Bank to Customer Statement.
Remittance Information
Structured
Direct Debit Transaction Information
523
```

## H0524

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=524|PDF 524]] · [[pacs.003#Tiga keluaran|Tiga keluaran]]

**Index of pacs.003 Use Cases**

```text
Index of pacs.003 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution Customer Direct Debit
Use Case p.3.1.1 – High-Level FI to FI Customer Direct Debit (pacs.003) successful settlement
Use Case p.3.1.2 – High-Level FI to FI Customer Direct Debit (pacs.003) unsuccessful settlement
Use Case p.3.2.1 – High-Level FI to FI Customer Direct Debit (pacs.003) successful payment settlement
524
```

## H0525

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=525|PDF 525]] · [[pacs.003#Tiga keluaran|Tiga keluaran]]

**High-Level FI to FI Customer Direct Debit (pacs.003) successful settlement**

**Cara membaca kasus** · Bank pembayar mendebit dan melaporkan ACSC. Penerusan hasil positif ke pemrakarsa menggunakan pain.002 bila disepakati.

```text
camt.053
1
1
Creditor initiates a direct debit
instruction to the Creditor Agent
Creditor Agent (A) initiates a
direct debit collection by
sending a pacs.003 message to
the Debtor Agent with the
settlement method “INDA”
The Debtor Agent debits the account
of the Debtor, and may optionally
provide a notification e.g. debit
notification in addition to an account
statement (camt.053). The Debtor
Agent also provides a status update
ACSC (accepted settlement
completed) to the Creditor Agent.
pacs.003 pain.008
pain.002
2
Settlement
Complete
Creditor Agent (A) relays the status
ACSC (accepted settlement
completed) to the Initiating Party,
based upon a bilateral agreement
A
Use Case p.3.1.1
525
pacs.002
4
4
High-Level FI to FI Customer Direct Debit (pacs.003) successful settlement
B
2 3
3
```

## H0526

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=526|PDF 526]] · [[pacs.003#Tiga keluaran|Tiga keluaran]]

**High-Level FI to FI Customer Direct Debit (pacs.003) unsuccessful settlement**

**Cara membaca kasus** · Rekening tertutup membuat debit gagal. RJCT beserta alasan bergerak kembali melalui bank kreditur ke pemrakarsa.

```text
1
1
Creditor initiates a direct debit
instruction to the Creditor Agent
Creditor Agent (A) initiates a
direct debit collection by
sending a pacs.003 message to
the Debtor Agent with the
settlement method “INDA”
3
The Debtor Agent fails to debit the
account of the Debtor (e.g., account
is closed). The Debtor Agent
provides a status update RJCT
(Rejected) with the rejection reason
information.
pacs.003 pain.008
pain.002
2
3 2
Creditor Agent (A) relays the status
RJCT (Rejected) to the Initiating
Party with the rejection reason
information
A
Use Case p.3.1.2
526
pacs.002
4
4
High-Level FI to FI Customer Direct Debit (pacs.003) unsuccessful settlement
B
Reject
Reason
```

## H0527

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=527|PDF 527]] · [[pacs.003#Tiga keluaran|Tiga keluaran]]

**High-Level FI to FI Customer Direct Debit (pacs.003) successful payment settlement**

**Cara membaca kasus** · Setelah debit berhasil, B mengirim pacs.008 menuju C untuk mengkredit A. Ini contoh debit dan transfer lanjutan sebagai langkah berbeda.

```text
camt.053
Creditor (Agent A) initiates a
direct debit collection by
sending a pacs.003 message to
the Debtor Agent with the
settlement method “INDA”
The Debtor Agent debits the account
of the Debtor, and may optionally
provide a notification e.g. debit
notification in addition to an account
statement (camt.053).
pacs.003
1
A
Use Case p.3.2.1
527
pacs.002
High-Level FI to FI Customer Direct Debit (pacs.003) successful payment
settlement
B
1
2
2
C
pacs.008 camt.053
3
camt.054
4
Agent C produces an end of day
account statement report. An
optional real time notification e.g.
advice of credit may have also been
created at the time of the credit
posting
4
Agent B executes a payment towards
Agent C, to credit Agent A.
3
See use case p.8. use cases for
various other pacs.008 scenarios
```
