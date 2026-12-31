---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 190
halaman_akhir: 255
msg_def: "pacs.008.001.08"
biz_svc: "swift.cbprplus.04"
---

# Sumber pacs.008

Kembali ke [[pacs.008]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0190

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=190|PDF 190]] · [[pacs.008#Kenali kepentingan pembayaran|Kenali kepentingan pembayaran]]

**Payment, Clearing and Settlement (pacs) messages**

```text
Payment, Clearing and Settlement (pacs)
messages
190
```

## H0191

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=191|PDF 191]] · [[pacs.008#Kenali kepentingan pembayaran|Kenali kepentingan pembayaran]]

**Payment, Clearing and Settlement - Messages index**

```text
Payments
pacs.008 - Financial Institution to Financial Institution Customer Credit Transfer
pacs.009 - Financial Institution Credit Transfer
pacs.009 (cov) - Financial Institution ‘Cover’ Credit Transfer
pacs.009 (adv) – Financial Institution ‘advice’ of Credit Transfer
Payment Rejection and Return
pacs.002 – Financial Institution To Financial Institution Payment Status Report
pacs.004 – Payment Return
Direct Debit Payments
pacs.010 - Interbank Direct Debit
pacs.010 (col) - Interbank Direct Debit Margin Collection
pacs.003 - Financial Institution to Financial Institution Customer Direct Debit
Payment, Clearing and Settlement - Messages index
191
```

## H0192

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=192|PDF 192]] · [[pacs.008#Kenali kepentingan pembayaran|Kenali kepentingan pembayaran]]

**pacs.008**

```text
pacs.008
Financial Institution to
Financial Institution
Customer Credit Transfer
192
```

## H0193

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=193|PDF 193]] · [[pacs.008#Kenali kepentingan pembayaran|Kenali kepentingan pembayaran]]

**pacs.008 FI to FI Customer Credit Transfer**

```text
pacs.008 FI to FI Customer Credit Transfer
pacs.008
Group Header
Credit Transfer
Transaction Information
Payment messages in a many-to-many payment are considered as a
single transaction.
The pacs.008 has two core sets of
nested elements:
• Group Header which contains a
set of characteristics that relates to
all individual transaction
• Credit Transfer Transaction
Information which contains
elements providing information
specific to the individual credit
transfer transaction.
193
```

## H0194

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=194|PDF 194]] · [[pacs.008#Kenali kepentingan pembayaran|Kenali kepentingan pembayaran]]

**High-Level serial message flow**

```text
High-Level serial message flow
pacs.008
pacs.008
pacs.008
pacs.002
pacs.002
pacs.002
A B C D
pacs.008
The Financial Institution To Financial Institution Customer
Credit Transfer message is sent by the Debtor Agent to
the CreditorAgent, directly or through other agents and/or
a payment clearing and settlement system.
It is used to move funds from a Debtor account to a
Creditor, whereby one or both of these Parties are non-
Financial Institutions. 194
```

## H0195

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=195|PDF 195]] · [[pacs.008#Data bersama|Data bersama]]

**Group Header**

```text
Group Header
195
```

## H0196

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=196|PDF 196]] · [[pacs.008#Data bersama|Data bersama]]

**pacs.008 FI to FI Customer Credit Transfer - Message Identification**

```text
pacs.008 FI to FI Customer Credit Transfer - Message Identification
Each ISO 20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Payment Clearing and Settlement (pacs) messages the Message Identification has no
exact equivalent in the legacy MT payment message. However, the Sender’s Reference (Field
20) could be considered a similar comparison where a pacs message contains a single
Transaction.
Group Header Message Identification
196
Min 1 – Max 1
Each transaction’s Credit Transfer Transaction Information contains a variety of nested
Payment Identification elements to capture reference related to the individual transaction such
as a UETR (Unique End-to-end Transaction Reference)
```

## H0197

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=197|PDF 197]] · [[pacs.008#Data bersama|Data bersama]]

**pacs.008 FI to FI Customer Credit Transfer – Creation DateTime**

```text
pacs.008 FI to FI Customer Credit Transfer – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
197
The pacs.008 message Creation Date captures the date and time which the message was created.
Min 1 – Max 1
```

## H0198

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=198|PDF 198]] · [[pacs.008#Data bersama|Data bersama]]

**pacs.008 FI to FI Customer Credit Transfer - Number of Transactions**

```text
pacs.008 FI to FI Customer Credit Transfer - Number of Transactions
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
198
The pacs.008 message Number of Transactions captures the number of individual transaction contained
within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
```

## H0199

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=199|PDF 199]] · [[pacs.008#Siapa melakukan setelmen|Siapa melakukan setelmen]]

**pacs.008 FI to FI Customer Credit Transfer – Settlement Information**

```text
pacs.008 FI to FI Customer Credit Transfer – Settlement Information
D
2 7
199
The Settlement Method element in the pacs.008 allows a choice of an embedded code.
COVE indicate this Customer Credit Transfer will be settlement using a covering pacs.009 (COV). The
Agents being used in the covering payment to reimburse the InstructedAgent can be provided in the
dedicated ReimbursementAgent elements. This allows the InstructedAgent to identify the debit account
on their books from the ReimbursementAgent account or look up the account related to the
reimbursement agent.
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
The pacs.008 Settlement Method element within the Group Header Settlement Information, includes one of
the embedded codes to indicate how the payment message will be settled.
Min 1 – Max 1
Group Header Settlement Information
```

## H0200

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=200|PDF 200]] · [[pacs.008#Siapa melakukan setelmen|Siapa melakukan setelmen]]

**pacs Settlement Method - explained**

```text
pacs Settlement Method - explained
D
2 7
The pacs messages introduce the Settlement Method element within the Group Header
Settlement Information. Settlement refers to the Agent whose role is to act as an
Account Servicing Institution i.e. owns the account and provides service to the customer
(Account Owner).
The Account Owner can be an Agent or another Party.
Traditionally an interbank account relationship may have been referred to as a
Nostro/Vostro relationship or an Agent’s account held on another Agent’s books/ another
Agent’s account held on my books.
Typically the commonality of this can be simplified to the Agent who provides the official
Account statement is servicing the account and therefore is the Agent responsible for
performing the settlement.
Why is it so important to understand which Agent Services the account ?
In ISO 20022, much like the legacy FIN process, each leg of a payment has a settlement component. Commonly one of these
settlement legs occurs over a Market Infrastructure, who typically owns or instructs the settlement between the two Market
Infrastructure participant Agents at a national Central Bank. In this case the Central Bank services both the Instructing Agent
and InstructedAgent accounts which is represented by CLRG in the Settlement Method of a pacs message.
In a number of business Use Cases there are examples of additional legs, which may occur prior to or after a potential Market
Infrastructure, where an Agent is responsible for the role to service an account and perform settlement of that leg.
This role is important as it determines the subsequence message behaviour.
A
Group Header Settlement Information Settlement Method
200
```

## H0201

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=201|PDF 201]] · [[pacs.008#Siapa melakukan setelmen|Siapa melakukan setelmen]]

**pacs Settlement Method – INDA versus INGA**

```text
pacs Settlement Method – INDA versus INGA
D
2 7
If we simplify a point-to-point message leg and look at when it is settled (booked using
traditional language) we can ask ourselves: is the Instructing Agent’s account held
(serviced) on the books of the Instructed Agent or is the Instructing Agent holding
(servicing) the account of the InstructedAgent.
Depending on the answer to this question, this determines the Settlement Method in a
serial payment process.
Where the INstructinG Agent services the account and is responsible for settling the
payment leg, the Settlement Method code INGA is used.
Where the INstructeD Agent services the account and is responsible for settling the
payment leg, the Settlement Method code INDA is used.
A
B
Your account with me
My account with you
OR
pacs.008 pacs.008 pacs.008
A B C D
pacs.008
INDA CLRG CLRG INGA
C
Payment transaction lifecycle
Cash Management Reporting
B
Group Header Settlement Information Settlement Method
201
```

## H0202

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=202|PDF 202]] · [[pacs.008#Mengapa respons berbeda|Mengapa respons berbeda]]

**pacs Settlement Method – relationship to message process flow**

```text
pacs Settlement Method – relationship to message process flow
D
2 7
The relationship between the settlement of a payment leg and the message process flow is an
important one. The state of settlement influences further messages in the process flow.
INGA
The pacs message sent by the Instructing Agent to the Instructed Agent has already been settled.
Instructing Agent may (for example) send
• a pacs.002 to the Previous Agent with status ACSC Accepted Settlement Complete.
• a camt.053 Customer Statement to the Instructed Agent (as Account Owner)
Instructed Agent can not Reject the pacs message received as it has already settled. The inability to process the pacs message further by the
Instructed Agent must result in a pacs.004 Payment Return (which in turn triggers a Reverse Indicator on the Account Owners statement).
Creditor Agent having performed the settlement on the Creditor’s account, camt reporting message may be used to report or notify on this credit
entry.
INDA
The pacs message sent by the Instructing Agent to the Instructed Agent has not been settled.
Instructing Agent may (for example) send
• a pacs.002 to the Previous Agent with status ACSP Accepted Settlement in Progress
Instructed Agent may
• Reject the pacs message received, using a pacs.002, as it has not been settled.
• a camt.053 Customer Statement to the Instructing Agent (as Account Owner) Although an rejected entry will not appear in the camt.053
Creditor Agent of a pacs.009 (particularly in the cover scenario) may forward the pacs.009 to the Creditor, as the Creditor will perform the settlement
(they are the Account Servicing Institution)
CLRG
The pacs message sent by the Instructing Agent to the Instructed Agent has not been settled. Settlement is performed by the Market Infrastructure.
Instructing Agent may (for example) send
• a pacs.002 to the Previous Agent with status ACSP Accepted Settlement in Progress
Instructed Agent may
• can not Reject the pacs message received as it has already settled. The inability to process the pacs message further by the Instructed
Agent must result in a pacs.004 Payment Return.
Market Infrastructure may
• Reject the pacs message received, using a pacs.002, as it has not been settled.
• a camt.053 Customer Statement to the Instructing Agent and Instructed Agent (as Account Owners)
Group Header Settlement Information Settlement Method
202
```

## H0203

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=203|PDF 203]] · [[pacs.008#Mengapa respons berbeda|Mengapa respons berbeda]]

**High-Level INGA message example**

```text
High-Level INGA message example
pacs.008
pacs.008
camt.053
A B C
INGA
Agent C is unable to process the
payment. As the payment was
already settled by the Instructing
Agent (Settlement Method INGA)
Agent C must use a pacs.004 to
instruct the return of the payment
203
Instructing
Agent: Agent A
Instructed
Agent: Agent B
Instructing
Agent: Agent B
Instructed
Agent: Agent C
Settlement Method
INGA
pacs.004
pacs.004
Return
Reason
Return
Reason
camt.053
Note: return of a payment would involve a booked entry. In this example Agent B would capture the
original booked entry and a separate reversed entry in the statement for Agent A and Agent C. Detail on
statement entry can be found in the camt.053 section.
Group Header Settlement Information Settlement Method
Settlement Method
INDA
```

## H0204

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=204|PDF 204]] · [[pacs.008#Mengapa respons berbeda|Mengapa respons berbeda]]

**High-Level INDA message example**

```text
High-Level INDA message example
pacs.008
pacs.008
camt.053
A B C
INDA
Agent D is unable to process the
payment. As the payment has not
been settled by themselves Instructed
Agent (Settlement Method INDA)
Agent D must use a pacs.002 to
instruct the return of the payment
204
Instructing
Agent: Agent A
Instructed
Agent: Agent B Instructing
Agent: Agent B
Instructed
Agent: Agent C
pacs.004
pacs.004
Return
Reason
Return
Reason
camt.053
D
pacs.008
Instructing
Agent: Agent C
Instructed
Agent: Agent D
pacs.002
Reject
Reason
Note: rejection of a payment would not involve a booking entry. In this example
Agent D would still produce a customer statement for Agent C, this rejected
payment transaction would however not appear as an entry in this statement
Group Header Settlement Information Settlement Method
204
Settlement Method
INDA
Settlement Method
INGA
Settlement Method
INDA
```

## H0205

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=205|PDF 205]] · [[pacs.008#Rekening penyelesaian|Rekening penyelesaian]]

**pacs.008 FI to FI Customer Credit Transfer – Settlement Account**

```text
pacs.008 FI to FI Customer Credit Transfer – Settlement Account
The pacs.008 message Settlement Account is a nested element as part of Settlement Information, this
element identifies information related to an account used to settle the payment instruction.
Group Header Settlement Information
205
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

## H0206

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=206|PDF 206]] · [[pacs.008#Rekening penyelesaian|Rekening penyelesaian]]

**pacs.008 FI to FI Customer Credit Transfer – Reimbursement Agents**

```text
pacs.008 FI to FI Customer Credit Transfer – Reimbursement Agents
The pacs message captures a number of Reimbursement Agents as a sub element to Settlement
Information these elements detail the Agent in the cover method who will process the pacs.009 cover.
These elements are similar in nature to the Field 53, 54 and 55 in legacy MT messages and are referred to as
The Instructing Reimbursement Agent, Instructed Reimbursement Agent and Third Reimbursement
Agent. Each of these reimbursement agents also has a dedicated account element to optionally capture their
related account details.
The Instructing Reimbursement Agent captures the Agent who will execute a covering payment (i.e. pacs.009
COV or domestic equivalent) often referred to as the currency correspondent. This optional element is
comparable with the Field 53a in the legacy FIN message.
$
Min 0 – Max 1
Min 0 – Max 1
Group Header Settlement Information
206
The Instructing Reimbursement Agent Account captured the account related to this Reimbursement Agent.
This element can be compared to the Party Identifier of the legacy Field 53.
```

## H0207

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=207|PDF 207]] · [[pacs.008#Rekening penyelesaian|Rekening penyelesaian]]

**pacs.008 FI to FI Customer Credit Transfer – Reimbursement Agents (continued)**

```text
pacs.008 FI to FI Customer Credit Transfer – Reimbursement Agents (continued)
Min 0 – Max 1
207
The Instructed Reimbursement Agent Account captured the account related to this Reimbursement Agent.
This element can be compared to the Party Identifier of the legacy Field 54.
The Instructed Reimbursement Agent captures the Agent who will receive the covering payment (i.e.,
pacs.009 cov or domestic equivalent) and credit the account of the pacs.008 FI to FI Customer Credit Transfer
Instructed Agent. This optional element is comparable with the Field 54a in the legacy FIN message. $
Min 0 – Max 1
The Third Reimbursement Agent captures an additional Agent who will receive the covering payment, where
this is not the Agent detailed in the Instructed Reimbursement Agent. This optional element is comparable with
the Field 55a in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Third Reimbursement Agent Account captured the account related to this Reimbursement Agent. This
element can be compared to the Party Identifier of the legacy Field 55.
Group Header Settlement Information
```

## H0208

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=208|PDF 208]] · [[pacs.008#Identitas berlapis|Identitas berlapis]]

**Credit Transfer Transaction Information**

```text
Credit Transfer Transaction Information
208
```

## H0209

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=209|PDF 209]] · [[pacs.008#Identitas berlapis|Identitas berlapis]]

**pacs.008 FI to FI Customer Credit Transfer - Payment Identification**

```text
pacs.008 FI to FI Customer Credit Transfer - Payment Identification
Payment
Identification
$
The pacs message Payment Identification provides a set of elements to identify the payment, of which
several are mandatory elements
Min 1 – Max 1
Credit Transfer Transaction Info’ Payment Identification
a point-to-point reference restricted in CBPR+ to 16
character and directly comparable with the Sender’s
Reference (Field 20) of the legacy MT payment message.
Instruction
Identification
Min 1 – Max 1
an end-to-end reference provided by the Debtor
which must be passed unchanged throughout the
payment and reported to the Creditor.
note: if the Debtor has not provide an end-to-
end identifier, the Debtor Agent may populate
“NOTPROVIDED” to comply the mandatory
need of this element.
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
209
```

## H0210

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=210|PDF 210]] · [[pacs.008#Identitas berlapis|Identitas berlapis]]

**pacs.008 FI to FI Customer Credit Transfer - Payment Identification (continued)**

```text
pacs.008 FI to FI Customer Credit Transfer - Payment Identification (continued)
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
210
```

## H0211

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=211|PDF 211]] · [[pacs.008#Layanan dan waktu|Layanan dan waktu]]

**pacs.008 FI to FI Customer Credit Transfer - Payment Type Information**

```text
pacs.008 FI to FI Customer Credit Transfer - Payment Type Information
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
identify a particular agreed* service level which should
be applied to the payment.
For example, code G001 can be used to identify a gpi Tracked
Customer Credit Transfer similarly to Field 111 value 001 in the
MT 103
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
211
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

## H0212

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=212|PDF 212]] · [[pacs.008#Layanan dan waktu|Layanan dan waktu]]

**pacs.008 FI to FI Customer Credit Transfer – Interbank Settlement Amount and Date**

```text
pacs.008 FI to FI Customer Credit Transfer – Interbank Settlement Amount and Date
The pacs.008 message has two key element to capture the amount of the Credit Transfer, Interbank
Settlement Amount and Interbank Settlement Date
Note: the relationship between Interbank SettlementAmount and InstructedAmount is an important
one. InstructedAmount relates to the amount Instructed to be executed from the Debtor’s account
and only need to be captured in the InstructedAmount where the Interbank SettlementAmount is not
the same currency amount.
£
$
¥
Credit Transfer Transaction Information
Interbank Settlement Date
Interbank Settlement Amount
Min 1 – Max 1 Min 1 – Max 1
212
A mandated currency amount moved between the Instructing Agent and the Instructed Agent. This
therefore is the point-to-point currency amount exchanged, comparable with the MT Field 32A
Interbank
Settlement
Amount
Interbank
Settlement
Date
A mandated date on which the Interbank Settlement should be executed between the
Instructing Agent and the Instructed Agent. This therefore is the value date comparable with
the MT Field 32A
```

## H0213

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=213|PDF 213]] · [[pacs.008#Layanan dan waktu|Layanan dan waktu]]

**pacs.008 FI to FI Customer Credit Transfer – Settlement Priority, Time Indication & Request**

```text
The pacs.008 message has three optional elements to capture the optional information related to the settlement
of the instructions.
Credit Transfer Transaction Information
213
Min 0 – Max 1
Min 0 – Max 1
The Settlement Priority provides an optional choice of embedded codes to indicate the instruction’s
settlement priority from the perspective of the InstructingAgent. This point-to-point information may be used by
the InstructedAgent to identify the priority associated with the Settlement Method and should not be confused
with the Instruction Priority.
Note: where Settlement Method of the pacs.008 is ‘COVE’ (settled via a covering pacs.009 COV)
Settlement Priority is relevant to the covering payment not the pacs.008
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
pacs.008 FI to FI Customer Credit Transfer – Settlement Priority, Time Indication & Request
```

## H0214

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=214|PDF 214]] · [[pacs.008#Angka yang tidak boleh berubah|Angka yang tidak boleh berubah]]

**pacs.008 FI to FI Customer Credit Transfer – Instructed Amount and Exchange Rate**

```text
214
pacs.008 FI to FI Customer Credit Transfer – Instructed Amount and Exchange Rate
Note: a number of Cross Element Rules exist which relate to the Instructed
Amount element. For example if the Instructed Amount is present and the
currency is different from the currency in Interbank Settlement Amount,
then Exchange Rate must be present.
The mandatory Instructed Amount captures currency and amount instructed by the Debtor, before
deduction of charges, expressed in the currency as ordered by the initiating party. This amount has
to be transported unchanged through the transaction chain.
The Exchange Rate capture the factor (rate) used to convert an amount from one currency into
another. This reflects the currency pair price at which one currency was bought with another
currency.
Min 0 – Max 1
Min 1 – Max 1
$100
£
¥ As a best practice to provide consistency and transparency the Exchange Rate used to convert the
Instructed Amount (base currency) to the Interbank Settlement Amount (quote currency) should use the
Instructed currency as the whole unit to perform the exchange.
For example if Instructed Amount currency is CAD and the Interbank Settlement currency is USD the
rate should reflected as 0.83 (CAD 1 equals USD 0.83)
Credit Transfer Transaction Information
Instructed Amount
Exchange Rate
U
214
```

## H0215

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=215|PDF 215]] · [[pacs.008#Siapa membayar biaya|Siapa membayar biaya]]

**pacs.008 FI to FI Customer Credit Transfer – Charge Bearer**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
pacs.008 FI to FI Customer Credit Transfer – Charge Bearer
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
Note: Charge Bearer code SLEV applies following rules agreed as part of a bilateral agreed Service Level
or as part of a scheme (commonly used in Instant Payment schemes) This code has no equivalent in legacy
MT messages. SLEV is removed from CBPR+ usage guideline specifications for the beginning of the
coexistence period.
Credit Transfer Transaction Info’ Charge Bearer
Min 1 – Max 1
215
```

## H0216

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=216|PDF 216]] · [[pacs.008#Siapa membayar biaya|Siapa membayar biaya]]

**pacs.008 FI to FI Customer Credit Transfer – Charge Information**

```text
pacs.008 FI to FI Customer Credit Transfer – Charge Information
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
In addition to the legacy MT message the pacs.008 Charge
Information mandate the Agent, this represent the Agent for
who the Charges are either; due (pre-paid charges) or has
taken a charge (deduct from the transaction)
CBPR+ best practice recommends the use of the
structured Agent BIC.
Note: As the Charge Information element has the capability to capture both charges deducted and charges
included i.e. pre-paid charges, the use of the Interbank Settlement Amount and Instructed Amount elements
play an important role.
Also note: If Charge Bearer DEBT is provided only one optional occurrence of pre-paid charges is allowed.
Deducted Charges are not appropriate with Charge Bearer DEBT.
As the Charges Information element is repetitive it can capture charges related to previous legs of the
payment transaction.
Credit Transfer Transaction Info’ Charge Information
Min 0 – Max * Min 1 – Max 1
216
```

## H0217

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=217|PDF 217]] · [[pacs.008#Menelusuri selisih|Menelusuri selisih]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level example involving an deduction of charges**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level example involving an deduction of
charges
2
pacs.008
3
pacs.008 pacs.008
B C D A
1
Debtor requests a payment for
USD 100 specifying the
charges should be shared
1
Debtor Agent executes the USD
100 payment charging the
Debtor as commercially agreed.
2
Agent B processes the
payment deducting their fee of
USD 10
3
4
Agent C processes the
payment deducting their fee of
USD 5
4
217
U
```

## H0218

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=218|PDF 218]] · [[pacs.008#Menelusuri selisih|Menelusuri selisih]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level example involving the pre-payment of charges**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level example involving the pre-payment
of charges
2
pacs.008
3
pacs.008 pacs.008
B C D A
1
Debtor requests a
payment for USD 100
specifying any charges
will be borne by them,
in accordance with their
banking agreement.
1
Debtor Agent executes the USD 100
payment including a previous negotiated
pre-payment of charges (USD 30). The
Debtor is debited for USD 100 plus the
Charges in accordance with their
account agreement.
2
Agent B identifies the pre-payment of
charges by the inclusion of their BIC in the
Charge Information Agent element.
Removing charge (USD 30), they forward
the payment to the next Agent. The next
Agent many request a charge.
3
Pre-payment of
charges are identified
by the instructed Agent
by the inclusion of their
BIC in the Charge
Information Agent
element of the payment
message they receive pre-payment of charge versus
bearing the cost of claimed charges,
may be various combinations
218
U
```

## H0219

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=219|PDF 219]] · [[pacs.008#Menelusuri selisih|Menelusuri selisih]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level example involving the pre-payment of multiple charges**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level example involving the pre-payment
of multiple charges
2
pacs.008
3
pacs.008 pacs.008
B C D A
1
Debtor requests a
payment for USD 100
specifying any charges
will be taken by them, in
accordance with their
banking agreement.
1
Debtor Agent executes the USD 100
payment including a previous negotiated
pre-payment of charges (USD 30). The
Debtor is debited for USD 100 plus the
Charges in accordance with their
account agreement.
2
Agent B identifies the pre-payment of
charges by the inclusion of their BIC in the
Charge Information Agent element.
Removing charge (USD 30), they forward
the payment, including USD 20 of pre-
payment of charges of the next Agent.
3
Agent C identifies the pre-payment of charges
by the inclusion of their BIC in the Charge
Information Agent element. Removing this
pre-payment of charges they forward the
payment to the Next Agent and indicate they
will bear the cost of any charge claims.
4
4
Pre-payment of
charges are identified
by the instructed Agent
by the inclusion of their
BIC in the Charge
Information Agent
element of the payment
message they receive pre-payment of charge versus
bearing the cost of claimed charges,
may be various combinations
U
219
```

## H0220

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=220|PDF 220]] · [[pacs.008#Menelusuri selisih|Menelusuri selisih]]

**pacs.008 FI to FI Customer Credit Transfer – Charge Information**

```text
pacs.008 FI to FI Customer Credit Transfer – Charge Information
ISO 20022 pacs.008 message standards document “If ChargesInformation is present, then the currency
of ChargesInformation/ChargesAmount is recommended to be the same as the currency of
InterbankSettlementAmount”
Interbank Settlement
Amount received
Interbank Settlement
Amount forwarded
Currency of Charge
Information (where a
charge occurs)
USD USD USD
USD EUR EUR
ISO 20022 does not prevent Charges from being booked in a different currency, but for
transparency the Charge should be represented within the Charge Information in the
Interbank SettlementAmount Currency.
Credit Transfer Transaction Info’ Charge Information
220
```

## H0221

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=221|PDF 221]] · [[pacs.008#Menelusuri selisih|Menelusuri selisih]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level example involving an deduction of charges**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level example involving an deduction of
charges
2
pacs.008
3
pacs.008 pacs.008
B C D A
1
Debtor requests a payment for GBP
100 to be initiated from their USD
account, specifying the charges should
be borne by the Creditor
1
Debtor Agent executes a payment for
GBP 95 (GBP 100 minus a 5 GBP charge
deducted as this is borne by the Creditor.
2
Agent B processes the payment
deducting their fee of GBP 10
3
221
```

## H0222

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=222|PDF 222]] · [[pacs.008#Riwayat dan rencana|Riwayat dan rencana]]

**pacs.008 FI to FI Customer Credit Transfer – Previous Instructing Agents**

```text
Credit Transfer Transaction Information
pacs.008 FI to FI Customer Credit Transfer – Previous Instructing Agents
222
The Previous Instructing 2 captures the second Previous Instructing Agent between the Previous Instructing
Agent 1 and the Previous Instructing Agent 3 (where present) and the Instructing Agent. This optional element
is comparable with the Field 72 second /INS/ occurrence in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Previous Instructing 2 Account captured the account related between this Agent and Previous
Instructing Agent 2 (where present) or the Instructing Agent. This optional element has not comparable field in
the legacy FIN message.
The pacs message can capture up to 3 Previous Instructing Agents, which represent an Agent who previously
only played a dynamic role in the payment between the Debtor Agent and Creditor Agent.
The Previous Instructing Agent 1 captures the first historic Agent between the Debtor Agent and the Previous
Instructing Agent 2 (where present) and the Instructing Agent. This optional element is comparable with the
Field 72 first /INS/ occurrence in the legacy FIN message.
Min 0 – Max 1
Min 0 – Max 1
The Previous Instructing 1 Account captured the account related between this Agent and Previous
Instructing Agent 2 (where present) or the Instructing Agent. This optional element has not comparable field in
the legacy FIN message
The Previous Instructing 3 captures the third Previous Instructing Agent between the Agent and the
Instructing Agent. This optional element is comparable with the Field 72 third /INS/ occurrence in the legacy FIN
message.
Min 0 – Max 1
Min 0 – Max 1
The Previous Instructing 3 Account captured the account related between this Agent and Previous
Instructing Agent 2 (where present) or the Instructing Agent. This optional element has not comparable field in
the legacy FIN message
```

## H0223

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=223|PDF 223]] · [[pacs.008#Riwayat dan rencana|Riwayat dan rencana]]

**pacs.008 FI to FI Customer Credit Transfer - Instructed and Instructing Agents**

```text
pacs.008 FI to FI Customer Credit Transfer - Instructed and Instructing Agents
pacs.008
pacs.008 Instructing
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
223
```

## H0224

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=224|PDF 224]] · [[pacs.008#Riwayat dan rencana|Riwayat dan rencana]]

**pacs.008 FI to FI Customer Credit Transfer – Previous Instructing Agents versus Intermediary Agents**

```text
pacs.008 FI to FI Customer Credit Transfer – Previous Instructing Agents versus
Intermediary Agents
B C D A E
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
section for Payment Returns) 224
```

## H0225

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=225|PDF 225]] · [[pacs.008#Riwayat dan rencana|Riwayat dan rencana]]

**pacs.008 FI to FI Customer Credit Transfer – Intermediary Agents**

```text
Credit Transfer Transaction Information
pacs.008 FI to FI Customer Credit Transfer – Intermediary Agents
225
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
Note: should all Previous Instructing Agents (1, 2 and 3) be utilised, Intermediary
Agent should not be used. A direct and cover message would be needed instead.
```

## H0226

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=226|PDF 226]] · [[pacs.008#Riwayat dan rencana|Riwayat dan rencana]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level example involving a branch with authority to instruct payment from their Headquarter (HQ) settlement account.**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level example involving a branch with
authority to instruct payment from their Headquarter (HQ) settlement account.
1 2
pacs.008
B C D A
Interbank Settlement
Amount
USD 100
Debtor Agent executes the
payment using their Headquarters
as the settlement account
1
Interbank Settlement
Amount
USD 100
Agent B processes the payment debiting the
account of Agent A Headquarters, and including
them as the Previous Instructing Agent in the
payment transaction.
2
226
Usually a serial payment is instructed through each Agent in a serial process. In some circumstances a branch of an Institution
(Agent A) may be given Debit Authority to instruct payment from their Headquarters (Agent HQ) account with its currency
correspondent (Agent B). In much the same way as if this had occurred serially, it is important that the payment instructed by
Agent B correctly reflectAgent HQ as an Agent participating in the transaction, particularly if the payment is returned.
Settlement Account Id 12345
Debtor Agent AAAAGB2LABC
Debtor Agent AAAAGB2LABC
Previous Instructing
Agent 1
AAAAGB2L
pacs.008 pacs.008
HQ
A
For transparency purpose Agent C (in
this use case) has a responsibility to
ensure the Agent associated with the
Settlement Account is captured in the
next payment leg as a Previous
Instructing Agent. This also ensures,
should a Payment Return occur, all
the Agents can be correctly reflected
in the Return Chain.
```

## H0227

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=227|PDF 227]] · [[pacs.008#Siapa sebenarnya berutang|Siapa sebenarnya berutang]]

**pacs.008 FI to FI Customer Credit Transfer – Ultimate Debtor and Ultimate Creditor**

```text
pacs.008 FI to FI Customer Credit Transfer – Ultimate Debtor and Ultimate Creditor
➢ CBPR+ premise is that an Ultimate Debtor has no financial
regulated direct account relationship with the corresponding Debtor.
➢ CBPR+ premise is that an Ultimate Creditor has no financial
regulated direct account relationship with the corresponding
Creditor.
The pacs.008 message introduces ultimate parties to the FI to FI Customer Credit Transfer message. The
Ultimate Debtor element should not be confused with an Initiating Party who may send a payment initiation
request on behalf of the Debtor. (see dedication section on Initiating Party)
Note: Ultimate Debtor and Ultimate Creditor are removed
from the pacs.009 Financial Institution Credit Transfer.
Ultimate
Party
Ultimate
Creditor
Ultimate
Debtor
Credit Transfer Transaction Information
Ultimate Creditor
Ultimate Debtor
Min 0 – Max 1
Min 0 – Max 1
227
An account is often used a term to recognise an ongoing customer relationship. Non Agent payment provider are typically not
bound by the same regulatory oversight as an Agent (Financial Institution). They would therefore be classed as a Party to a
payment, where the account relationship with their customer would classify their customer as an Ultimate (Debtor or Creditor
depending on the payment scenario)
```

## H0228

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=228|PDF 228]] · [[pacs.008#Siapa sebenarnya berutang|Siapa sebenarnya berutang]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level Use Case involving an Ultimate Debtor**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level Use Case involving an Ultimate
Debtor
1
Ultimate Debtor requests a
payment to be initiated on their
behalf to the Creditor
3
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
pacs.008
3
A corporate / buyer must pay its supplier / seller for the goods purchased. The buyer’s parent company acts on
the subsidiary’s / buyer’s behalf and initiates a payment, using its own account held with the bank.
pacs.008 pacs.008
2
2 Debtor requests a payment to
be initiated on behalf of the
Ultimate Debtor to the Creditor
1
B C D A
228 Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
```

## H0229

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=229|PDF 229]] · [[pacs.008#Siapa sebenarnya berutang|Siapa sebenarnya berutang]]

**pacs.008 FI to FI Customer Credit Transfer – High-Level Use Case involving an Ultimate Creditor**

```text
pacs.008 FI to FI Customer Credit Transfer – High-Level Use Case involving an Ultimate
Creditor
2
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
pacs.008
2
A payment is initiated to credit a boarding school for the purpose of providing pocket money to a student who
does not have a bank account. In this transaction, the boarding school acts as the Creditor, while the student is
identified as the Ultimate Creditor, as they are the ultimate beneficiary of the pocket money being provided.
pacs.008 pacs.008
1
1 Debtor initiates a payment
instruction to the Debtor Agent
B C D A
229
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
```

## H0230

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=230|PDF 230]] · [[pacs.008#Siapa sebenarnya berutang|Siapa sebenarnya berutang]]

**pacs.008 FI to FI Customer Credit Transfer – Initiating Party**

```text
pacs.008 FI to FI Customer Credit Transfer – Initiating Party
The Initiating Party of a payment is often the Debtor themselves and
therefore this optional element is not necessary. More often the Initiating
Party is a third party providing payment initiation services on behalf of the
Debtor (often referred to as a Third Party Provider) whereby the Debtor
maintains an account with the Debtor Agent but the Third Party Provider has
authority to initiate payment on behalf of the Debtor. This is distinctly
different from an Ultimate Party (such as Ultimate Debtor) who instructs the
Debtor to initiate a payment on their behalf.
In the context of a Direct Debit (pacs.003) or Request to Payment (pain.013) the Initiating Party is often the
Creditor, however the same context of a Third Party Provider can exist where the third party is responsible
for collecting funds on behalf of the Creditor.
A
Debtor Agent
Initiating Party
Debtor Third Party
Credit Transfer Transaction Info’ Initiating Party
Min 0 – Max 1 Min 1 – Max 1
230
```

## H0231

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=231|PDF 231]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer – Debtor**

```text
pacs.008 FI to FI Customer Credit Transfer – Debtor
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
Credit Transfer Transaction Info’ Debtor
231
U
```

## H0232

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=232|PDF 232]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer– Debtor Account**

```text
232
pacs.008 FI to FI Customer Credit Transfer– Debtor Account
The pacs.008 Debtor Account is used to capture the account information for which debit entry is/has been
applied to the Debtor’s account, which are also reflected in their account Statement.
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
```

## H0233

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=233|PDF 233]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer - Structured data example**

```text
pacs.008 FI to FI Customer Credit Transfer - Structured data example
ISO 20022 Debtor data element example Customer data record
example
MT – free format option
Debtor Name JOHN HECTOR
JOSEPH SMITH -
MASTERSONS
:50K:/BE3000121637141
JOHN HECTOR JOSEPH SMITH - MASTERSO
HOOGSTRAAT 6 BRUSSELS 1000 BELGIUM
PASSPORT 1111111111
Postal
Address
Department
Sub Department
Street Name HOOGSTRAAT
Building Number 6
Post Code 1000 MT – structured option with risk of potential truncation & loss of info
Town Name BRUSSELS :50F:/BE3000121637141
1/JOHN HECTOR JOSEPH SMITH - MASTER
1/SONS
2/HOOGSTRAAT 6
3/BE/BRUSSELS 1000
Country BE
Identification Private
Id
Other Id 1111111111
Scheme
Name
Code CCPT
Debtor
Account
Identification IBAN BE3000121637141
Note: The richness of ISO 20022 allows more granular data
structures compared to the legacy FIN formatting options 233
```

## H0234

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=234|PDF 234]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer – Debtor Agent and Creditor Agent**

```text
pacs.008 FI to FI Customer Credit Transfer – Debtor Agent and Creditor Agent
The Debtor Agent and Creditor Agent are static roles in the pacs.008 FI to FI Customer Credit Transfer.
These agent maintain a relationship with their customers; the Debtor and Creditor.
Note: Although the Debtor Agent, Creditor Agent, Debtor and Creditor all maintain static roles in the
pacs messages, the description of these parties change in the reporting messages (camt) where the
Debtor Agent and Creditor Agent become the Statement Account Servicer and the Debtor and Creditor
become the Statement Account Owner. This will be explored further in the camt Cash Management
Reporting section.
Credit Transfer Transaction Information
Debtor Agent
Creditor Agent
Min 1 – Max 1 Min 1 – Max 1
234
```

## H0235

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=235|PDF 235]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer– Debtor Agent Account and Creditor Agent Account**

```text
235
pacs.008 FI to FI Customer Credit Transfer– Debtor Agent Account and Creditor Agent
Account
The pacs.008 Debtor Agent Account and Creditor Agent Account are used to capture the account
information related to these Agents. The nature of this element implies there is an Agent or Agent in
between the Debtor Agent and Creditor Agent in the payment transaction.
Min 0 – Max 1
The Debtor Agent Account and Creditor Agent Account uses a variety of nested
elements to capture information related to the account.
Credit Transfer Transaction Information
Min 1 – Max 1 Identification identifies the account maintained at the Account Servicing Institution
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
Debtor Agent and Creditor Agent are a Financial Institution, therefore
the nested elements Name and Proxy are unlikely to be used.
```

## H0236

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=236|PDF 236]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer – Creditor**

```text
pacs.008 FI to FI Customer Credit Transfer – Creditor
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
Credit Transfer Transaction Info Creditor
Name
Mandatory Name (where a BIC
identifier is not provided) by
which the party is known
236
U
```

## H0237

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=237|PDF 237]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer – Creditor Account**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
237
pacs.008 FI to FI Customer Credit Transfer – Creditor Account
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
```

## H0238

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=238|PDF 238]] · [[pacs.008#Data nasabah|Data nasabah]]

**pacs.008 FI to FI Customer Credit Transfer– Debtor Agent Account and Creditor Agent Account**

```text
238
pacs.008 FI to FI Customer Credit Transfer– Debtor Agent Account and Creditor Agent
Account
The pacs.008 Debtor Agent Account and Creditor Agent Account are used to capture the account
information related to these Agents. The nature of this element implies there is an Agent or Agent in
between the Debtor Agent and Creditor Agent in the payment transaction.
Min 0 – Max 1
The Debtor Agent Account and Creditor Agent Account uses a variety of nested
elements to capture information related to the account.
Credit Transfer Transaction Information
Min 1 – Max 1 Identification identifies the account maintained at the Account Servicing Institution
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
Debtor Agent and Creditor Agent are a Financial Institution, therefore
the nested elements Name and Proxy are unlikely to be used.
```

## H0239

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=239|PDF 239]] · [[pacs.008#Tiga pembaca|Tiga pembaca]]

**pacs.008 FI to FI Customer Credit Transfer – Instruction For elements**

```text
pacs.008 FI to FI Customer Credit Transfer – Instruction For elements
The Instruction for Next Agent and Instruction for Creditor Agent elements within the pacs.008 Financial
Institution Credit Transfer optionally provides information related to the processing of the payment for these
Agents.
Credit Transfer Transaction Information
Instruction for Creditor Agent
Instruction for Next Agent
The Instruction for Creditor Agent element offers a multiplicity of up to 2 occurrences of
information. This element enables:
➢ the use of 4 embedded codes to describe the instruction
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
239
U
```

## H0240

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=240|PDF 240]] · [[pacs.008#Tiga pembaca|Tiga pembaca]]

**pacs.008 FI to FI Customer Credit Transfer – Purpose**

```text
pacs.008 FI to FI Customer Credit Transfer – Purpose
The Purpose element within the pacs.008 FI to FI Customer Credit Transfer captures the reason for the
payment transaction which may either use an external ISO Purpose code or a proprietary code.
The purpose is used to capture the nature of the payment e.g. IVPT Invoice Payment, FEES Payment of Fees
etc. and should not be confused with Regulatory Reporting codes. By definition this information is typically
defined by the Debtor.
Credit Transfer Transaction Information
Purpose
Min 0 – Max 1
The externalised Purpose code set is classified by the purpose, for example commercial, for
which the numerous codes within the classification are each described by Name and
Definition.
For example: GDSV is classified within the Commercial categorisation, with the Name
Purchase Sale of Goods and Services described as a Transaction is related to purchase and
sale of goods.
240
Category Purpose also captures a High-Level purpose, which unlike Purpose is less granular but can trigger
special processing e.g. Category Purpose code SALA ‘Salary Payment’ may trigger a reporting process
which restricts sensitive data i.e., individual salary names.
```

## H0241

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=241|PDF 241]] · [[pacs.008#Tiga pembaca|Tiga pembaca]]

**pacs.008 FI to FI Customer Credit Transfer – Regulatory Reporting**

```text
pacs.008 FI to FI Customer Credit Transfer – Regulatory Reporting
The Regulatory Reporting element within the pacs.008 FI to FI Customer Credit Transfer is nested to capture
regulatory and statutory information needed to report to the appropriate authority/s.
Min 0 – Max 10
Credit Transfer Transaction Information Regulatory Reporting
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
241
```

## H0242

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=242|PDF 242]] · [[pacs.008#Rincian pembayaran|Rincian pembayaran]]

**pacs.008 FI to FI Customer Credit Transfer – Related Remittance Information**

```text
pacs.008 FI to FI Customer Credit Transfer – Related Remittance Information
The Related Remittance Information element within the pacs.008 FI to FI Customer Credit Transfer is nested
to provide information related to the handling of remittance information. This information is typically provided by
the Debtor in the payment initiation request.
Credit Transfer Transaction Info’ Related Remittance Information
Remittance Identification
Remittance Location Details
Min 0 – Max 1
Remittance advices are typically considered as a traditional value added service provided by the Debtor Agent to the Debtor, in order to
provide Remittance Information to the Creditor. By nature this element can travel end-to-end within the pain, pacs and camt reporting
messages.
Remittance Information is a dedicated element used both within the pacs and camt reporting messages, whereby this information can
travel end-to-end using ISO 20022. Related Remittance Information and Remittance Information are mutually exclusive (can’t both be
present)
Business examples are emerging where information is externalised using a URL repository solution.
The Remittance Identification captures a unique reference assigned by the initiating party of the payment to
identify the remittance information sent separately from the payment instruction.
The Remittance Location Details uses a set of nested elements to provide information on either the location
of or the delivery of remittance information.
• Method requires a code from an embedded list to detail the method used to deliver the remittance
advise information e.g. EMAL (email)
• Electronic Address provides an electronic address for which an agent is to send the remittance
information to e.g. the email address. It may also reference a URL where remittance information may
be deposited or retrieved.
Min 0 – Max 1
Min 0 – Max 2
242
U
```

## H0243

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=243|PDF 243]] · [[pacs.008#Rincian pembayaran|Rincian pembayaran]]

**pacs.008 FI to FI Customer Credit Transfer – Remittance Information**

```text
pacs.008 FI to FI Customer Credit Transfer – Remittance Information
The optional Remittance Information element within the pacs.008 FI to FI Customer Credit Transfer is nested
to provide either Structured or Unstructured information related to payment, such as invoices.
Credit Transfer Transaction Info’ Remittance Information
Structured
Unstructured
Remittance Information enable the matching/reconciliation of an entry that the payment
is intended to settle
Min 0 – Max 1
The Unstructured sub element captures free format Remittance Information which
is restricted in CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
Min 0 – Max 1
The Structured element is nested capturing rich structured Remittance Information,
and is unlimited in its multiplicity, but must not exceed 9,000 characters of business
information (does not include the xml element identification)
The use of this nested element will be passed on to the next agent by the Swift
Transaction Manager, to ensure end-to-end transportation of this data.
Min 0 – Max *
243
Related Remittance Information and Remittance Information are
mutually exclusive (both cannot be present)
```

## H0244

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=244|PDF 244]] · [[pacs.008#Rincian pembayaran|Rincian pembayaran]]

**pacs.008 FI to FI Customer Credit Transfer – Structured Remittance Information**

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
pacs.008 FI to FI Customer Credit Transfer – Structured Remittance Information
The bilaterally/multilaterally agreed Remittance Information which is Structured must not exceed 9,000 characters of business
content (i.e. the information). This nested element is used to capture a variety of structured remittance information.
The Creditor Remittance Information is provided to
the Creditor in the Cash Management Reporting
messages’ Remittance Information component, for
example, the camt.053 Bank to Customer Statement.
Remittance Information
Structured
Credit Transfer Transaction Information
244
```

## H0245

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=245|PDF 245]] · [[pacs.008#Variasi serial|Variasi serial]]

**Index of pacs.008 Use Cases**

```text
Index of pacs.008 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution to Customer Credit Transfer
Use Case p.8.1.1 – High-Level FI to FI Customer Credit Transfer (pacs.008) settled over a Payment Market Infrastructure
Use Case p.8.1.1.a – High-Level split FI to FI Customer Credit Transfer (pacs.008) settled over a Payment Market Infrastructure
Use Case p.8.1.2 – High-Level FI to FI Customer Credit Transfer (pacs.008) Sweeps (Short position at the SecondaryAccount)
Cover Method Financial Institution to Financial Institution to Customer Credit Transfer
Use Case p.8.2.1 - High-Level FI to FI Customer Credit Transfer settled using the cover method (pacs.009 COV) over a Payment Market
Infrastructure
Use Case p.8.2.2 - High-Level FI to FI Customer Credit Transfer involved a serial leg into a cover method (pacs.009 COV)
Use Case p.8.2.3 - High-Level FI to FI Customer Credit Transfer involved a serial leg in and out of a cover method (pacs.009 COV)
Use Case p.8.2.4 - High-Level FI to FI Customer Credit Transfer involved a serial leg out of a cover method (pacs.009 COV)
Foreign Exchange Settlement
Use Case p.8.FX.1.b - FI to FI Customer Credit Transfer (pacs.008) to settle Foreign Exchange contract between Corporate and Agent
Use Case p.8.FX.1.s - FI to FI Customer Credit Transfer (pacs.008) to settle Foreign Exchange contract between Agent and Corporate
245
```

## H0246

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=246|PDF 246]] · [[pacs.008#Variasi serial|Variasi serial]]

**High-Level FI to FI Customer Credit Transfer (pacs.008) settled over a Payment Market Infrastructure**

**Cara membaca kasus** · B dan C merupakan peserta langsung infrastruktur. Konfirmasi penyelesaian dari sistem kepada B membuktikan ruas itu, belum tentu kredit terakhir di D.

```text
Agent D credits the account of the
Creditor, and may optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053).
High-Level FI to FI Customer Credit Transfer (pacs.008) settled over a Payment
Market Infrastructure
pacs.008
pacs.002
1
1
Debtor initiates a payment
instruction to the Debtor Agent.
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as
intermediaries, who are direct
participants of the Payment
Market Infrastructure.
3
Agent B processes the payment
onto Agent C, via the Payment
Market Infrastructure.
4 Payment Market Infrastructure,
settles the payment between Agent
B and Agent C as direct
participants of the Market
Infrastructure, and provides a
settlement confirmation to Agent B.
pacs.008 pacs.008 pacs.008
pacs.002 pacs.002
2
2 3 4 5
Settlement
Complete
6
5
Agent C processes the payment
onto Agent D.
6
A B C D
Market Infrastructure will either conform to HVPS+ guidelines or establish their own
usage guidelines based on the ISO 20022 standard.
Use Case p.8.1.1
246
```

## H0247

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=247|PDF 247]] · [[pacs.008#Variasi serial|Variasi serial]]

**High-Level split FI to FI Customer Credit Transfer (pacs.008) settled over a Payment Market Infrastructure**

**Cara membaca kasus** · B memecah nilai yang melampaui batas skema menjadi pembayaran lebih kecil. Setiap bagian mendapat UETR baru dan Service Level untuk pemecahan. Kaitkan ke induknya.

```text
Agent D credits the account of the
Creditor, and may optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053).
High-Level split FI to FI Customer Credit Transfer (pacs.008) settled over a
Payment Market Infrastructure
pacs.008
pacs.002
1
1
Debtor initiates a payment
instruction to the Debtor
Agent.
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as
intermediaries, who are direct
participants of the Payment
Market Infrastructure.
3aAgent B processes the payment onto
Agent C, via the Payment Market
Infrastructure. However, as the
Interbank Settlement amount exceeds a
scheme agreed threshold the payment
is split into various smaller payments,
each using a new UETR and a split
Service Level
Payment Market Infrastructure,
settles the payment between
Agent B and Agent C as direct
participants of the Market
Infrastructure, and provides a
settlement confirmation to Agent B.
pacs.008 pacs.008 pacs.008
pacs.002 pacs.002
2
2 3a 4a 5a 6a
Agent C processes the payment
onto Agent D.
A B C D
Market Infrastructure will either conform to HVPS+ guidelines or establish their own
usage guidelines based on the ISO 20022 standard.
Use Case p.8.1.1.a
247
pacs.008
pacs.002
pacs.008
pacs.008
pacs.002
3b 4b 5b 6b
3b
Agent B processes the second
payment onto Agent C, via the
Payment Market Infrastructure, using
the split Service Level and a new
UETR
4b
4a
5b
5a
6b
6a
```

## H0248

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=248|PDF 248]] · [[pacs.008#Variasi serial|Variasi serial]]

**High-Level FI to FI Customer Credit Transfer (pacs.008) initiated by an Authorised Party**

**Cara membaca kasus** · Pemegang kuasa meminta A mendebit rekening pihak lain. Status kepada pemrakarsa dan statement penerima adalah dua bukti yang berbeda.

```text
High-Level FI to FI Customer Credit Transfer (pacs.008) initiated by an
Authorised Party
248
Use Case p.8.1.2
See use case pn.1.2.1 for an Authorised Party
Payment.
As a pre-requisite the Debtor
provides Debit Authorisation to
Agent I to Initiate Payment from
their account with the Debtor
Agent (A)
pacs.008
B I
Interbank pain.001
Interbank pain.002
3a
Agent (I) initiates a payment
request (pain.001) to the Debtor
Agent (A) to move fund from the
Debtor’s account, as an
authorised party.
camt.053
Debit
Authorisatio
n
A pacs.002
DA
4
4
3
Debtor Agent (A) optionally provides a
status update to the Initiating Party
(Agent I), based upon a bilateral
agreement
Debtor Agent (A) debits the account of
Debtor and initiates a credit transfer
3
3a
DA
Creditor Agent (B) receives the credit
transfer message, credits the Creditor, and
sends a camt.053 (statement) at the end of
the business day to the Creditor. An optional
status report is sent to the previous Agent
based upon a bilateral agreement
2
2
```

## H0249

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=249|PDF 249]] · [[pacs.008#Serial bertemu cover|Serial bertemu cover]]

**High-Level FI to FI Customer Credit Transfer settled using the cover method (pacs.009 COV) over a Payment Market Infrastructure**

**Cara membaca kasus** · Instruksi langsung dan pendanaan berjalan paralel. Infrastruktur berada di jalur pendanaan. Jangan menambah transfer pelanggan kedua saat kliring terkonfirmasi.

```text
Agent C produces an end of day
account statement report. An
optional real time notification e.g.
advice of credit may have also been
created at the time of the credit
posting
Agent C receives the payment and
credits the account of Agent D
Agent B processes the payment
on Agent C, via the Payment
Market Infrastructure.
High-Level FI to FI Customer Credit Transfer settled using the cover method
(pacs.009 COV) over a Payment Market Infrastructure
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
2b
2b
In parallel the Debtor Agent (A)
initiates a covering payment to
credit the account of Agent (D)
with their correspondent (Agent
C)
3
5
6
6
4 3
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
5
A D
B C
Market Infrastructure will either conform to HVPS+ guidelines or establish their own
usage guidelines based on the ISO 20022 standard.
Use Case p.8.2.1
249
```

## H0250

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=250|PDF 250]] · [[pacs.008#Serial bertemu cover|Serial bertemu cover]]

**High-Level FI to FI Customer Credit Transfer involved a serial leg into a cover method (pacs.009 COV)**

**Cara membaca kasus** · Satu ruas serial mendahului pembentukan cover. Cari titik bank yang memilih jalur langsung dan menyiapkan pendanaan.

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
Use Case p.8.2.2
250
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

## H0251

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=251|PDF 251]] · [[pacs.008#Serial bertemu cover|Serial bertemu cover]]

**High-Level FI to FI Customer Credit Transfer involved a serial leg in and out of a cover method (pacs.009 COV)**

**Cara membaca kasus** · Ada ruas serial sebelum dan sesudah jalur cover. Identifikasi bank tempat kedua jalur bertemu dan agen terakhir yang masih harus meneruskan.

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
Use Case p.8.2.3
251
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

## H0252

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=252|PDF 252]] · [[pacs.008#Serial bertemu cover|Serial bertemu cover]]

**High-Level FI to FI Customer Credit Transfer involved a serial leg out of a cover method (pacs.009 COV)**

**Cara membaca kasus** · Sesudah cover, D meneruskan ke E. Sumber membahas kemungkinan menunggu setelmen sesuai toleransi risiko bank. Bedakan keputusan itu dari aturan skema.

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
Use Case p.8.2.4
252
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

## H0253

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=253|PDF 253]] · [[pacs.008#Mata uang terbatas|Mata uang terbatas]]

**High-Level FI to FI Customer Credit Transfer in a restricted currency. Covering funds settled in freely convertible currency (pacs.008)**

**Cara membaca kasus** · Instruksi menggunakan mata uang terbatas. A meminta konfirmasi nilai, kurs dan rincian melalui camt.110 serta camt.111 sebelum mencocokkan cover dalam mata uang lain.

```text
Debtor Agent (A) initiates a
payment using the cover method
towards the Creditor Agent (E)
by sending a direct pacs.008 to
Agent D who they have business
relationship with. The pacs.008
is in restricted currency.
High-Level FI to FI Customer Credit Transfer in a restricted currency.
Covering funds settled in freely convertible currency (pacs.008)
pacs.008
pacs.002
pacs.009 cov
1
1
Debtor initiates a payment instruction
to the Debtor Agent in a restricted
currency.
2a
3b
Agent D returns a camt.111
confirming the settlement
details, settlement amount and
exchange rate.
2b
4
6
5
pacs.002
A D
Note settlement of step 6 could
alternatively occur between Agent B
and C using a Market Infrastructure.
Use Case p.8.2.5
253
pacs.008
pacs.002 E
B
Debtor Agent (A) has a business relationship with
Agent D who act as their correspondent for the
restricted currency. As part of their agreement,
Agent A knows that Agent D expects the covering
funds in a freely convertible currency. Agent A
send a camt.110 with investigation type OTHR
asking for the freely convertible currency amount,
exchange rate and settlement details.
7
3a
C
camt.110
camt.111 2b
3a
In parallel the Agent (A) initiates a
covering payment to credit the account
of Agent (D) with their correspondent
(Agent C). The pacs.009 cov is in a
freely convertible currency.
3b
Agent D receives the payment
instruction and process the payment
on to Agent E in the restricted
currency. Alternatively they may
have chosen to await until settlement
occurred in Step 7 based upon their
risk appetite.
4
Agent E receives the payment and
credits the account of the Creditor,
and may optionally provide a
notification e.g. credit notification.
5
Agent B processes the
payment onto Agent C, using a
correspondent banking
business relationship.
6
Agent C receives the
payment and credits the
account of Agent D. Agent C
produces an end of day
account statement report. An
optional real time notification
e.g. advice of credit may
have also been created at
the time of the credit posting.
7
2a
```

## H0254

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=254|PDF 254]] · [[pacs.008#Mata uang terbatas|Mata uang terbatas]]

**High-Level FI to FI Customer Credit Transfer (pacs.008) to settle Foreign Exchange contract between Corporate and Agent**

**Cara membaca kasus** · Perusahaan dan bank bertukar konfirmasi valuta MT 300. Ikuti sisi perusahaan membayar bank lewat transfer nasabah, terpisah dari konfirmasi kontraknya.

```text
High-Level FI to FI Customer Credit Transfer (pacs.008) to settle Foreign
Exchange contract between Corporate and Agent
MT300
B
Use Case p.8.FX.1.b
MT300
1
2
pacs.008 pacs.00
8
pacs.002 A C
5 4
Payment settlements occur independently, they are
not necessarily sequential unless contract is settled
PVP.
pain.001
pain.002
camt.054
camt.053
camt.057
3
Corporate sends a FX
confirmation to Agent B
1
Agent B sends a FX
confirmation to Corporate
2
Agent B may optionally send a
notification to receive to Agent C.
3
Corporate sends a payment initiation to
Agent A (Debtor Agent) to execute a
payment towards Agent B for the
currency amount sold by the corporate
as part of the FX contract
4
Agent A processes the payment onto
Agent C, via the Payment Market
Infrastructure.
.
5 Agent C produces an end of day
account statement report. An optional
real time notification e.g. advice of
credit may have also been created at
the time of the credit posting
.
Agent C receives the payment and
credits the account of Agent B
6
7
6
7
D E
pacs.008
pacs.002
pacs.008
pain.001 camt.053
See use case p.8.FX.1.s for the
agent to corporate payment
settlement and use case p.3.2.1 as
an alternative to settle the buy
contact using a direct debit
254
```

## H0255

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=255|PDF 255]] · [[pacs.008#Mata uang terbatas|Mata uang terbatas]]

**High-Level FI to FI Customer Credit Transfer (pacs.008) to settle Foreign Exchange contract between Agent and Corporate**

**Cara membaca kasus** · Pada sisi berlawanan bank membayar perusahaan. Cocokkan dengan transaksi valuta yang sama. Tanpa mekanisme pembayaran lawan pembayaran, kedua sisi tidak harus berjalan berurutan.

```text
High-Level FI to FI Customer Credit Transfer (pacs.008) to settle Foreign
Exchange contract between Agent and Corporate
MT300
B
Use Case p.8.FX.1.s
MT300
1
2
pacs.008 pacs.00
8
pacs.002 A C
5
Payment settlements occur independently, they are
not necessarily sequential unless contract is settled
PVP.
pain.001
camt.054
camt.053
camt.057
3
Corporate sends a FX
confirmation to Agent B
1
Agent B sends a FX
confirmation to Corporate
2
Corporate may optionally send a
notification to receive to Agent E.
3
Agent B sends a payment initiation to
Agent D (Debtor Agent) to execute a
payment towards Agent E for the
currency amount brought by the
corporate as part of the FX contract
4
Agent D processes the payment onto
Agent E, via the Payment Market
Infrastructure.
.
5 Agent E produces an end of day
account statement report. An optional
real time notification e.g. advice of
credit may have also been created at
the time of the credit posting
.
Agent E receives the payment and
credits the account of the corporate
6
6
7
D E
pacs.008
pacs.002
pacs.008
pain.001
camt.053
See use case p.8.FX.1.b for the
corporate to agent payment
settlement
4
7
pain.002
255
```
