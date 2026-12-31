---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 260
halaman_akhir: 304
msg_def: "pacs.009.001.08"
biz_svc: "swift.cbprplus.04"
---

# Sumber pacs.009 core

Kembali ke [[pacs.009 core]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0260

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=260|PDF 260]] · [[pacs.009 core#Transfer lembaga|Transfer lembaga]]

**pacs.009**

```text
pacs.009
Financial Institution
Credit Transfer
260
```

## H0261

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=261|PDF 261]] · [[pacs.009 core#Transfer lembaga|Transfer lembaga]]

**pacs.009 (core)**

```text
pacs.009 (core)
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
Credit Transfer message.
• As a COV where it is used as cover
of (to settle) a pacs.008.
The pacs.009 COV therefore contain
information of the underlying Customer
Credit Transfer (pacs.008) for use in
the cover scenario, which is the key
attribute to differentiate between these
two use cases.
The pacs.009 may also be used as a
ADV where it is sent as an advice and
is settled using the pacs.009 as a core
message.
261
U
```

## H0262

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=262|PDF 262]] · [[pacs.009 core#Transfer lembaga|Transfer lembaga]]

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
262
```

## H0263

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=263|PDF 263]] · [[pacs.009 core#Kepala pesan|Kepala pesan]]

**Group Header**

```text
Group Header
263
```

## H0264

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=264|PDF 264]] · [[pacs.009 core#Kepala pesan|Kepala pesan]]

**pacs.009 Financial Institution Credit Transfer - Message Identification**

```text
pacs.009 Financial Institution Credit Transfer - Message Identification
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
264
Min 1 – Max 1
```

## H0265

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=265|PDF 265]] · [[pacs.009 core#Kepala pesan|Kepala pesan]]

**pacs.009 Financial Institution Credit Transfer – Creation DateTime**

```text
pacs.009 Financial Institution Credit Transfer – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
265
The pacs.009 message Creation Date captures the date and time which the message was created.
Min 1 – Max 1
```

## H0266

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=266|PDF 266]] · [[pacs.009 core#Kepala pesan|Kepala pesan]]

**pacs.009 Financial Institution Credit Transfer - Number of Transactions**

```text
pacs.009 Financial Institution Credit Transfer - Number of Transactions
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
266
The pacs.009 message Number of Transactions captures the number of individual transaction contained
within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
```

## H0267

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=267|PDF 267]] · [[pacs.009 core#Kepala pesan|Kepala pesan]]

**pacs.009 Financial Institution Credit Transfer– Settlement Information**

```text
Group Header Settlement Information Settlement Method
pacs.009 Financial Institution Credit Transfer– Settlement Information
D
2 7
The pacs.009 Settlement Method element within the Group Header Settlement Information, includes one of
the embedded codes to indicate how the payment message will be settled.
267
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

## H0268

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=268|PDF 268]] · [[pacs.009 core#Kepala pesan|Kepala pesan]]

**pacs.009 FI to FI Customer Credit Transfer – Settlement Account**

```text
pacs.009 FI to FI Customer Credit Transfer – Settlement Account
The pacs.009 message Settlement Account is a nested element as part of Settlement Information, this
element identifies information related to an account used to settle the payment instruction.
Group Header Settlement Information
268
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

## H0269

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=269|PDF 269]] · [[pacs.009 core#Transaksi|Transaksi]]

**Credit Transfer Transaction Information**

```text
Credit Transfer Transaction Information
269
```

## H0270

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=270|PDF 270]] · [[pacs.009 core#Transaksi|Transaksi]]

**pacs.009 Financial Institution Credit Transfer - Payment Identification**

```text
pacs.009 Financial Institution Credit Transfer - Payment Identification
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
by the Debtor from the pacs.008 Instruction id.
In a pacs.009 COR if the Debtor has not provide an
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
270
```

## H0271

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=271|PDF 271]] · [[pacs.009 core#Transaksi|Transaksi]]

**pacs.009 Financial Institution Credit Transfer - Payment Identification (continued)**

```text
pacs.009 Financial Institution Credit Transfer - Payment Identification (continued)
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
271
```

## H0272

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=272|PDF 272]] · [[pacs.009 core#Transaksi|Transaksi]]

**pacs.009 Financial Institution Credit Transfer - Payment Type Information**

```text
pacs.009 Financial Institution Credit Transfer - Payment Type Information
Payment
Type
Information
The pacs message Payment Type Information provides a set of optional elements where the payment type
can be described.
i
Min 0 – Max 1
Credit Transfer Transaction Info’ Payment Type Info’
A nested element which may either use an external ISO
Service Level code* or a proprietary code. It is used to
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
272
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
*note - where a service level is not bilaterally agreed, it may be ignored.
```

## H0273

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=273|PDF 273]] · [[pacs.009 core#Transaksi|Transaksi]]

**pacs.009 Financial Institution Credit Transfer– Interbank Settlement Amount and Date**

```text
pacs.009 Financial Institution Credit Transfer– Interbank Settlement Amount and Date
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
273
Interbank
Settlement
Date
A mandated date on which the Interbank Settlement should be executed between the
Instructing Agent and the Instructed Agent. This therefore is the value date comparable with
the MT Field 32A
Min 1 – Max 1
```

## H0274

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=274|PDF 274]] · [[pacs.009 core#Transaksi|Transaksi]]

**pacs.009 Financial Institution Credit Transfer – Settlement Priority, Time Indication & Request**

```text
The pacs.009 message has three optional elements to capture the optional information related to the settlement
of the instructions.
Credit Transfer Transaction Information
274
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
pacs.009 Financial Institution Credit Transfer – Settlement Priority, Time Indication &
Request
```

## H0275

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=275|PDF 275]] · [[pacs.009 core#Perantara|Perantara]]

**pacs.009 Financial Institution Credit Transfer – Previous Instructing Agents**

```text
Credit Transfer Transaction Information
pacs.009 Financial Institution Credit Transfer – Previous Instructing Agents
The pacs message can capture up to 3 Previous Instructing Agents, which represent an Agent who previously
only played a dynamic role in the payment between the Debtor Agent and Creditor Agent.
Debtor Agent and Creditor Agent elements must be present before the previous
Instructing Agent 1 element can be used
275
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

## H0276

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=276|PDF 276]] · [[pacs.009 core#Perantara|Perantara]]

**pacs.009 Financial Institution Credit Transfer - Instructed and Instructing Agents**

```text
pacs.009 Financial Institution Credit Transfer - Instructed and Instructing Agents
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
276
```

## H0277

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=277|PDF 277]] · [[pacs.009 core#Perantara|Perantara]]

**pacs.009 Financial Institution Credit Transfer– Previous Instructing Agents versus Intermediary Agents**

```text
pacs.009 Financial Institution Credit Transfer– Previous Instructing Agents versus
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
payment. Intermediary Agent is an example of this, where these agents are classified in numeric order (i.e. Intermediary Agent
1) Previous Instructing Agent however is a static role which allows additional Previous Instructing Agent to be appended to
the history of the payment.
The below diagram visualizes the change of Agent role at different stages of the payment transaction life cycle.
Note: the statics roles of Previous Instructing Agent transition into
Intermediary Agents in the potential return chain (refer to the pacs.004
section for Payment Returns)
C D E B F A G
277
```

## H0278

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=278|PDF 278]] · [[pacs.009 core#Perantara|Perantara]]

**pacs.009 Financial Institution Credit Transfer – Intermediary Agents**

```text
Credit Transfer Transaction Information
pacs.009 Financial Institution Credit Transfer – Intermediary Agents
278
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

## H0279

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=279|PDF 279]] · [[pacs.009 core#Pihak dan rekening|Pihak dan rekening]]

**pacs.009 Financial Institution Credit Transfer– Debtor**

```text
pacs.009 Financial Institution Credit Transfer– Debtor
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
279
LEI Legal entity identifier of the
financial institution.
The Debtor of the pacs.009 where used to settle a pacs.009 ADV remains
the original Debtor of the pacs.009 ADV to provide party transparency.
U
```

## H0280

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=280|PDF 280]] · [[pacs.009 core#Pihak dan rekening|Pihak dan rekening]]

**pacs.009 Financial Institution Credit Transfer – Debtor Account**

```text
280
pacs.009 Financial Institution Credit Transfer – Debtor Account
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

## H0281

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=281|PDF 281]] · [[pacs.009 core#Pihak dan rekening|Pihak dan rekening]]

**pacs.009 Financial Institution Credit Transfer– Debtor Agent and Creditor Agent**

```text
pacs.009 Financial Institution Credit Transfer– Debtor Agent and Creditor Agent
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
281
```

## H0282

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=282|PDF 282]] · [[pacs.009 core#Pihak dan rekening|Pihak dan rekening]]

**pacs.009 Financial Institution Credit Transfer – Debtor Agent Account and Creditor Agent Account**

```text
282
pacs.009 Financial Institution Credit Transfer – Debtor Agent Account and Creditor Agent
Account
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
Debtor Agent and Creditor Agent are a Financial Institutions, therefore
the nested elements Name and Proxy are unlikely to be used.
```

## H0283

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=283|PDF 283]] · [[pacs.009 core#Pihak dan rekening|Pihak dan rekening]]

**pacs.009 Financial Institution Credit Transfer– Creditor**

```text
pacs.009 Financial Institution Credit Transfer– Creditor
The ISO 20022 pacs messages describe the Agent whose account
is credited for a transaction as the Creditor. The Creditor sub
elements describe the Creditor in greater detail.
Creditor
Credit Transfer Transaction Info Creditor
283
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

## H0284

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=284|PDF 284]] · [[pacs.009 core#Pihak dan rekening|Pihak dan rekening]]

**pacs.009 Financial Institution Credit Transfer – Creditor Account**

```text
284
pacs.009 Financial Institution Credit Transfer – Creditor Account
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

## H0285

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=285|PDF 285]] · [[pacs.009 core#Informasi operasional|Informasi operasional]]

**pacs.009 Financial Institution Credit Transfer– Instruction For elements**

```text
pacs.009 Financial Institution Credit Transfer– Instruction For elements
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
on throughout the life cycle of the transaction until the payment reaches the Credit Agent.
Min 0 – Max 2
The Instruction for Next Agent element offers a multiplicity of up to 6 occurrences of
information. This element is restricted to free format instruction information in CBPR+.
The element is used to provide instruction to the next Agent (which may not be the Creditor
Agent)
Min 0 – Max 6
285
The Creditor of the pacs.009 ADV is captured in the pacs.009 (used to settle the pacs.009 ADV) Instruction
for Creditor Agent, Instruction Information element preceded by /UDLC/ (UnDerLying Creditor) to provide
party transparency in the settlement message.
```

## H0286

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=286|PDF 286]] · [[pacs.009 core#Informasi operasional|Informasi operasional]]

**pacs.009 Financial Institution Credit Transfer– Instruction for Creditor Agent**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

**Beberapa contoh alamat dicoret pada slide ini. Teks di bawah termasuk isi yang sudah dihapus.**

```text
pacs.009 Financial Institution Credit Transfer– Instruction for Creditor Agent
An Instruction for Creditor Agent elements within the pacs.009 Financial Institution Credit Transfer, used to
settle a pacs.009 Financial Institution Credit Transfer Advice (ADV), provides information related to the Creditor
in the advice message (Underlying Creditor).
Min 0 – Max 2
286
pacs.009 Instruction for Creditor Agent/Instruction
Information.
Up to 2 occurrences of Instruction Information may be
provided. The last available occurrence of Instruction
Information, preceded by /UDLC/, must be used to capture
the Underlying Creditor provided in the pacs.009ADV.
The Creditor of the pacs.009ADV are commonly
captured in one of the following ways:
• As a BIC (BICFI) either on its own, or
• As a Clearing System Member Identification or a
LEI with Name, and Postal Address
pacs.009 ADV
Creditor/Financial Institution
Data example
BICFI ABCDGB22
Clearing
System
Member
Identification
Clearing System
Identification
GBDSC
Member
Identification
205050
LEI 123456A1BCDEFG2T54
Name ABC BANK
Address Various
Structured
elements
252
HIGH STREET
LONDON
EC1 1WX
GB
Address Line
(unstructured)
252 HIGH STREET
LONDON EC1 1WX
GB
BICFI is preferred, alternatively, Name and Postal Address should
be prioritised.
pacs.009
Instruction for Creditor Agent/Instruction Information
/UDLC/ABCDGB22
OR
/UDLC/ABC BANK LONDON GB
OR
/UDLC/ABC BANK LONDON EC1 1WX GB
BICFI only.
Name and structured or hybrid Postal
Address (TownName and Country Code
should be prioritised are mandatory).
Name and unstructured Address Line
(TownName and Country Code should be
prioritised, where possible).
U
```

## H0287

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=287|PDF 287]] · [[pacs.009 core#Informasi operasional|Informasi operasional]]

**pacs.009 Financial Institution Credit Transfer – Purpose**

```text
pacs.009 Financial Institution Credit Transfer – Purpose
The Purpose elements within the pacs.009 Financial Institution Credit Transfer capture the reason for the
payment transaction which may either use an external ISO Purpose code or a proprietary code.
The purpose is used by the capture the nature of the payment e.g., CORT Trade Settlement Payment, CFEE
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
287
Category Purpose also captures a High-Level purpose, which unlike Purpose is less granular but can trigger
special processing e.g., Category Purpose code SECU ‘Securities’ may trigger pacs.002 Payment Status
Report to provide update on the progress of the payment to the previous Agent.
```

## H0288

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=288|PDF 288]] · [[pacs.009 core#Informasi operasional|Informasi operasional]]

**pacs.009 Financial Institution Credit Transfer – Remittance Information**

```text
pacs.009 Financial Institution Credit Transfer – Remittance Information
The optional Remittance Information element within the pacs.009 Financial Institution Credit Transfer is
nested to provide Unstructured information related to payment.
Credit Transfer Transaction Info’ Remittance Information
Unstructured
Remittance Information enable the matching/reconciliation of an entry that the payment
is intended to settle
Min 0 – Max 1
The Unstructured sub element captures free format Remittance Information which
is restricted in CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
Min 0 – Max 1
Note: unlike the pacs.008 Remittance Information can only be captured in an
Unstructured element in the pacs.009 Financial Institution Credit Transfer.
Remittance Information is however a dedicated element used both within the pacs
and camt reporting messages, whereby this information can travel end-to-end using
ISO 20022.
288
```

## H0289

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=289|PDF 289]] · [[pacs.009 core#Perjalanan pokok|Perjalanan pokok]]

**Index of pacs.009 Use Cases**

```text
Index of pacs.009 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution Payments
Use Case p.9.1.1 – High-Level Financial Institution Credit Transfer (pacs.009) settled over a Payment Market Infrastructure
Use Case p.9.1.1.a – High-Level split Financial Institution Credit Transfer (pacs.009) settled over a Payment Market Infrastructure
Use Case p.9.1.1.b – High-Level split Financial Institution Credit Transfer (pacs.009) settled over a Payment Market Infrastructure
Use Case p.9.1.2 - High-Level Financial Institution Credit Transfer (pacs.009) pre-advised settled using pacs.009.
Use Case p.9.1.3.1 - High-Level First IntermediaryAgent Charge Payment Request
Use Case p.9.1.3.2 - High-Level Second IntermediaryAgent Charge Payment Request
Use Case p.9.1.3.3 - High-Level Second IntermediaryAgent Charge Payment Request (Forwarded)
Use Case p.9.1.3.4 - High-Level Creditor Agent Charge Payment Request
Use Case p.9.1.3.5 - High-Level Creditor Agent Charge Payment Request (Forwarded)
Use Case p.9.FX1.b - High-Level Financial Institution Credit Transfer (pacs.009) to settle Foreign Exchange contract between two Financial
Institutions
Use Case p.9.FX1.s - High-Level Financial Institution Credit Transfer (pacs.009) to settle Foreign Exchange contract between two Financial
Institutions
Serial Financial Institution Payments – Securities related payment
Use Case p.9.SC.1 – to Financial Institution arising from Security trade
Use Case p.9.SC.2 – to Financial Institution Creditor for cash securities split settlement scenario
Use Case p.9.SC.3 – to Financial Institution Creditor for cash securities split settlement scenario – Custodian is CSD Participant
Use Case p.9.SC.4 – to Financial Institution for securities and other transactions
Use Case p.9.SC.5 – to Financial Institution Creditor for own account transfers
289
U
```

## H0290

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=290|PDF 290]] · [[pacs.009 core#Perjalanan pokok|Perjalanan pokok]]

**High-Level Financial Institution Credit Transfer (pacs.009) settled over a Payment Market Infrastructure**

**Cara membaca kasus** · Pembayaran milik lembaga melewati sistem pasar. Cari rekening lembaga mana yang bertambah setelah peserta menerima konfirmasi.

```text
Agent C credits the account of the
Creditor (Agent D), and may
optionally provide a notification
e.g. credit notification in addition to
an account statement (camt.054)
in addition to a customer statement
(camt.053)
High-Level Financial Institution Credit Transfer (pacs.009) settled over a
Payment Market Infrastructure
1
Debtor initiates a payment
instruction to the Debtor Agent
2
Agent B processes the payment
on Agent C, via the Payment
Market Infrastructure.
3 Payment Market Infrastructure,
settles the payment between
Agent B and Agent C as direct
participants of the Market
Infrastructure, and provides a
settlement confirmation to Agent B
pacs.009 camt.053 pacs.009
pacs.002
2 3
Settlement
Complete
4
4
1
pacs.002
A B C D
Market Infrastructure will either conform to HVPS+ guidelines or establish their
own usage guidelines based on the ISO 20022 standard.
Use Case p.9.1.1
camt.054
290
pacs.009
```

## H0291

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=291|PDF 291]] · [[pacs.009 core#Perjalanan pokok|Perjalanan pokok]]

**High-Level split Financial Institution Credit Transfer (pacs.009) settled over a Payment Market Infrastructure**

**Cara membaca kasus** · Seperti h.247, pemecahan akibat batas skema menghasilkan UETR baru per pecahan. Di sini dana milik lembaga. Simpan satu hubungan induk ke banyak bagian.

```text
Agent C credits the account of the
Creditor (Agent D), and may
optionally provide notifications e.g.
credit notification in addition to an
account statement (camt.054) in
addition to a customer statement
(camt.053)
High-Level split Financial Institution Credit Transfer (pacs.009) settled over a
Payment Market Infrastructure
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Payment Market Infrastructure,
settles the payment between
Agent B and Agent C as direct
participants of the Market
Infrastructure, and provides a
settlement confirmation to Agent B
pacs.009 camt.053 pacs.009
pacs.002
2a 3a 4
4
1
pacs.002
A B C D
Market Infrastructure will either conform to HVPS+ guidelines or establish their
own usage guidelines based on the ISO 20022 standard.
Use Case p.9.1.1.a
camt.054
291
pacs.009
pacs.009
pacs.002
pacs.009
Agent B processes the payment onto
Agent C, via the Payment Market
Infrastructure. However, as the
Interbank Settlement amount exceeds
a scheme agreed threshold the
payment is split into various smaller
payments, each using a new UETR
and a split Service Level
2b
Agent B processes the second
payment onto Agent C, via the
Payment Market Infrastructure,
using the same split Service Level
and a new UETR
2b
3b
3a
3b
```

## H0292

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=292|PDF 292]] · [[pacs.009 core#Perjalanan pokok|Perjalanan pokok]]

**High-Level Financial Institution Credit Transfer (pacs.009) pre-advised using pacs.009 (advice)**

**Cara membaca kasus** · ADV memberi tahu lebih awal. Core memindahkan dana lembaga. Uji pasangan dengan mengambil InstrId dari pemberitahuan dan mencari EndToEndId pembayaran.

```text
Agent E receives the payment and
credits the account of Agent F as
the Creditor, and may optionally
provide a notification e.g. credit
notification.
Agent C processes the payment on to
Agent D
High-Level Financial Institution Credit Transfer (pacs.009) pre-advised using
pacs.009 (advice)
pacs.009
(ADV)
pacs.009
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Debtor Agent (B) provided a notification to
Creditor Agent (E) using a pacs.009 advice to
indicate a ‘pre-advise and provides the related
payment details (in step 2b) This provides Agent
E the ability to take the payment amount into
their position, particularly where final settlement
in step 5 occur after their business day. (i.e. time
zone differences between the various Agent in
the payment chain.
2a
2b
In parallel the Debtor Agent (B) initiates a
payment to credit the account of Agent (E)
as the creditor in the pacs.009 settlement
message
5
pacs.002
3
4
2b
3
4
B E
C D
Use Case p.9.1.2
camt.054
A F
292
Agent D credits the account of
Agent E and should provide a
notification e.g. credit notification
(camt.054) in addition to a
customer statement (camt.053)
5
Note: the pacs.009ADV only operates in a direct advice message to the Creditor Agent
(Agent E above) with the pacs.009 used to settle this Agent.
```

## H0293

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=293|PDF 293]] · [[pacs.009 core#Permintaan biaya|Permintaan biaya]]

**High-Level First Intermediary Agent Charge Payment Request**

**Cara membaca kasus** · Perantara pertama meminta biaya. Pisahkan nominal pokok pembayaran semula dari dana yang kemudian digunakan untuk membayar jasa perantara.

```text
High-Level First Intermediary Agent Charge Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment (with Charge
Bearer DEBT) towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B requests that the Debtor
pays a charge for processing the
payment. Agent B send this
request to the Debtor’s bank
(Debtor Agent)
1a
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
B C A D
Use Case p.9.1.3.1
293
pacs.009
Agent A settles the Charge
Payment Request by executing a
pacs.009 quoting the Charge
Identification reference as in the
End-to-end Identifier of the
payment
1b
1b
1a
```

## H0294

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=294|PDF 294]] · [[pacs.009 core#Permintaan biaya|Permintaan biaya]]

**High-Level Second Intermediary Agent Charge Payment Request**

**Cara membaca kasus** · Perantara kedua dapat meminta biaya. Dalam contoh pelunasannya mendapat UETR baru dan referensi biaya diteruskan untuk pencocokan.

```text
High-Level Second Intermediary Agent Charge Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial payment
towards the Creditor Agent (D)
using Agents C as an
intermediary.
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
As Agent B’s previous Charge Payment Request was sufficient to settle additional Charge Requestor claims,
Agent B can settle this Charge Payment Request themselves.
B C A D
Use Case p.9.1.3.2
294
2
camt.106
pacs.009
2
Agent C requests that the Debtor
pays a charge for processing the
payment. Agent C send this
request to the Debtor’s bank
(Debtor Agent) via Agent B
Agent B settles the Charge
Payment Request by executing a
pacs.009 (with a new UETR)
quoting the Charge Identification
reference as in the End to end
Identifier of the payment.
2a
2b
2a 2b
```

## H0295

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=295|PDF 295]] · [[pacs.009 core#Permintaan biaya|Permintaan biaya]]

**High-Level Second Intermediary Agent Charge Payment Request (Forwarded)**

**Cara membaca kasus** · Permintaan biaya perantara kedua diteruskan. Identitas penerus sekarang mungkin berbeda dari bank yang berhak atas pelunasan.

```text
High-Level Second Intermediary Agent Charge Payment Request (Forwarded)
pacs.008
1
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial payment
towards the Creditor Agent (D)
using Agents C as an
intermediary.
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
As Agent B’s previous Charge Payment Request had only requested their charges i.e. was not sufficient to settle
additional Charge Requestor claims, Agent B forwards this Charge Payment Request.
B C A D
Use Case p.9.1.3.3
295
2
camt.106
pacs.009
2
Agent C requests that the Debtor
pays a charge for processing the
payment. Agent C send this
request to the Debtor’s bank
(Debtor Agent) via Agent B
camt.106
pacs.009 2c
Agent B executes the
payment which settles the
Charge Payment Request
Agent A settles the Charge Payment Request by
executing a pacs.009 (with a new UETR) towards
Agent C quoting the Charge Identification reference
as in the End to end Identifier of the payment.
Agent B forwards the request
that the Debtor pays a charge for
processing the payment to the
Debtor’s bank (Debtor Agent)
2a
2d
2b
2a 2b
2c 2d
```

## H0296

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=296|PDF 296]] · [[pacs.009 core#Permintaan biaya|Permintaan biaya]]

**High-Level Creditor Agent Charge Payment Request**

**Cara membaca kasus** · Bank kreditur meminta biaya setelah transaksi dasar. Acuan biaya di pembayaran baru menjelaskan hubungan dengan tagihan.

```text
High-Level Creditor Agent Charge Payment Request
pacs.008
1
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial payment
towards the Creditor Agent (D)
using Agents C as an
intermediary.
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106.
As Agent C’s previous Charge Payment Request was sufficient to settle additional Charge Requestor claims,
Agent B can settle this Charge Payment Request themselves.
B C A D
Use Case p.9.1.3.4
296
2
camt.106
3
pacs.009
2
Agent D requests that the Debtor
pays a charge for processing the
payment. Agent D send this
request to the Debtor’s bank
(Debtor Agent) via Agent C
3b
Agent C settles the Charge
Payment Request by executing a
pacs.009 (with a new UETR)
quoting the Charge Identification
reference as in the End to end
Identifier of the payment.
3a
3a 3b
```

## H0297

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=297|PDF 297]] · [[pacs.009 core#Permintaan biaya|Permintaan biaya]]

**High-Level Creditor Agent Charge Payment Request (Forwarded)**

**Cara membaca kasus** · Penagihan bank kreditur menempuh jalur penerusan. Rekam siapa menerima permintaan tiap tahap agar tidak melunasi permintaan sama dua kali.

```text
High-Level Creditor Agent Charge Payment Request (Forwarded)
pacs.008
1
pacs.008 pacs.008
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106.
As Agent C’s previous Charge Payment Request had only requested their charges i.e. was not sufficient to settle
additional Charge Requestor claims, Agent C forwards this Charge Payment Request.
B C A D
Use Case p.9.1.3.5
2
camt.106
3
pacs.009
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial
payment towards the
Creditor Agent (D) using
Agents C as an intermediary.
1
2
Agent D requests that the Debtor pays a
charge for processing the payment.
Agent D send this request to the Debtor’s
bank (Debtor Agent) via Agent C
Agent B executes the payment which
settles the Charge Payment Request
Agent A settles the Charge Payment Request by
executing a pacs.009 (with a new UETR) towards
Agent D quoting the Charge Identification reference
as in the End to end Identifier of the payment.
Agent C forwards the request
that the Debtor pays a charge for
processing the payment to the
Debtor’s bank (Debtor Agent) via
Agent B
Agent C initiates a serial
payment towards the
Creditor Agent (D) using
Agents C as an intermediary.
3
camt.106
pacs.009
camt.106
pacs.009
Agent B forwards the request
that the Debtor pays a charge for
processing the payment to the
Debtor’s bank (Debtor Agent)
Agent C executes the payment which
settles the Charge Payment Request
3a 3b 3c
3a
3b
3c
3d
3d
3e
3e
3f
3f
297
```

## H0298

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=298|PDF 298]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High-Level Financial Institution Credit Transfer (pacs.009) to settle Foreign Exchange contract between two Financial Institutions**

**Cara membaca kasus** · Sisi A membayar B dari kontrak valuta antarbank. Pisahkan konfirmasi perdagangan dari kewajiban kas. Periksa juga opsi penagihan debit yang dirujuk sumber.

```text
High-Level Financial Institution Credit Transfer (pacs.009) to settle Foreign
Exchange contract between two Financial Institutions
MT300
B
Use Case p.9.FX.1.b
MT300
1
2
pacs.009 pacs.00
9
pacs.002 C D
5 4
Payment settlements occur independently, they are
not necessarily sequential unless contract is settled
PVP.
pacs.009
pacs.002
camt.054
camt.053
camt.057
3
Agent A sends a FX
confirmation to Agent B
1
Agent B sends a FX
confirmation to Agent A
2
Agent B may optionally send a
notification to receive to Agent D.
3
Agent A sends a payment instruction to
Agent C (Debtor Agent) to execute a
payment towards Agent B for the
currency amount sold by Agent A as
part of the FX contract
4
Agent C processes the payment onto
Agent D, via the Payment Market
Infrastructure.
.
5 Agent D produces an end of day
account statement report. An optional
real time notification e.g. advice of
credit may have also been created at
the time of the credit posting
.
Agent D receives the payment and
credits the account of Agent B
6
7
6
7
E F
pacs.009
pacs.002
pacs.009
pacs.009 camt.053
See use case p.9.FX.1.s for the
agent B to agent A payment
settlement and use case p.10.1.1 as
an alternative to settle the buy
contact using a direct debit
A
298
```

## H0299

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=299|PDF 299]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High-Level Financial Institution Credit Transfer (pacs.009) to settle Foreign Exchange contract between two Financial Institutions**

**Cara membaca kasus** · Sisi B membayar A. Cek rekening tujuan berbeda dari h.298 dan cocokkan kedua kewajiban dengan kontrak valuta yang sama.

```text
High-Level Financial Institution Credit Transfer (pacs.009) to settle Foreign
Exchange contract between two Financial Institutions
MT300
B
Use Case p.9.FX.1.s
MT300
1
2
pacs.009 pacs.00
9
pacs.002 C D
5
Payment settlements occur independently, they are
not necessarily sequential unless contract is settled
PVP.
pacs.009
camt.054
camt.053
camt.057
3
Agent A sends a FX
confirmation to Agent B
1
Agent B sends a FX
confirmation to Agent A
2
Agent A may optionally send a
notification to receive to Agent F.
3
Agent B sends a payment instruction to
Agent E (Debtor Agent) to execute a
payment towards Agent A for the
currency amount brought by Agent A
as part of the FX contract
4
Agent E processes the payment onto
Agent F, via the Payment Market
Infrastructure.
.
5 Agent F produces an end of day
account statement report. An optional
real time notification e.g. advice of
credit may have also been created at
the time of the credit posting
.
Agent F receives the payment and
credits the account of Agent A
6
6
7
E F
pacs.009
pacs.002
pacs.009
camt.053
See use case p.9.FX.1.b for the
agent A to agent B payment
settlement
7
A
pacs009
pacs.00
2
4
299
```

## H0300

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=300|PDF 300]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High Level Financial Institution Credit Transfer (pacs.009) to make Securities related payment to Financial Institution arising from Security trade**

**Cara membaca kasus** · Manajer investasi membayar lembaga keuangan dalam transaksi efek. Bandingkan h.107 dengan penerima perusahaan untuk menentukan pesan dana.

```text
High Level Financial Institution Credit Transfer (pacs.009) to make Securities
related payment to Financial Institution arising from Security trade
As a pre-requisite the Debtor
(A), the investment manager
provides the Debtor Agent (B),
the custodian a copy of the
Security Trade for reporting
purposes.
pacs.009
The Initiating Party who is an investment manager (Agent A) initiates a payment from their own account with
the Debtor Agent who is a custodian to move the funds to a Financial Institution as a result of a Security
Trade.
C A
300
pacs.009
pacs.002
2
Use Case p.9.SC.1
Debtor (A), the investment
manager initiates a payment
instruction (pacs.009) to the
Debtor Agent (B), the custodian
to move funds from their
account.
camt.053
B pacs.002
5
5
2
3
Debtor Agent (B), the custodian
optionally provides a status update to
the Debtor (A), the investment
manager based upon a bilateral
agreement.
Debtor Agent (B), the custodian debits
the account of Debtor (A), the
investment manager and initiates a
credit transfer.
3
3a
ST
Creditor Agent (C) receives the credit
transfer message, credits the Creditor, and
sends a camt.053 (statement) at the end of
the business day to the Creditor. An optional
status report is sent to the previous Agent
based upon a bilateral agreement.
Investment
Manager Custodian
camt.053
camt.054
3a
4
Debtor Agent (B), the custodian provides a debit
notification (camt.054) in addition to an account
statement (camt.053) to Debtor (A), the
investment manager.
4
Security Trade
Message ST
```

## H0301

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=301|PDF 301]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High Level FI to FI payment (pacs.009) to Financial Institution Creditor for cash securities split settlement scenario**

**Cara membaca kasus** · Efek dan kas diselesaikan terpisah. Untuk penerima lembaga, cari transfer pacs.009 yang melunasi sisi kas.

```text
High Level FI to FI payment (pacs.009) to Financial Institution Creditor for cash
securities split settlement scenario
An investment manager (Agent A) instructs their custodian (Agent B) to settle a free of payment receipt of securities
at the local central securities depository (Agent E) and to pay the deal amount to the seller (Agent D) of the shares,
who is a financial institution. The custodian’s correspondent (Agent C) also services the seller’s account.
C A
MT 548
Use Case p.9.SC.2
The investment manager sends the split
cash/securities settlement instruction to the custodian.
B
pacs.002
Agent (C) optionally provides a status update to the
custodian based upon a bilateral agreement.
Agent (C) provides a debit notification to the
custodian to confirm their account has been debited
for the credit transfer.
D
Investment
Manager
Custodian
Central
Securities
Depository
E
pacs.009 MT 541
camt.054
Seller
MT 544
camt.054
camt.053
1 3
7 4
9
10
5
1
The custodian sends the securities settlement
instruction to the central securities depository.
2
The custodian debits the account of the investment
manager, the Debtor and initiates a credit transfer.
3
The central securities depository reports a matching
status on the receive free instruction to the
custodian.
6
The custodian reports the status on the
cash/securities split settlement receive instruction to
the investment manager.
7
The central securities depository sends a securities
settlement confirmation to the custodian.
8
4
5
The custodian provides a debit notification to the
investment manager to confirm their account has
been debited for the credit transfer.
The custodian confirms securities to the investment
manager.
9
10
301
```

## H0302

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=302|PDF 302]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High Level FI to FI payment (pacs.009) to Financial Institution Creditor for cash securities split settlement scenario – Custodian is CSD Participant**

**Cara membaca kasus** · Kustodian peserta CSD dapat menyelesaikan sisi efek langsung. Periksa pihak pada sisi dana sebelum menentukan jalur perbankan.

```text
High Level FI to FI payment (pacs.009) to Financial Institution Creditor for cash
securities split settlement scenario – Custodian is CSD Participant
A custodian (Agent A) who is a central securities depository participant settles a free of payment receipt of
securities at the local central securities depository (Agent B) and requests the payment of the deal amount to
the seller (Agent D) of the shares, who is a financial institution. The central securities depository’s correspondent
(Agent C) also services the seller’s account.
C A
MT 548
Use Case p.9.SC.3
The custodian sends the split
cash/securities settlement
instruction to the central
securities depository.
B
pacs.002
Agent (C) provides a debit
notification to the central
securities depository to confirm
their account has been debited
for the credit transfer.
D
Custodian
/ CSD
Participant
Central
Securities
Depository
pacs.009 MT 540
camt.054
Seller
MT 544
camt.054
camt.053
1 2
5 3
6
7
4
1
The central securities
depository debits the account
of the custodian, the Debtor
and initiates a credit transfer.
Agent (C) optionally provides
a status update to the central
securities depository based
upon a bilateral agreement.
2
The central securities
depository reports back a
matching status on the
instruction to the custodian.
5
The central securities
depository sends the split
cash/securities settlement
confirmation to the custodian.
3
The central securities
depository provides a debit
notification to the custodian to
confirm their account has been
debited for the credit transfer.
4 6
7
302
```

## H0303

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=303|PDF 303]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High Level FI to FI payment (pacs.009) to Financial Institution for securities and other transactions**

**Cara membaca kasus** · Perantara efek membayar lembaga untuk hasil transaksi. Simpan referensi transaksi efek agar penerima dapat mencocokkan kredit dengan kewajibannya.

```text
High Level FI to FI payment (pacs.009) to Financial Institution for securities and
other transactions
pacs.009
The Initiating Party who is a broker dealer (Agent I) initiates a payment from their own account with the Debtor
Agent to move the funds to a financial institution to pay for transactions (receiving proceeds of securities sales
etc.).
B I
303
pacs.009
pacs.002
1
Use Case p.9.SC.4
2a
The Debtor (I), the broker dealer
initiates a payment request
(pacs.009) to the Debtor Agent
(A) to move funds from their own
account.
camt.053
A pacs.002
3
3 1
2
Debtor Agent (A) optionally provides a
status update to the Debtor (I), the
broker dealer based upon a bilateral
agreement.
Debtor Agent (A) debits the account of
the Debtor (I), the broker dealer and
initiates a credit transfer.
2
2a
Creditor Agent (B) receives credit
transfer message, credits the Creditor,
and sends the camt.053 (statement) at
the end of the business day to the
Creditor. An optional status report is
sent to the previous Agent based upon a
bilateral agreement.
Broker
Dealer
C
```

## H0304

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=304|PDF 304]] · [[pacs.009 core#Valuta dan efek|Valuta dan efek]]

**High Level FI to FI credit transfer (pacs.009) to Financial Institution Creditor for own account transfers**

**Cara membaca kasus** · Lembaga memindahkan dana untuk rekening sendiri. Pemilik ekonomi bisa sama walaupun rekening dan bank pengelolanya berbeda.

```text
High Level FI to FI credit transfer (pacs.009) to Financial Institution Creditor for
own account transfers
pacs.009
The Initiating Party who is a broker dealer (Agent I) initiates a payment from their own account with the Debtor
Agent to move the funds to themselves (own account transfers).
B I
304
pacs.009
pacs.002
1
Use Case p.9.SC.5
2a
The Debtor (I), the broker dealer
initiates a payment request
(pacs.009) to the Debtor Agent
(A) to move funds from their own
account.
camt.053
A pacs.002
3
3 1
2
Debtor Agent (A) optionally provides a
status update to the Debtor (I), the
broker dealer based upon a bilateral
agreement.
Debtor Agent (A) debits the account of
the Debtor (I), the broker dealer and
initiates a credit transfer.
2
2a
Creditor Agent (B) receives credit transfer
message, credits the Creditor, and sends
the camt.053 (statement) at the end of
the business day to the Creditor. An
optional status report is sent to the
previous Agent based upon a bilateral
agreement
Broker
Dealer
C
Broker
Dealer
```
