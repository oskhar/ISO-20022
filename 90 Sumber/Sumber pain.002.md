---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 112
halaman_akhir: 141
msg_def: "pain.002.001.10"
biz_svc: "swift.cbprplus.04"
---

# Sumber pain.002

Kembali ke [[pain.002]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0112

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=112|PDF 112]] · [[pain.002#Arah balik|Arah balik]]

**pain.002**

```text
pain.002
112
Interbank Customer
Payment Status Report
```

## H0113

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=113|PDF 113]] · [[pain.002#Arah balik|Arah balik]]

**pain.002 Interbank Customer Payment Status Report**

```text
pain.002 Interbank Customer Payment Status Report
pain.002
Group Header
Original Group
InformationAnd Status
Original Payment
InformationAnd Status
Transaction Information
and Status
113
The pain.002 message is composed of four building blocks:
• Group Header which contains a set of characteristics shared by all
individual transactions in the message.
• Original Group Information and Status contains the group of
transactions, to which the status report message refers to.
• Original Payment Information And Status contains information
about the original payment information, to which the status report
message refers.
• Transaction Information And Status provides information on the
original transactions to which the status report message refers.
It is used to inform the previous party in the payment chain about the
positive or negative status of an instruction. It is also used to report on
a pending instruction.
```

## H0114

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=114|PDF 114]] · [[pain.002#Arah balik|Arah balik]]

**High-Level serial message flow: Payment Status Report “Relay”**

```text
High-Level serial message flow: Payment Status Report “Relay”
Interbank pain.001
pacs.008 Interbank pain.002
pacs.002
F A B
pain.002
Interbank Customer Payment Status Report message is sent by the DebtorAgent to the previous agent in the payment chain. It is used to
provide notification of a rejected status, as required. The provision of a positive status is determined by a bilateral agreement between the
agents. There are three common use cases:
Relay: The pain.002 message is sent by the Debtor Agent to the Forwarding Agent which acts as a concentrating financial institution. It
will forward the pain.002 message to the Initiating Party.
camt.053
Debtor Agent*
1
Debtor
Noting in CGI-MP a pain.002 may also be sent by the Debtor Agent directly to the Initiating Party/Debtor which is outside of the scope of CBPR+,
however the CBPR+ interbank pain.001 message is interoperable with CGI-MP.
Creditor Creditor Agent
Forwarding
Agent
Initiating Party
pain.001
*Debtor Agent is the same as the Initiating Party who initiates the payment status report message.
**or other proprietary method for informing about the status of an instruction
pain.002**
114
```

## H0115

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=115|PDF 115]] · [[pain.002#Arah balik|Arah balik]]

**High-Level serial message flow: Payment Status Report “Relay”**

```text
High-Level serial message flow: Payment Status Report “Relay”
FINplus pain.001
pacs.008 FINplus pain.002
pacs.002
F A B
pain.002
FINplus Customer Payment Status Report message is sent by the DebtorAgent to the previous agent in the payment chain. It is used to
provide notification of a rejected status, as required. The provision of a positive status is determined by a bilateral agreement between the
agents. There are three common use cases:
Relay: The pain.002 message is sent by the Debtor Agent to the Forwarding Agent which acts as a concentrating financial institution. It
will forward the pain.002 message to the Initiating Party.
camt.053
Debtor Agent*
1
Debtor
Noting in CGI-MP a pain.002 may also be sent by the Debtor Agent directly to the Initiating Party/Debtor which is outside of the scope of CBPR+,
however the CBPR+ FINplus pain.001 message is interoperable with CGI-MP.
Creditor Creditor Agent
Forwarding
Agent
Initiating Party
pain.001
*Debtor Agent is the same as the Initiating Party who initiates the payment status report message.
**or other proprietary method for informing about the status of an instruction
pain.002**
A Payment Initiation Rulebook, available in the Standards Documentation Centre, replaces the legacy MT
Request for Transfer Service Level Agreement.
115
```

## H0116

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=116|PDF 116]] · [[pain.002#Arah balik|Arah balik]]

**High-Level serial message flow: Payment Status Report “FI Payment Initiation”**

```text
High-Level serial message flow: Payment Status Report “FI Payment Initiation”
Interbank pain.001
pacs.008
Interbank pain.002
pacs.002
B C D
pain.002
Interbank Customer Payment Status Report message is sent by the DebtorAgent to the previous agent in the payment chain. It is used to
provide notification of a rejected status, as required. The provision of a positive status is determined by a bilateral agreement between the
agents. There are three common use cases:
Financial Institution Payment Initiation (to non-FI) : The pain.002 message is sent by the Debtor Agent to the Debtor (Financial
Institution) who requested to initiate a payment from their account with the DebtorAgent to move funds to a non-Financial Institution
Creditor.
camt.053
Debtor Agent
3
Debtor Creditor Creditor Agent Initiating Party
A
pacs.008
pacs.002
116
```

## H0117

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=117|PDF 117]] · [[pain.002#Arah balik|Arah balik]]

**High-Level serial message flow: Payment Status Report “Direct Debit Initiation Relay”**

```text
High-Level serial message flow: Payment Status Report “Direct Debit Initiation Relay”
pacs.002
B A F
pain.002
Interbank Customer Direct Debit Initiation message is sent by the Initiating Party to the Forwarding Agent or the Creditor Agent. It is used to
request single or bulk collection(s) of funds from one or various debtor’s account(s) to a creditor.
Relay: Interbank pain.008 message is sent by the Initiating party (the Creditor or authorised party) to the Forwarding Agent which acts as a
concentrating financial institution. It will forward the pain.008 message to the Creditor Agent to initiate the direct debit instruction(s)..
Creditor Agent Debtor
*Noting in CGI-MP pain.008 may also be sent by the Initiating Party/Creditor directly to the Creditor Agent which is outside of the scope of CBPR+.
Creditor Forwarding
Agent
*Initiating Party may alternative represent an authorised party such as a head office
**or other proprietary method for instructing a direct debit initiation request.
pain.002
camt.053
pacs.003
Debtor Agent
Interbank pain.008
Interbank pain.002
pain.008**
Initiating Party*
117
```

## H0118

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=118|PDF 118]] · [[pain.002#Pesan baru|Pesan baru]]

**Group Header**

```text
Group Header
118
```

## H0119

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=119|PDF 119]] · [[pain.002#Pesan baru|Pesan baru]]

**pain.002 Interbank Customer Payment Status Report - Message Identification**

```text
Each ISO20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For Payment Initiation (pain) messages the Message Identification has no exact equivalent in
the legacy MT payment message. However, the Sender’s Reference (Field 20) could be
considered as a similar comparison where a pain message contains a single Transaction.
Min 1 – Max 1
Group Header Message Identification
Each transaction’s Credit Transfer Transaction Information contains a variety of nested
Payment Identification elements to capture reference related to the individual transaction
such as a UETR (Unique End-to-end Transaction Reference).
pain.002 Interbank Customer Payment Status Report - Message Identification
For a relay scenario, Forwarding Agent should respect the Message ID provided by the
Initiating Party (DebtorAgent) of the pain.002.
CGI
119
```

## H0120

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=120|PDF 120]] · [[pain.002#Pesan baru|Pesan baru]]

**pain.002 Interbank Customer Payment Status Report – Creation Date Time**

```text
The pain.001 message Creation Date Time captures the date and time the message was created.
Min 1 – Max 1
Group Header Creation Date Time
pain.002 Interbank Customer Payment Status Report – Creation Date Time
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
U
120
```

## H0121

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=121|PDF 121]] · [[pain.002#Pesan baru|Pesan baru]]

**pain.002 Interbank Customer Payment Status Report – Initiating Party**

```text
The Initiating Party in the context of interbank payment initiation report is
always the Debtor Agent which initiates the pain.002 message. Business
Identifier Code (BICAny) is mandated to identify the Initiating Party in the
pain.002 message. There are three use cases below:
1. Relay: The Debtor Agent sends the pain.002 message to the
Forwarding Agent which acts as a concentrating financial institution.
It will forward the pain.002 message to the original Initiating Party who
can be the Debtor themselves or the Authorised Party. This is
commonly known as a relay scenario.
2. Authorised Party: The Debtor Agent sends the pain.002 to the
Financial Institution (Initiating Party) which has the authority to initiate
a payment on behalf of the Debtor, e.g., multi-bank liquidity sweeps
3. Financial Institution Payment Initiation: The Debtor Agent sends
the pain.002 to the Financial Institution which is the Debtor who
initiate a payment from their account to move funds to a non-Financial
Institution Creditor
Min 1 – Max 1
121
pain.002 Interbank Customer Payment Status Report – Initiating Party
Initiating Party = Debtor Agent
Forwarding
Agent
Group Header Initiating Party
FI Debtor Authorised
Party
```

## H0122

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=122|PDF 122]] · [[pain.002#Pesan baru|Pesan baru]]

**pain.002 Interbank Customer Payment Status Report – Forwarding Agent**

```text
The Forwarding Agent is mandatory in a relay scenario whereby the receiver of the pain.002
message is not the original Debtor. In this case, the Initiating Party (the Debtor Agent) has to
provide Business Identifier Code (BIC FI) of the Forwarding Agent in the pain.002 message.
The Forwarding Agent acts as a concentrating financial institution and forwards the pain.002
message to the Debtor or the Initiating Party.
Other options to identify the Forwarding Agent
include:
• Clearing System Member ID
• LEI (Legal Entity Identifier)
Group Header Forwarding Agent
pain.002 Interbank Customer Payment Status Report – Forwarding Agent
For the use case of multi-bank liquidity sweeps, Forwarding Agent is not required.
Min 0 – Max 1
122
Financial
Institution
Identification
BICFI
Clearing
System
Member Id
Clearing
System Id
LEI
```

## H0123

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=123|PDF 123]] · [[pain.002#Mencari permintaan asal|Mencari permintaan asal]]

**Original Group Information and Status**

```text
Original Group Information and Status
123
```

## H0124

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=124|PDF 124]] · [[pain.002#Mencari permintaan asal|Mencari permintaan asal]]

**pain.002 Interbank Customer Payment Status Report – Original Group Information and Status**

```text
pain.002 Interbank Customer Payment Status Report – Original Group Information and Status
The pain.002 Customer Payment Status Report uses elements in the Original Group Information and
Status to capture the message identifier and message name of the underlying payment the Payment Status
Report relates to. The mandatory Original Message Identification contains the point-to-point reference,
and the mandatory Original Message Name Identification contains the message name of the underlying
payment being reported upon. Optionally the Original Creation Date Time can also be captured.
Original Message Identification must transport the
Message Identification of the underlying payment
(e.g., pain.001).
For a relay scenario, Forwarding Agent (F) should
respect the Message ID provided by the Initiating
Party of the pain.001 and pain.002.
Interbank pain.002
A F
For example:
Original Message Name Identification
“pain.001.001.09” confirms the Status Report is of
a pain.001 Customer Credit Transfer Initiation.
Message
Identification
abcd1234
pain.001.001.09
Original Message
Name Identification
Original Message
Identification
abcd1234
Message
Identification
xyz9875
Min 1 – Max 1
Interbank pain.001
124 Original Group Information and Status
pain.001
Message
Identification
abcd1234
pain.002
Message
Identification
xyz9875
pain.001.001.09
Original Message
Name Identification
Original Message
Identification
abcd1234
CGI
124
```

## H0125

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=125|PDF 125]] · [[pain.002#Mencari permintaan asal|Mencari permintaan asal]]

**pain.002 Interbank Customer Payment Status Report – Original Payment Information Identification**

```text
pain.002 Interbank Customer Payment Status Report – Original Payment Information
Identification
The pain.002 Customer Payment Status Report uses element Original Payment Information
Identification, located in the Original Group Information and Status. This 35 character identifier
is a point-to-point reference used to unambiguously identify the payment information group or
batch reference if the message contains multiple transactions.
Min 1 – Max 1
Original Payment Information and Status
Original Payment Information Identification
Since the interbank pain.001 and pain.002 usage guidelines are restricted to one
single transaction, this value is the same as the Original Message ID of the
Original Group Information And Status.
125
```

## H0126

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=126|PDF 126]] · [[pain.002#Mencari permintaan asal|Mencari permintaan asal]]

**pain.002 Interbank Customer Payment Status Report – Original elements**

```text
pain.002 Interbank Customer Payment Status Report – Original elements
The pain.002 Customer Payment Status Report nested Transaction Information And Status element is
used to capture information from the underlying payment that the Payment Status Report relates to.
Transaction Information and Status
Mandatory element (in addition to Original Message identification and Original
Message Name Identification described on the previous pages) include:
Original End to End Identification
Original UETR
The following element is optional:
Original Instruction Identification
These Original elements enable the Initiating Party to associate the Payment
Status with the payment they originally sent.
Min 0 – Max 1
Min 1 – Max 1
Min 1 – Max 1
126
Original Payment Information and Status
Min 1 – Max 1
Original End to End Identification
Original UETR
Original Instruction Identification
```

## H0127

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=127|PDF 127]] · [[pain.002#Hasil dan alasannya|Hasil dan alasannya]]

**pain.002 Interbank Customer Payment Status Report – Transaction Status and Status Reason Information**

```text
pain.002 Interbank Customer Payment Status Report – Transaction Status and Status Reason
Information
The pain.002 Customer Payment Status Report Transaction Status utilizes the externalized ISO Payment
Transaction Status code list to provide a status update on a pain message previously received. The
Transaction Status element is arguable the most significant/core parts of the pain.002 and optionally may
further be complimented with Status Reason Information.
Min 1 – Max 1
The nested Status Reason Information enable the optional inclusion of:
Originator – the party that issues the status. Typically, the pain.002 Initiating Party and
therefore Originator is not necessary.
Reason – which utilises an ISO external Status Reason code. For example, AC04 ‘Closed
Account Number’ would compliment a RJCT (Reject) Transaction Status.
Additional Information – a text element to provide further status reason information,
necessary where the Reason code is NARR
Min 0 – Max 1
Status Reason Information
Transaction Status
Transaction Information and Status
Note: A Reason code must be provided where the Transaction Status RJCT (Reject) code is used.
127
```

## H0128

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=128|PDF 128]] · [[pain.002#Hasil dan alasannya|Hasil dan alasannya]]

**pain.002 Interbank Customer Payment Status Report - Payment Transaction Status Code**

```text
pain.002 Interbank Customer Payment Status Report - Payment Transaction Status Code
128
Code Name ISO Definition High-Level Use Case
ACCC AcceptedSettlementCompleted Settlement on the creditor's account has been completed. Sent by Creditor Agent to confirm the settlement on the creditor’s account
ACCP AcceptedCustomerProfile Preceding check of technical validation was successful. Customer
profile check was also successful.
Sent by any Agent in the payment chain to confirm acceptance prior to
technical validation.
ACFC AcceptedFundsChecked Preceding check of technical validation and customer profile was
successful and an automatic funds check was positive.
Sent by any Agent in the payment chain to confirm the technical validation/
profile was positive and automatic funds check was positive.
ACIS AcceptedandChequeIssued Payment instruction to issue a cheque has been accepted, and the
cheque has been issued but not yet been deposited or cleared.
Sent by any Agent in the payment chain to confirm a cheque has been issued
as requested.
ACSC AcceptedSettlementCompleted Settlement has been completed. Sent by the Any Agent to confirm settlement of a payment message leg.
ACSP AcceptedSettlementInProcess All preceding checks such as technical validation and customer
profile were successful and therefore the payment initiation has been
accepted for execution.
Sent by any Agent to the to confirm the payment is accepted following
technical validations being successfully completed.
ACTC AcceptedTechnicalValidation Authentication and syntactical and semantical validation are
successful
Sent by any Agent in the payment chain to the previous Agent to confirm the
payment is accepted following technical validations being successfully
completed.
ACWC AcceptedWithChange Instruction is accepted but a change will be made, such as date or
remittance not sent.
Sent by any Agent in the payment chain to the previous Agent to confirm the
payment is accepted following amendments being made.
ACWP AcceptedWithoutPosting Payment instruction included in the credit transfer is accepted
without being posted to the creditor customer’s account.
Sent by Creditor Agent to the previous Agent to confirm the acceptance of
payment without settlement on the creditor’s account,
CPUC CashPickedUpByCreditor Cash has been picked up by the Creditor. Sent by Creditor Agent to the previous Agent to confirm that the cash
collection has been picked up by the Creditor,
PDNG Pending Payment initiation or individual transaction included in the payment
initiation is pending. Further checks and status update will be
performed.
Sent by any Agent in the payment chain to the previous Agent as an interim
status whilst other validations are performed.
RCVD Received Payment initiation has been received by the receiving agent. Sent by Any Agent to the previous Agent as confirmation that their Customer
Credit Transfer initiation request has been received by the payment engine.
RJCT Rejected Payment initiation or individual transaction included in the payment
initiation has been rejected.
Sent by Any Agent to inform the previous Agent that their Customer Credit
Transfer has been rejected.
Definitions and High-Level Use Cases
```

## H0129

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=129|PDF 129]] · [[pain.002#Hasil dan alasannya|Hasil dan alasannya]]

**Payment Transaction Status – High-Level logical process flow**

```text
Payment Transaction Status – High-Level logical process flow
The interbank pain.002 Customer
Payment Transaction Status
element facilitates updates from the
Debtor Agent to the previous Agent,
e.g., the Forwarding Agent or the
payment originator (the Debtor / the
Initiating Party) on changes to the
status of the payment. Such Status
Information messages (pain.002),
with the exception of reject code
RJCT which is mandatory in
CBPR+, are bilateral agreed, where
upon a variety of these Transaction
Statuses may be used by the
InstructedAgent at different stages
of the payment processing.
This diagram illustrates the logical order in which these codes may be used during the
processing of the Payment Initiation messages (pain) and the interbank Payment Clearing
And Settlement message (pacs) and the role of the Agents in providing these status.
pain.002
129
Transaction Information and Status
Transaction Status
Forwarding/DebtorAgent
PDNG
ACWP
ACFC
ACCP
ACWC
ACSC
ACTC
ACCC
Creditor
Agent
RCVD Any
Agent
RJCT
ACIS
CPUC
ACSP
```

## H0130

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=130|PDF 130]] · [[pain.002#Jalur status|Jalur status]]

**Index of pain.002 Use Cases**

```text
Index of pain.002 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Interbank Customer Payment Status Report – Relay
Use Case pn.2.1.1 – High-Level Payment Initiation Interbank ‘relay’ status report
Use Case pn.2.1.1.a – High-Level Payment Initiation Interbank ‘relay’ status report Multi-bank Sweep
Use Case pn.2.1.2 – High-Level Payment Initiation Interbank ‘relay’ status report involving a Payment Market Infrastructure
Use Case pn.2.1.3 – High-Level Direct Debit Initiation Interbank ‘relay’ status report involving a Payment Market Infrastructure
Interbank Customer Payment Status Report – Authorised Party
Use Case pn.2.2.1 – High-Level Payment Initiation Interbank status report for Authorised Party
Use Case pn.2.2.1.a. – High-Level Payment Initiation Interbank status report for FI-Initiated Sweep (Long position at the SecondaryAccount)
Use Case pn.2.2.1.b. – High-Level Payment Initiation Interbank status report for Authorised Party to pay themselves as the Creditor.
Interbank Customer Payment Status Report – Financial Institution
Use Case pn.2.3.1 – High-Level Payment Initiation Interbank status report for Financial Institution Payment Initiation
Interbank multiple Payment Status Reports
Use Case pn.2.4.1 – High-Level Payment Initiation Interbank ‘relay’ multiple status reports
Use Case pn.2.4.2 – High-Level Rejection of an incomplete ‘relay’ Payment
Use Case pn.2.4.3 – High-Level Direct Debit Initiation Interbank ‘relay’ multiple status reports involving a Payment Market Infrastructure
130
```

## H0131

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=131|PDF 131]] · [[pain.002#Jalur status|Jalur status]]

**High-Level Payment Initiation Interbank ‘relay’ status report (pain.002)**

**Cara membaca kasus** · Jejaki balasan A kepada F dan F kepada pemrakarsa. Setiap penerus perlu mengaitkan laporan dengan perintah yang ia terima.

```text
camt.053
High-Level Payment Initiation Interbank ‘relay’ status report (pain.002)
1
1
Initiating Party sends a
payment instruction to the
Forwarding Agent
Forwarding Agent (F) forwards
the payment instruction to the
Debtor Agent (A)
2
Debtor Agent (A) provides a
status update ACSP (accepted
settlement in progress) to the
Forwarding Agent (F), based
upon a bilateral agreement
pacs.008
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
In the interbank relay scenario, the Debtor Agent sends the pain.002 message to the Forwarding Agent which
relays the same information to the Initiating Party.
A F B
131
Interbank pain.001
Interbank pain.002
1
pain.001
pain.002
Creditor Agent (B) receives the
credit transfer message, credits the
Creditor, and sends a camt.053
(statement) at the end of the
business day
Debtor Agent (A) debits the
account of Debtor and
initiates a credit transfer by
forwarding a local credit
transfer message pacs.008
Use Case pn.2.1.1
2 3
3
4
4
3a 3b
3a
3b
```

## H0132

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=132|PDF 132]] · [[pain.002#Jalur status|Jalur status]]

**High-Level Payment Initiation Interbank ‘relay’ status report (pain.002) Multi-bank Sweep**

**Cara membaca kasus** · Untuk sweep lintas bank, simpan status pemindahan bersama acuan rekening anak dan induk. Keberhasilan relay sendiri belum membuktikan kedua saldo.

```text
camt.053
High-Level Payment Initiation Interbank ‘relay’ status report (pain.002)
Multi-bank Sweep
1
1
Initiating Party sends a payment
instruction to the Forwarding
Agent to sweep excess funds
from its subsidiary’s account to
the master account with Bank B
Forwarding Agent (F) forwards
the payment instruction to the
Debtor Agent (A)
2 Debtor Agent (A) provides a
status update ACSP (accepted
settlement in progress) to the
Forwarding Agent (F), based
upon a bilateral agreement
pacs.008
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
In the interbank relay scenario, the Debtor Agent sends the pain.002 message to the Forwarding Agent which
relays the same information to the Initiating Party.
A F B
132
Interbank pain.001
Interbank pain.002
1
pain.001
pain.002
Creditor Agent (B) receives
the credit transfer message, credits
the Creditor, and sends a
camt.053 (statement) at the end of
the business day
Debtor Agent (A) debits the
account of Debtor and
initiates a credit transfer by
forwarding a local credit
transfer message pacs.008
Use Case pn.2.1.1.a
2 3
3
4
4
3a 3b
3a
3b
```

## H0133

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=133|PDF 133]] · [[pain.002#Jalur status|Jalur status]]

**High-Level Payment Initiation Interbank ‘relay’ status report (pain.002) involving a Payment Market Infrastructure**

**Cara membaca kasus** · Ketika kliring dilibatkan, bedakan status pada sistem pasar dari status inisiasi yang disampaikan kepada pemrakarsa.

```text
High-Level Payment Initiation Interbank ‘relay’ status report (pain.002) involving
a Payment Market Infrastructure
1
pacs.008
In the interbank relay scenario, the Debtor Agent sends the pain.002 message to the Forwarding Agent which
relays the same information to the Initiating Party.
A F B
133
Interbank pain.001
Interbank pain.002
1
pain.001
pain.002
Creditor Agent (B) receives local
credit transfer message via the
Payment Market Infrastructure and
credits the Creditor
Use Case pn.2.1.2
pacs.008
Market Infrastructure will either conform to HVPS+ guidelines or establish their own
usage guidelines based on the ISO 20022 standard.
1
Initiating Party sends a
payment instruction to the
Forwarding Agent
Forwarding Agent (F) forwards
the payment instruction to the
Debtor Agent (A)
2
2
Debtor Agent (A) provides a status
update ACSP (accepted settlement
in progress) to the Forwarding
Agent (F), based upon a bilateral
agreement
Debtor Agent (A) debits the account
of Debtor and initiates a credit
transfer by forwarding a local credit
transfer message pacs.008 to a
Payment Market Infrastructure
(PMI)
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
3
3
4
4
3a 3b
3a
3b
```

## H0134

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=134|PDF 134]] · [[pain.002#Jalur status|Jalur status]]

**High-Level Direct Debit Initiation Interbank ‘relay’ status report (pain.002) involving a Payment Market Infrastructure**

**Cara membaca kasus** · Kreditur memulai penagihan. Status melalui penerus harus kembali ke pihak yang menagih, walaupun debitur yang akan kehilangan saldo.

```text
High-Level Direct Debit Initiation Interbank ‘relay’ status report (pain.002)
involving a Payment Market Infrastructure
1
In the interbank relay scenario, the Creditor Agent sends the pain.002 message to the Forwarding Agent
which relays the same information to the Initiating Party.
A B F
134
Interbank pain.008
Interbank pain.002
pain.008
pain.002
Debtor Agent (B) receives a local
direct debit message via the
Payment Market Infrastructure and
debits the account of the Debtor
Use Case pn.2.1.3
pacs.003
Market Infrastructure will establish their own usage guidelines based on the ISO
20022 standard.
1
Initiating Party sends a direct
debit instruction to the
Forwarding Agent
Forwarding Agent (F) forwards
the payment instruction to the
Creditor Agent (A)
2
2
Creditor Agent (A) provides a
status update ACSP (accepted
settlement in progress) to the
Forwarding Agent (F), based upon
a bilateral agreement
Creditor Agent (A) instructs a
direct debit transaction by
sending a local direct debit
message pacs.003 to a Payment
Market Infrastructure
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
3
3
4
4
3a 3b
3a
pacs.003
3b
```

## H0135

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=135|PDF 135]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Payment Initiation Interbank status report (pain.002) for Authorised Party**

**Cara membaca kasus** · Pihak berkuasa dapat menjadi penerima laporan inisiasi. Periksa identitas pemberi perintah dan batas kuasa untuk menerima informasi.

```text
High-Level Payment Initiation Interbank status report (pain.002) for Authorised
Party
As a pre-requisite the Debtor
provides Debit Authorisation to
Agent I to Initiate Payment from
their account with the Debtor
Agent (A)
pacs.008
In the scenario Authorised Party Initiation, the Debtor Agent sends the pain.002 message to the Financial
Institution which initiated a payment based on Debit Authorisation with the Debtor and the Debtor Agent.
B I
135
Interbank pain.001
Interbank pain.002
3a
Use Case pn.2.2.1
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
4 3
Debtor Agent (A) optionally provides a
status update to the Initiating Party
(Agent I), based upon a bilateral
agreement
Debtor Agent (A) debits the account of
Debtor and initiates a credit transfer
3 DA
2
2
3a
Creditor Agent (B) receives credit transfer
message, credits the Creditor and
optionally provided a status report to
Debtor Agent based upon a bilateral
agreement. It also sends the result of the
sweep by camt.052 (intraday sweep) and
or camt.053 (statement) to the Corporate
4
```

## H0136

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=136|PDF 136]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Payment Initiation Interbank status report (pain.002) for Authorised Party: FI-Initiated Sweep (Long position at the Secondary Account)**

**Cara membaca kasus** · Sweep dipicu oleh bank. Cek apakah pembaruan laporan posisi setelah sweep sudah diterima sebelum menjalankan perintah serupa.

```text
High-Level Payment Initiation Interbank status report (pain.002) for Authorised
Party: FI-Initiated Sweep (Long position at the Secondary Account)
Agent I receives intraday
balance report from the
Debtor Agent (A) on behalf
of their mutual customer
pacs.008
In the scenario Authorised Party Initiation, the Debtor Agent sends the pain.002 message to the Financial
Institution which initiated a liquidity sweep on behalf of a corporate customer based on the sweep contract
B I
136
Interbank pain.001
Interbank pain.002
Use Case pn.2.2.1.a
camt.052
Agent (I) initiates a sweep on
behalf of the Corporate by
sending pain.001 to the Debtor
Agent
camt.053
Sweep
Contract
A pacs.002
1
1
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
See use case p.8.1.2 for a sweeping contract with
a short position
Creditor Agent (B) receives credit transfer
message, credits the Creditor, and sends
a camt.053 (statement) at the end of the business
day to the Creditor. An optional status report is sent
to the previous Agent based upon a bilateral
agreement
2
2
3a
3a
```

## H0137

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=137|PDF 137]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Payment Initiation Interbank status report (pain.002) for Authorised Party to pay themselves as the Creditor**

**Cara membaca kasus** · Ketika pemberi instruksi juga penerima dana, laporan atas instruksi dan kabar kredit tetap berisi bukti berbeda.

```text
High-Level Payment Initiation Interbank status report (pain.002) for Authorised
Party to pay themselves as the Creditor
As a pre-requisite the Debtor
provides Debit Authorisation to
Agent I to Initiate Payment from their
account with the Debtor Agent (A)
pacs.008
In the scenario Authorised Party Initiation, the Initiating Party (Agent I) initiates a payment from the Debtor’s
account based on Debit Authorisation already in place to move money to themselves as the Creditor
B I
137
Interbank pain.001
Interbank pain.002
Use Case pn.2.2.1.b
Agent (I) initiates a payment request
(pain.001) to the Debtor Agent (A) to
move fund from the Debtor’s
account, as an authorised party, to
themselves as the Creditor
camt.053
Debit
Authorisation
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
Creditor Agent (B) receives the credit transfer
message, credits the Creditor, and sends a
camt.053 (statement) at the end of the
business day to the Creditor. An optional
status report is sent to the Debtor Agent based
upon a bilateral agreement
DA
I
2
2
3a
3a
```

## H0138

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=138|PDF 138]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Payment Initiation Interbank status report (pain.002) for Financial Institution Payment Initiation**

**Cara membaca kasus** · Lembaga yang memulai transfer mendapat status inisiasi. Jangan mengaitkannya ke semua pembayaran lembaga itu hanya dari nama pengirim.

```text
High-Level Payment Initiation Interbank status report (pain.002) for Financial
Institution Payment Initiation
pacs.008
In the scenario Financial Institution Payment Initiation, the Debtor Agent sends the pain.002 message to the
Financial Institution which initiated a payment to a non-Financial Institution Creditor using their own account
B I
138
Interbank pain.001
Interbank pain.002
2a
Use Case pn.2.3.1
1
Agent (I), the Debtor, initiates a
payment request (pain.001) to
the Debtor Agent (A) to move
funds from their own account
camt.053
A pacs.002
3
3
2
Debtor Agent (A) optionally provides a
status update to the Initiating Party
(Agent I), based upon a bilateral
agreement
Debtor Agent (A) debits the account of
Agent (I), the Debtor and initiates a
credit transfer
2 1
2a
Creditor Agent (B) receives credit transfer
message, credits the Creditor, and
optionally returns a status report to Debtor
Agent based upon a bilateral agreement.
It also sends camt.053 (statement) to the
non-FI Creditor
```

## H0139

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=139|PDF 139]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Payment Initiation Interbank ‘relay’ multiple status reports (pain.002)**

**Cara membaca kasus** · Beberapa pain.002 dapat menunjuk satu inisiasi. Simpan urutan hasil, bukan satu baris yang selalu ditimpa.

```text
High-Level Payment Initiation Interbank ‘relay’ multiple status reports (pain.002)
1
1
Initiating Party sends a
payment instruction to the
Forwarding Agent
Forwarding Agent (F) forwards
the payment instruction to the
Debtor Agent (A)
Debtor Agent (A) processes the
payment and sends to the
Creditor Agent (B)
4
4a
Debtor Agent (A) optionally
provides a status update ACTC
(accepted technical validations
are successful) to the
Forwarding Agent (F), based
upon a bilateral agreement.
3
pacs.008
4
Debtor Agent (A) optionally
provides a further status update
ACSP (accepted settlement in
progress) to the Forwarding Agent
(F), based upon a bilateral
agreement.
In the interbank relay scenario, the Forwarding Agent provides multiple Payment Status Information updates
(with different Transaction Status codes) where bilaterally agreed, throughout the payment processing lifecycle.
A F B
Use Case pn.2.4.1
139
Interbank pain.001
Interbank pain.002
pain.001
pain.002
Interbank pain.002
Forwarding Agent (F) relays a
further status update ACSP
(accepted settlement in
progress), to the Initiating Party,
based upon a bilateral
agreement.
pain.002
Forwarding Agent (F) relays the
status ACTC (accepted technical
validations are successful) to the
Initiating Party, based upon a
bilateral agreement.
3a
4b
2
3
3a
4b
4a
5
5
Creditor Agent (B) processes the
payment and sends the statement to
Creditor
2
camt.053
```

## H0140

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=140|PDF 140]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Rejection of an incomplete ‘relay’ Payment (pain.002)**

**Cara membaca kasus** · Laporan awal bisa diikuti penolakan. Tunjukkan keterangan yang menjelaskan tahap kegagalan dan cegah tampilan sukses terlalu dini.

```text
High-Level Rejection of an incomplete ‘relay’ Payment (pain.002)
1
Initiating Party sends a
payment instruction to the
Forwarding Agent
In the interbank relay scenario, the Forwarding Agent provides multiple Payment Status Information updates
(with different Transaction Status codes) where bilaterally agreed, throughout the payment processing lifecycle.
Use Case pn.2.4.2
140
Debtor Agent refund the Debtor’s
account and update the status
RJCT with the reason code to the
Forwarding Agent
+ Reject
Reason
Having received the payment the
Creditor Agent recognises the payment
cannot be completed e.g., the
Creditor’s account is closed. Agent B
rejects the payment and send pacs.002
to the Debtor Agent
+ Reject
Reason
+ Reject
Reason Where a payment is rejected, the use of
the pain.002 status RJCT (Reject) with the
ISO Status Reason Code is mandatory.
1
4a
3a
pacs.008
3
A F B
Interbank pain.001
Interbank pain.002
pain.001
pain.002
Interbank pain.002 pain.002
3b
4b
2
Forwarding Agent (F) relays
the payment to the Debtor
Agent (A)
2
Debtor Agent (A) processes the
payment and sends to the
Creditor Agent (C)
3
Debtor Agent (A) optionally
provides a status update ACSP
(accepted settlement in progress)
to the Forwarding Agent (F),
based upon a bilateral
agreement.
3a
Forwarding Agent (F) relays the status
ACSP (accepted settlement in
progress) to the Initiating Party, based
upon a bilateral agreement.
3b
pacs.002
4a
Forwarding Agent (F) relays a
further status update RJCT with
the reason code to the Initiating
Party
4b
```

## H0141

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=141|PDF 141]] · [[pain.002#Beberapa hasil|Beberapa hasil]]

**High-Level Direct Debit Initiation Interbank ‘relay’ multiple status reports (pain.002) involving a Payment Market Infrastructure**

**Cara membaca kasus** · Pada penagihan melalui infrastruktur, kelompokkan pembaruan dari bank penagih sebelum meneruskannya kepada pemrakarsa yang sesuai.

```text
High-Level Direct Debit Initiation Interbank ‘relay’ multiple status reports
(pain.002) involving a Payment Market Infrastructure
1
In the interbank relay scenario, the Creditor Agent sends multiple status reports to the Forwarding Agent
which relays the same information to the Initiating Party.
A B F
141
Interbank pain.008
Interbank pain.002
pain.008
pain.002
Having received the direct debit, PMI
recognises the transaction cannot be
completed, e.g., insufficient funds in
the debtor’s account and sends back
pacs.002 Reject
Use Case pn.2.4.3
pacs.003
1
Initiating Party sends a direct
debit instruction to the
Forwarding Agent
Forwarding Agent (F) forwards
the payment instruction to the
Creditor Agent (A)
2
Creditor Agent (A) provides a
status update ACSP (accepted
settlement in progress) to the
Forwarding Agent (F), based upon
a bilateral agreement
Creditor Agent (A) instructs a direct
debit transaction by sending a local
direct debit message pacs.003 to a
Payment Market Infrastructure
(PMI)
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
3
3
3a 3b
3a
pacs.003
pain.002
4b Interbank pain.002
4a
pacs.002
pacs.002
2
Where a direct debit is rejected/
returned, the use of the pain.002
status RJCT (Reject) with the ISO
Status Reason Code is mandatory.
+ Reject
Reason
Forwarding Agent (F) relays a
further status update RJCT with the
reason code to the Initiating Party
Creditor Agent update the status
RJCT with the reason code to the
Forwarding Agent
4
3b
4a
pacs.002
+ Reject
Reason
+ Reject
Reason
```
