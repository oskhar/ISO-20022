---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 334
halaman_akhir: 372
msg_def: "pacs.009.001.08"
biz_svc: "swift.cbprplus.cov.04"
---

# Sumber pacs.009 COV

Kembali ke [[pacs.009 COV]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0334

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=334|PDF 334]] · [[pacs.009 COV#Dua lapisan|Dua lapisan]]

**pacs.009 (COV)**

```text
pacs.009 (COV)
Financial Institution
Credit Transfer (Cover)
334
```

## H0335

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=335|PDF 335]] · [[pacs.009 COV#Dua lapisan|Dua lapisan]]

**pacs.009 core versus cov**

```text
pacs.009 core versus cov
pacs.009
Group Header
Credit Transfer
Transaction
Information
pacs.009 (COV)
Group Header
Credit Transfer
Transaction
Information
Underlying
Customer Credit
Transfer
The pacs.009 has two main use cases:
• as a core Financial Institution
Credit Transfer message
• As a COV where it is used as cover
of (to settle) a pacs.008.
The pacs.009 COV therefore contain
information of the underlying Customer
Credit Transfer (pacs.008) for use in
the cover scenario, which is the key
attribute to differentiate between these
two use cases.
335
U
```

## H0336

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=336|PDF 336]] · [[pacs.009 COV#Dua lapisan|Dua lapisan]]

**High-Level message flow**

```text
High-Level message flow
pacs.009
pacs.009
camt.053
pacs.002
pacs.002
A B C D
pacs.009
The Financial Institution Credit Transfer message is sent by a Debtor
Financial Institution to a Creditor Financial Institution, directly or
through other agents and/or a payment clearing and settlement
system. It is used to move funds from a debtor account to a creditor,
where both Debtor and Creditor are Financial Institutions.
336
```

## H0337

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=337|PDF 337]] · [[pacs.009 COV#Dua lapisan|Dua lapisan]]

**High-Level message flow demonstrating the change in party roles between messages**

```text
High-Level message flow demonstrating the change in party
roles between messages
pacs.009 cov
pacs.009 cov
The Financial Institution Credit Transfer cover message is sent by a
Debtor Financial Institution to a Creditor Financial Institution, directly
or through other agents and/or a payment clearing and settlement
system. It is important to recognise that some roles change between
these parallel messages.
camt.053
pacs.002
pacs.002
pacs.008
pacs.002
C D A B
pacs.009 cov
pacs.008 pacs.009 cov Party
Debtor
Debtor
Creditor
Creditor Creditor Agent
Debtor Agent
Underlying Debtor
Underlying Creditor
camt.054
337
```

## H0338

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=338|PDF 338]] · [[pacs.009 COV#Dua lapisan|Dua lapisan]]

**High-Level Use Case demonstrating the change in party roles between messages**

```text
High-Level Use Case demonstrating the change in party
roles between messages
The correspondent banking cover payment method utilises
both the pacs.008 and pacs.009 cov as a whole transaction,
whereby the UETR element within these messages contain the
same UETR which effectively interlink the messages.
As an interlinked message it is important to understand the
way certain parties change their role in the pacs.009 cov This
is demonstrated in the example
pacs.008
pacs.002
pacs.009 cov pacs.009 cov
pacs.002
D DA C CA
C
D
DA CA
A D
B
C
pacs.009 cov
pacs.008 pacs.009 cov Party
Debtor
Debtor
Creditor
Creditor
Creditor
Agent
Debtor
Agent
Underlying Debtor
Underlying Creditor 338
```

## H0339

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=339|PDF 339]] · [[pacs.009 COV#Menyelesaikan cover|Menyelesaikan cover]]

**Group Header**

```text
Group Header
339
```

## H0340

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=340|PDF 340]] · [[pacs.009 COV#Menyelesaikan cover|Menyelesaikan cover]]

**pacs.009 (COV) Financial Institution Credit Transfer - Message Identification**

```text
pacs.009 (COV) Financial Institution Credit Transfer - Message Identification
Each ISO 20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For Payment Clearing and Settlement (pacs) messages the Message Identification has no exact
equivalent in the legacy MT payment message. However, the MT 202 Sender’s Reference (Field
20) could be considered a similar comparison where a pacs message contains a single
Transaction.
Each transaction’s Credit Transfer Transaction Information contains a variety of nested
Payment Identification elements to capture reference related to the individual transaction such
as a UETR (Unique End-to-end Transaction Reference)
Group Header Message Identification
340
Min 1 – Max 1
```

## H0341

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=341|PDF 341]] · [[pacs.009 COV#Menyelesaikan cover|Menyelesaikan cover]]

**pacs.009 (COV) Financial Institution Credit Transfer – Creation DateTime**

```text
pacs.009 (COV) Financial Institution Credit Transfer – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
341
The pacs.009 message Creation Date captures the date and time which the message was created.
Min 1 – Max 1
```

## H0342

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=342|PDF 342]] · [[pacs.009 COV#Menyelesaikan cover|Menyelesaikan cover]]

**pacs.009 (COV) Financial Institution Credit Transfer - Number of Transactions**

```text
pacs.009 (COV) Financial Institution Credit Transfer - Number of
Transactions
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
342
The pacs.009 message Number of Transactions captures the number of individual transaction contained
within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
```

## H0343

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=343|PDF 343]] · [[pacs.009 COV#Menyelesaikan cover|Menyelesaikan cover]]

**pacs.009 (COV) Financial Institution Credit Transfer– Settlement Information**

```text
Group Header Settlement Information Settlement Method
pacs.009 (COV) Financial Institution Credit Transfer– Settlement Information
D
2 7
The pacs.009 Settlement Method element within the Group Header Settlement Information, includes one of
the embedded codes to indicate how the payment message will be settled.
343
The Settlement Method element in the pacs.009 allows a choice of an embedded code.
INDA indicate this Customer Credit Transfer will be settlement by the InstructedAgent (as the Account
Servicing Institution) The account held at the InstructedAgent may captured in the dedicated Settlement
Account element.
INGA indicate this Customer Credit Transfer has already been settlement by the InstructingAgent, who
has credited the Account they service for the InstructedAgent (as an Account Owner). The account held
by the InstructedAgent with the InstructingAgent may captured in the dedicated Settlement Account
element.
$
Settlement Method code CLRG is not part of CBPR+ specifications but instead used in
Market Infrastructure specification (HVPS+)
Min 1 – Max 1
```

## H0344

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=344|PDF 344]] · [[pacs.009 COV#Menyelesaikan cover|Menyelesaikan cover]]

**pacs.009 (COV) FI to FI Customer Credit Transfer – Settlement Account**

```text
pacs.009 (COV) FI to FI Customer Credit Transfer – Settlement Account
The pacs.009 message Settlement Account is a nested element as part of Settlement Information, this
element identifies information related to an account used to settle the payment instruction.
Group Header Settlement Information
344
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

## H0345

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=345|PDF 345]] · [[pacs.009 COV#Hubungan referensi|Hubungan referensi]]

**Credit Transfer Transaction Information**

```text
Credit Transfer Transaction Information
345
```

## H0346

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=346|PDF 346]] · [[pacs.009 COV#Hubungan referensi|Hubungan referensi]]

**pacs.009 (COV) Financial Institution Credit Transfer - Payment Identification**

```text
pacs.009 (COV) Financial Institution Credit Transfer - Payment Identification
Payment
Identification
$
The pacs message Payment Identification provides a set of elements to identify the payment, of which
several are mandatory elements
Min 1 – Max 1
Credit Transfer Transaction Info’ Payment Identification
a point-to-point reference restricted in CBPR+ to 16 character
and directly comparable with the Sender’s Reference (Field
20) of the legacy MT payment message.
Instruction
Identification
Min 1 – Max 1
an end-to-end reference provided by the Debtor which must
be passed unchanged throughout the payment and reported
to the Creditor.
note: for a pacs.009 COV the end-to-end id is provided
(by the Debtor) from the pacs.008 Instruction id.
In a pacs.009 COR if the Debtor has not provided an
end-to-end identifier, the Debtor Agent may populate
“NOTPROVIDED” to comply the mandatory need of this
element.
End to End
Identification
Min 1 – Max 1
the end-to-end Transaction Reference created using the UUIDv4
standard. This reference must be passed unchanged throughout
the payment, it may also be created by the Debtor within their
Payment Initiation request, and also included in reporting
messages.
UETR
Min 1 – Max 1
346
```

## H0347

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=347|PDF 347]] · [[pacs.009 COV#Hubungan referensi|Hubungan referensi]]

**pacs.009 (COV) Financial Institution Credit Transfer - Payment Identification (continued)**

```text
pacs.009 (COV) Financial Institution Credit Transfer - Payment Identification
(continued)
Payment
Identification
$
The pacs message Payment Identification also provides a set of optional elements to identify the payment.
Min 1 – Max 1
Credit Transfer Transaction Info’ Payment Identification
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
347
```

## H0348

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=348|PDF 348]] · [[pacs.009 COV#Hubungan referensi|Hubungan referensi]]

**pacs.009 (COV) Financial Institution Credit Transfer - Payment Type Information**

```text
pacs.009 (COV) Financial Institution Credit Transfer - Payment Type
Information
Payment
Type
Information
The pacs message Payment Type Information provides a set of optional elements where the payment type
can be described.
i
Min 0 – Max 1
Credit Transfer Transaction Info’ Payment Type Info’
A nested element which may either use an external ISO
Service Level code or a proprietary code. It is used to
identify a particular agreed service level which should be
applied to the payment.
For example, code G001 can be used to identify a gpi Tracked
Cover Transfer similarly to Field 111 value 001 in the MT 202
COV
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
Clearing
Channel
Min 0 – Max 1
a choice of imbedded
codes representing
the clearing channel
to be used to process
the payment.
e.g., RTGS
348
Instruction
Priority
Min 0 – Max 1
a choice of imbedded
codes representing the
urgency considered by
the Instructing Agent,
this point-to-point
information may be used by the
InstructedAgent to differentiate
the processing priority.
```

## H0349

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=349|PDF 349]] · [[pacs.009 COV#Hubungan referensi|Hubungan referensi]]

**pacs.009 (COV) Financial Institution Credit Transfer– Interbank Settlement Amount and Date**

```text
pacs.009 (COV) Financial Institution Credit Transfer– Interbank Settlement Amount and
Date
A mandated currency amount moved between the Instructing Agent and the Instructed Agent.
This therefore is the point-to-point currency amount exchanged, comparable with the MT Field
32A
The pacs.009 message (unlike the pacs.008) has only one element to capture the amount of the Credit
Transfer, Interbank Settlement Amount.
Note: the Financial Institution Credit Transfer (pacs.009) has no Instructed Amount
element, Exchange Rate or Charger Bearer (unlike the pacs.008) as the Instructed
SettlementAmount is expected to be transferred across the end-to-end payment chain
without any charges being applied or currency conversions.
Interbank
Settlement
Amount £
$
¥
Credit Transfer Transaction Information
Interbank Settlement Amount
Min 1 – Max 1
349
Interbank
Settlement
Date
A mandated date on which the Interbank Settlement should be executed between the
Instructing Agent and the Instructed Agent. This therefore is the value date comparable with
the MT Field 32A
Min 1 – Max 1
```

## H0350

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=350|PDF 350]] · [[pacs.009 COV#Hubungan referensi|Hubungan referensi]]

**pacs.009 (COV) Financial Institution Credit Transfer – Settlement Priority, Time Indication & Request**

```text
The pacs.009 message has three optional elements to capture the optional information related to the settlement
of the instructions.
Credit Transfer Transaction Information
350
Min 0 – Max 1
Min 0 – Max 1
The Settlement Priority provides an optional choice of embedded codes to indicate the instruction’s
settlement priority from the perspective of the InstructingAgent. This point-to-point information may be used by
the InstructedAgent to identify the priority associated with the Settlement Method and should not be confused
with the Instruction Priority.
Note: Where the Settlement Method of the pacs.009 is ‘INDA’ (settled performed by the Instructed
Agent) this indicates the Settlement Priority. Code ‘INGA’ implies settlement has already occurred
for this point-to-point payment and therefore the Settlement Priority is not necessary.
Min 0 – Max 1
The Settlement Time Indication optionally captures the time settlement occurred at a transaction administrator
such as a Market Infrastructure.
This DateTime can be captured in two nested elements, Debit Date Time and Credit Date Time.
The Settlement Time Request optionally captures the time settlement is requested for the payment instruction
by the InstructingAgent. This Time can be capture in four nested elements:
• CLS Time the time the amount must be credit to CLS Bank
• Till Time the time until which the payment may be settled
• From Time the time from which the payment may be settled
• Reject Time the time from which the payment must be settled (to avoid reject)
pacs.009 (COV) Financial Institution Credit Transfer – Settlement Priority, Time Indication &
Request
```

## H0351

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=351|PDF 351]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer - Instructed and Instructing Agents**

```text
pacs.009 (COV) Financial Institution Credit Transfer - Instructed and Instructing
Agents
pacs.009
pacs.009 Instructing
Agent: Agent A
Instructed
Agent: Agent B
Instructing
Agent: Agent B
Instructed
Agent: Agent C
Instructing Agent and Instructed Agent
represent the Agents involved in the pacs
point-to-point message exchange. These
roles therefore change on each payment
leg.
A B C D
Instructing Agent and Instructed Agent elements are required in all pacs messages
and are only available in the Credit Transfer Information Credit Transfer Transaction Information
Instructing Agent
Instructed Agent
351
```

## H0352

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=352|PDF 352]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer – Previous Instructing Agents**

```text
Credit Transfer Transaction Information
pacs.009 (COV) Financial Institution Credit Transfer – Previous Instructing Agents
352
The pacs message can capture up to 3 Previous Instructing Agents, which represent an Agent who previously
only played a dynamic role in the payment between the Debtor Agent and Creditor Agent.
Debtor Agent and Creditor Agent elements must be present before the previous
Instructing Agent 1 element can be used
The Previous Instructing Agent 2 captures the second Previous Instructing Agent between the Previous
Instructing Agent 1 and the Previous Instructing Agent 3 (where present) and the Instructing Agent. This
optional element is comparable with the Field 72 second /INS/ occurrence in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Previous Instructing Agent 2 Account captured the account related between this Agent and Previous
Instructing Agent 2 (where present) or the Instructing Agent. This optional element has not comparable field in
the legacy FIN message.
The Previous Instructing Agent 1 captures the first historic Agent between the Debtor Agent and the Previous
Instructing Agent 2 (where present) and the Instructing Agent. This optional element is comparable with the
Field 72 first /INS/ occurrence in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Previous Instructing Agent 1 Account captured the account related between this Agent and Previous
Instructing Agent 2 (where present) or the Instructing Agent. This optional element has not comparable field in
the legacy FIN message
The Previous Instructing Agent 3 captures the third Previous Instructing Agent between the Agent and the
Instructing Agent. This optional element is comparable with the Field 72 third /INS/ occurrence in the legacy FIN
message.
Min 0 – Max 1
Min 0 – Max 1
The Previous Instructing Agent 3 Account captured the account related between this Agent and Previous
Instructing Agent 2 (where present) or the Instructing Agent. This optional element has not comparable field in
the legacy FIN message
```

## H0353

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=353|PDF 353]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer– Previous Instructing Agents versus Intermediary Agents**

```text
pacs.009 (COV) Financial Institution Credit Transfer– Previous Instructing Agents versus
Intermediary Agents
Instructing Agent &
Debtor Agent
Instructed Agent Creditor Agent Debtor Creditor IntermediaryAgent 1 IntermediaryAgent 2
Debtor Agent Creditor Agent &
Instructed Agent
Debtor Creditor Previous Instructing
Agent 1
Instructing Agent
Previous Instructing
Agent 2
Debtor Agent Creditor Agent Debtor Creditor IntermediaryAgent 1 Instructed Agent Instructing Agent
Debtor Agent Creditor Agent Debtor Creditor Previous Instructing
Agent 1
Instructed Agent Instructing Agent
The ISO 20022 pacs messages have a number of optional Agent elements whose roles change throughout the life cycle of the
payment. Intermediary Agent is an example of this, where these agents are classified in numeric order (i.e., Intermediary
Agent 1) Previous Instructing Agent however is a static role which allows additional Previous Instructing Agent to be
appended to the history of the payment.
The below diagram visualizes the change of Agent role at different stages of the payment transaction life cycle.
Note: the statics roles of Previous Instructing Agent transition into
Intermediary Agents in the potential return chain (refer to the pacs.004
section for Payment Returns)
C D E B F A G
353
```

## H0354

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=354|PDF 354]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer – Intermediary Agents**

```text
Credit Transfer Transaction Information
pacs.009 (COV) Financial Institution Credit Transfer – Intermediary Agents
354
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

## H0355

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=355|PDF 355]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer– Debtor**

```text
pacs.009 (COV) Financial Institution Credit Transfer– Debtor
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
Credit Transfer Transaction Info’ Debtor
355
LEI Legal entity identifier of the
financial institution.
U
```

## H0356

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=356|PDF 356]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer – Debtor Account**

```text
356
pacs.009 (COV) Financial Institution Credit Transfer – Debtor Account
The pacs.009 Debtor Account is used to capture the account information for which debit entry is/has
been applied to the Debtor’s account, which are also reflected in their account Statement.
Min 0 – Max 1
The Debtor Account uses a variety of nested elements to capture information related to
the account.
Credit Transfer Transaction Information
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
the pacs.009 the Debtor is a Financial Institution, therefore the nested
elements Name and Proxy are unlikely to be used.
```

## H0357

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=357|PDF 357]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer– Debtor Agent and Creditor Agent**

```text
pacs.009 (COV) Financial Institution Credit Transfer– Debtor Agent and Creditor Agent
The Debtor Agent and Creditor Agent are static roles in the pacs.009 FI to FI Customer Credit Transfer.
These agent maintain a relationship with their customers; the Debtor and Creditor. However, unlike the
pacs.008 Debtor Agent and Creditor Agent are optional, which cover the scenario where the Debtor and
Creditor (as Financial Institutions) maintain a direct Nostro/Vostro account relationship.
Note: Where the Debtor and Creditor maintain a relationship with the same intermediary counterpart. It
is recommended that this Agent is captured in the Creditor Agent element to align with translation from
the legacy MT message.
Credit Transfer Transaction Information
Debtor Agent
Creditor Agent
Min 0 – Max 1 Min 0 – Max 1
357
```

## H0358

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=358|PDF 358]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer – Debtor Agent Account and Creditor Agent Account**

```text
358
pacs.009 (COV) Financial Institution Credit Transfer – Debtor Agent Account and Creditor
Agent Account
The pacs.009 Debtor Agent Account and Creditor Agent Account is used to capture the account information
related to these Agents. The nature of this element implies there is an Agent or Agent in between the Debtor
Agent and Creditor Agent in the payment transaction.
Min 0 – Max 1
The Debtor Agent Account and Creditor Agent Account uses a variety of nested
elements to capture information related to the account.
Credit Transfer Transaction Information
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
Debtor Agent and Creditor Agent are Financial Institutions, therefore
the nested elements Name and Proxy are unlikely to be used.
```

## H0359

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=359|PDF 359]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer– Creditor**

```text
pacs.009 (COV) Financial Institution Credit Transfer– Creditor
The ISO 20022 pacs messages describe the Agent whose account
is credited for a transaction as the Creditor. The Creditor sub
elements describe the Creditor in greater detail.
Creditor
Credit Transfer Transaction Info Creditor
359
Certain legacy MT messages, such as the MT 200, identify
the Creditor from the message sender, whereas this party
would need to be repeated in the pacs.009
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
structured or hybrid Debtor
address details
LEI
Legal entity identifier of the
financial institution.
U
```

## H0360

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=360|PDF 360]] · [[pacs.009 COV#Lapisan bank|Lapisan bank]]

**pacs.009 (COV) Financial Institution Credit Transfer – Creditor Account**

```text
360
pacs.009 (COV) Financial Institution Credit Transfer – Creditor Account
The pacs.009 Creditor Account is used to capture the account information for which a credit entry is
intended to be applied to the Creditor’s account, which are also reflected in their account Statement.
Min 0 – Max 1
The Creditor Account uses a variety of nested elements to capture information related to
the account.
Credit Transfer Transaction Information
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
the pacs.009 the Creditor is a Financial Institution, therefore the
nested elements Name and Proxy are unlikely to be used.
```

## H0361

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=361|PDF 361]] · [[pacs.009 COV#Lapisan nasabah|Lapisan nasabah]]

**pacs.009 (COV) Financial Institution Credit Transfer– Instruction For elements**

```text
pacs.009 (COV) Financial Institution Credit Transfer– Instruction For elements
The Instruction for Next Agent and Instruction for Creditor Agent elements within the pacs.009 Financial
Institution Credit Transfer optionally provides information related to the processing of the payment for these
Agents.
Credit Transfer Transaction Information
Instruction for Creditor Agent
Instruction for Next Agent
The Instruction for Creditor Agent element offers a multiplicity of up to 2 occurrences of
information. This element enables:
➢ the use of 2 embedded codes to describe the instruction
➢ free format instruction information
➢ or both, where the free format complements the code.
The use of this element may be bilaterally agreed with the Creditor Agent. It must be passed
on throughout he life cycle of the transaction until the payment reaches the Credit Agent.
Min 0 – Max 2
The Instruction for Next Agent element offers a multiplicity of up to 6 occurrences of
information. This element is restricted to free format instruction information in CBPR+.
The element is used to provide instruction to the next Agent (which may not be the Creditor
Agent)
Min 0 – Max 6
361
```

## H0362

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=362|PDF 362]] · [[pacs.009 COV#Lapisan nasabah|Lapisan nasabah]]

**pacs.009 (COV) Financial Institution Credit Transfer – Purpose**

```text
pacs.009 (COV) Financial Institution Credit Transfer – Purpose
The Purpose elements within the pacs.009 Financial Institution Credit Transfer capture the reason for the
payment transaction which may either use an external ISO Purpose code or a proprietary code.
The purpose is used by the capture the nature of the payment e.g. CORT Trade Settlement Payment, CFEE
Cancellation Fees etc. and should not be confused with Regulatory Reporting codes present in the pacs.008.
Credit Transfer Transaction Information
Purpose
Min 0 – Max 1
The externalised Purpose code set is classified by the purpose, for example commercial, for
which the numerous codes within the classification are each described by Name and
Definition.
For example:
OTCD is classified within the Collateral categorisation, with the Name OTC Derivatives
described as a Cash collateral related to over-the-counter (OTC) Derivatives - in general for
example contracts which are traded and privately negotiated.
362
Category Purpose also captures a High-Level purpose, which unlike Purpose is less granular but can trigger
special processing e.g. Category Purpose code SECU ‘Securities’ may trigger pacs.002 Payment Status
Report to provide update on the progress of the payment to the previous Agent.
```

## H0363

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=363|PDF 363]] · [[pacs.009 COV#Lapisan nasabah|Lapisan nasabah]]

**pacs.009 (COV) Financial Institution Credit Transfer – Remittance Information**

```text
pacs.009 (COV) Financial Institution Credit Transfer – Remittance Information
The optional Remittance Information element within the pacs.009 COV Financial Institution Credit Transfer is
nested to provide Unstructured information related to payment.
Credit Transfer Transaction Info’ Remittance Information
Unstructured
Remittance Information enable the matching/reconciliation of an entry that the payment
is intended to settle.
Min 0 – Max 1
The Unstructured sub element captures free format Remittance Information which
is restricted in CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
Min 0 – Max 1
Note: the pacs.008 Remittance Information is captured in the pacs.009 COV within
the Underlying Customer Credit Transfer, Remittance Information element.
The Remittance Information in the pacs.009 COV is for Creditor this message (often
the Creditor Agent of the pacs.008) As this information is not present in the pacs.008 it
is unlikely the pacs.009 COV remittance information will be used.
363
```

## H0364

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=364|PDF 364]] · [[pacs.009 COV#Lapisan nasabah|Lapisan nasabah]]

**Pacs.009 (COV) Financial Institution Credit Transfer – Underlying Customer Credit Transfer**

```text
Pacs.009 (COV) Financial Institution Credit Transfer – Underlying Customer Credit
Transfer
The Underlying Customer Credit Transfer element is used when the pacs.009 Financial Institution Credit
Transfer message is being utilized to cover a pacs.008 FI to FI Customer Credit Transfer. The information
contained within this nested element relates directly to the information exchanged between the Instructing
Agent and Instructed Agent of the pacs.008 FI to FI Customer Credit Transfer and can be compared with
Sequence B of the legacy MT 202 COV.
pacs.008
Group
Header
Credit
Transfer
Transaction
Information
pacs.009
(cov)
Group
Header
Credit
Transfer
Transaction
Information
Underlying
Customer
Credit
Transfer
Credit Transfer Transaction Information
Underlying Customer Credit Transfer
364
When utilizing the Underlying Customer
Credit Transfer nested element as part of a
pacs.009 Financial Institution Credit
Transfer cover message the:
➢ Debtor
➢ Debtor Agent
➢ Creditor Agent
➢ Creditor
are all mandatory elements.
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Note: Instruction for Creditor
Agent from the Underlying
Customer Credit Transfer does
not need to be included
```

## H0365

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=365|PDF 365]] · [[pacs.009 COV#Variasi pendanaan|Variasi pendanaan]]

**Index of pacs.009 (COV) Use Cases**

```text
Index of pacs.009 (COV) Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Cover Method Financial Institution Payments
Use Case p.9.2.1 - High-Level Customer Credit Transfer (pacs.008) settled using the cover method (pacs.009 COV)
Use Case p.9.2.2 - High-Level Customer Credit Transfer (pacs.008) settled using the cover method (pacs.009 COV) over a Payment Market
Infrastructure
Use Case p.9.2.3 - High-Level Customer Credit Transfer (pacs.008) settled using the cover method (pacs.009 COV) where an incorrect intermediary
is used
Use Case p.9.2.4 – High-Level FI to FI Customer Credit Transfer involved a serial leg into a cover method (pacs.009 COV)
Use Case p.9.2.5 – High-Level FI to FI Customer Credit Transfer involved a serial leg in and out of a cover method (pacs.009 COV)
Use Case p.9.2.6 - High-Level FI to FI Customer Credit Transfer involved a serial leg out of a cover method (pacs.009 COV)
Use Case p.9.2.7 - High-Level Direct and Cover payment Creditor Agent Charge Payment Request
365
```

## H0366

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=366|PDF 366]] · [[pacs.009 COV#Variasi pendanaan|Variasi pendanaan]]

**High-Level Customer Credit Transfer (pacs.008) settled using the cover method (pacs.009 COV)**

**Cara membaca kasus** · C mengkredit D sebagai pihak pada jalur bank. D mencocokkan pendanaan dan mengkredit nasabah. Perhatikan perubahan peran D pada dua dokumen.

```text
Agent C produces an end of day
account statement report. An
optional real time notifications e.g.
advice of credit may have also been
created at the time of the credit
posting
Agent C receives the payment and
credits the account of Agent D as
the Creditor
Agent B processes the payment
on to Agent C
High-Level Customer Credit Transfer (pacs.008) settled using the cover
method (pacs.009 COV)
pacs.008
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Debtor Agent (A) initiates a payment using
the cover method to the Creditor Agent (D)
2a
2b
In parallel the Debtor Agent (A) initiates a covering
payment to credit the account of Agent (D) who become
the Creditor of the cover payment (pacs.009 cov).
Agent A’s role also changes in the cover payment
where it becomes the Debtor, whereby Agent A’s
account with their correspondent (Agent B) is debited.
5
5
6
pacs.002
Agent D reconciles the covering
funds and credits the account of the
Creditor, and may optionally
provide a notification e.g. credit
notification.
6
pacs.002
3 4
2b
3
4
A D
B C
Use Case p.9.2.1
366
```

## H0367

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=367|PDF 367]] · [[pacs.009 COV#Variasi pendanaan|Variasi pendanaan]]

**High-Level FI Customer Credit Transfer (pacs.008) settled using the cover method (pacs.009 COV) over a Payment Market Infrastructure**

**Cara membaca kasus** · Infrastruktur membantu setelmen antara perantara. Blok nasabah dasar tetap diperlukan pada COV agar identitas tujuan terbawa.

```text
Agent C produces an end of day
account statement report. An
optional real time notifications e.g.
advice of credit may have also been
created at the time of the credit
posting
Agent C receives the payment and
credits the account of Agent D
Agent B processes the payment
on Agent C, via the Payment
Market Infrastructure.
High-Level FI Customer Credit Transfer (pacs.008) settled using the cover
method (pacs.009 COV) over a Payment Market Infrastructure
pacs.008
pacs.002
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Debtor Agent (A) initiates a
payment using the cover method
to the Creditor Agent (D)
2a
In parallel the Debtor Agent (A)
initiates a covering payment to
credit the account of Agent (D)
with their correspondent (Agent
C)
6
6
7
pacs.009 cov
Settlement
Complete
pacs.002
Agent D reconciles the covering
funds and credits the account of the
Creditor, and may optionally
provide a notification e.g. credit
notification.
7
Payment Market Infrastructure,
settles the payment between Agent
B and Agent C as direct
participants of the Market
Infrastructure, and provides a
settlement confirmation to Agent B
4
4
5
5
3
3
2b
2b
A D
B
C
Market Infrastructure will either conform to HVPS+ guidelines or establish their
own usage guidelines based on the ISO 20022 standard.
Use Case p.9.2.2
367
```

## H0368

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=368|PDF 368]] · [[pacs.009 COV#Variasi pendanaan|Variasi pendanaan]]

**High-Level Customer Credit Transfer (pacs.008) settled using the cover method (pacs.009 COV) where an incorrect intermediary is used.**

**Cara membaca kasus** · Z menolak karena tidak memegang rekening D. B memperbaiki rute melalui C dengan UETR yang sama. Bedakan koreksi dari pecahan baru h.291.

```text
Agent C receives the payment and
credits the account of Agent D. Agent C
produces an end of day account
statement report. An optional real time
notifications e.g. advice of credit may
have also been created at the time of the
credit posting
Agent Z receives the payment and
recognises they do not hold the account of
Agent D as the Creditor. Agent Z reject the
cover payment (pacs.009 cov) using a
pacs.002 include the reject reason code
Agent B processes the payment on to
Agent Z
High-Level Customer Credit Transfer (pacs.008) settled using the cover
method (pacs.009 COV) where an incorrect intermediary is used.
pacs.008
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Debtor Agent (A) initiates a payment using
the cover method to the Creditor Agent (D)
2a
In parallel the Debtor Agent (A) initiates a covering
payment to credit the account of Agent (D) who become
the Creditor of the cover payment (pacs.009 cov).
Agent A’s role also changes in the cover payment
where it becomes the Debtor, whereby Agent A’s
account with their correspondent (Agent B) is debited.
5
5
6
pacs.002
Agent D reconciles the covering funds
and credits the account of the Creditor,
and may optionally provide a notification
e.g. credit notification.
6
pacs.002
pacs.009 cov
2b
2b
3
4
3
Recognising the error Agent B re-
processes the payment on to
Agent C using the same UETR
(correcting the error in step 3)
4
A D
B Z
C
Use Case p.9.2.3
368
```

## H0369

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=369|PDF 369]] · [[pacs.009 COV#Rantai campuran|Rantai campuran]]

**High-Level FI to FI Customer Credit Transfer involved a serial leg into a cover method (pacs.009 COV)**

**Cara membaca kasus** · Pasangan pesan pendanaan dibentuk setelah ruas serial awal. Bandingkan h.250 dari sudut transfer nasabah.

```text
Agent E receives the payment
instruction and credits the account of
the Creditor, and may optionally
provide a notification e.g. credit
notification. Alternatively, they may
have chosen to await until settlement
occurred in Step 6 based upon their
risk appetite.
Agent C processes the payment on
Agent D, using a correspondent
banking business relationship
High-Level FI to FI Customer Credit Transfer involved a serial leg into a cover
method (pacs.009 COV)
pacs.008
pacs.002
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
3a
Debtor Agent (A) initiates a
payment using the serial method
towards the Creditor Agent (E)
2
3a
3b
In parallel the Agent (B) initiates a
covering payment to credit the account
of Agent (E) with their correspondent
(Agent D)
3b
5
2 4
pacs.002
5
A E
C
Note settlement of step 5 could alternative occur between Agent C and D using a
Market Infrastructure..
Use Case p.9.2.4
369
B
pacs.008
pacs.002
D
Agent B initiates a payment
using the cover method towards
the Creditor Agent (E) by
sending a direct pacs.008 to
Agent E who they have business
relationship with.
Agent D receives the payment and
credits the account of Agent E.
Agent D produces an end of day
account statement report. An
optional real time notification e.g.
advice of credit may have also been
created at the time of the credit
posting
6
6
4
```

## H0370

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=370|PDF 370]] · [[pacs.009 COV#Rantai campuran|Rantai campuran]]

**High-Level FI to FI Customer Credit Transfer involved a serial leg in and out of a cover method (pacs.009 COV)**

**Cara membaca kasus** · Persilangan dua jalur terjadi di tengah rantai. Telusuri identitas sebelum masuk dan sesudah keluar dari bagian cover.

```text
Agent E receives the payment
instruction and process the payment
on to Agent F. Alternatively they may
have chosen to await until settlement
occurred in Step 6 based upon their
risk appetite.
Agent C processes the payment on
Agent D, using a correspondent
banking business relationship
High-Level FI to FI Customer Credit Transfer involved a serial leg in and out
of a cover method (pacs.009 COV)
pacs.008
pacs.002
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
3a
Debtor Agent (A) initiates a
payment using the serial method
towards the Creditor Agent (F)
2
3a
3b
In parallel the Agent (B) initiates a
covering payment to credit the account
of Agent (E) with their correspondent
(Agent D)
3b
4
5
2 7
pacs.002
Agent F receives the payment and
credits the account of the Creditor,
and may optionally provide a
notification e.g. credit notification.
7
5
A E
C
Note settlement of step 5 could alternative occur between Agent C and D using a
Market Infrastructure..
Use Case p.9.2.5
370
B
pacs.008
pacs.002
pacs.008
pacs.002 F
D
Agent B initiates a payment using
the cover method towards the
Creditor Agent (F) by sending a
direct pacs.008 to Agent E who they
have business relationship with.
Agent D receives the payment and
credits the account of Agent E.
Agent D produces an end of day
account statement report. An
optional real time notification e.g.
advice of credit may have also been
created at the time of the credit
posting
6
6
4
```

## H0371

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=371|PDF 371]] · [[pacs.009 COV#Rantai campuran|Rantai campuran]]

**High-Level FI to FI Customer Credit Transfer involved a serial leg out of a cover method (pacs.009 COV)**

**Cara membaca kasus** · Kredit rekening D di C menyelesaikan bagian pendanaan, sementara D masih meneruskan perintah ke E. Jangan menganggap D pasti bank terakhir.

```text
Agent D receives the payment
instruction and process the payment
on to Agent E. Alternatively they may
have chosen to await until settlement
occurred in Step 6 based upon their
risk appetite.
Agent B processes the payment on
Agent C, using a correspondent
banking business relationship
High-Level FI to FI Customer Credit Transfer involved a serial leg out of a
cover method (pacs.009 COV)
pacs.008
pacs.002
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
2a
2b
In parallel the Agent (A) initiates a
covering payment to credit the account
of Agent (D) with their correspondent
(Agent C)
2b
3
5
4
pacs.002
Agent E receives the payment and
credits the account of the Creditor,
and may optionally provide a
notification e.g. credit notification.
4
5
A D
Note settlement of step 5 could alternative occur between Agent B and C using a
Market Infrastructure..
Use Case p.9.2.6
371
pacs.008
pacs.002 E
B
Debtor Agent (A) initiates a
payment using the cover
method towards the Creditor
Agent (E) by sending a direct
pacs.008 to Agent D who they
have business relationship with.
Agent C receives the payment and
credits the account of Agent D.
Agent C produces an end of day
account statement report. An
optional real time notification e.g.
advice of credit may have also been
created at the time of the credit
posting
6
6
3
C
```

## H0372

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=372|PDF 372]] · [[pacs.009 COV#Rantai campuran|Rantai campuran]]

**High-Level Direct and Cover payment Creditor Agent Charge Payment Request**

**Cara membaca kasus** · Agen kreditur meminta biaya pada transaksi langsung dan cover. Pembayaran biaya melalui core mempunyai UETR baru dan referensi tagihan sebagai EndToEndId.

```text
Agent C receives the payment and
credits the account of Agent D
Agent B processes the payment on
Agent C, via the Payment Market
Infrastructure.
High-Level Direct and Cover payment Creditor Agent Charge Payment Request
pacs.008
pacs.009 cov
1
Debtor Agent (A) initiates a
payment (with Charge Bearer
DEBT) using the cover method to
the Creditor Agent (D)
1
Agent A settles the Charge Payment
Request by executing a pacs.009
towards Agent D (with a new UETR)
quoting the Charge Identification
reference as in the End-to-end
Identification of the payment.
pacs.009 cov
camt.106
Payment Market Infrastructure,
settles the payment between Agent
B and Agent C as direct
participants of the Market
Infrastructure.
A D
B C
Market Infrastructure will either conform to HVPS+ guidelines or establish their own
usage guidelines based on the ISO 20022 standard.
372
Use Case p.9.2.7
Creditor Agent (D) requests that
the Debtor (DEBT) pays a charge
for processing the payment.
Agent B send this request to the
Debtor’s bank (Debtor Agent)
2
pacs.009 pacs.009
5
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
1a
2
3
3
4
4
5
1a
```
