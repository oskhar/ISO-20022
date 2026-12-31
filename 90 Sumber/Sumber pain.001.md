---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 41
halaman_akhir: 111
msg_def: "pain.001.001.09"
biz_svc: "swift.cbprplus.04"
---

# Sumber pain.001

Kembali ke [[pain.001]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0041

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=41|PDF 41]] · [[pain.001#Dari perintah ke pelaksanaan|Dari perintah ke pelaksanaan]]

**Payment Initiation - Messages index**

```text
pain.001 - Interbank Customer Credit Transfer initiation
pain.002 – Interbank Customer Payment Status Report
pain.008 – Customer Direct Debit Initiation
Payment Initiation - Messages index
41
```

## H0042

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=42|PDF 42]] · [[pain.001#Dari perintah ke pelaksanaan|Dari perintah ke pelaksanaan]]

**pain.001**

```text
pain.001
Interbank Customer
Credit Transfer Initiation
42
```

## H0043

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=43|PDF 43]] · [[pain.001#Dari perintah ke pelaksanaan|Dari perintah ke pelaksanaan]]

**High-Level pain.001 comparison with legacy MT 101**

```text
43
High-Level pain.001 comparison with legacy MT 101
MT ISO
Group Header
➢ Message Identification
➢ Initiating Party – where different from Debtor
➢ Forwarding Agent
Payment Information
➢ Payment Information Identification
➢ Requested Execution Date
➢ Debtor
➢ Debtor Agent
Credit Transfer Transaction Information
➢ Payment Identification
➢ Amount
➢ Charge Bearer
➢ Creditor Agent
➢ Creditor
Sequence A – General Information:
➢ Sender’s Reference (Field 20)
➢ Instructing Party (Field 50 C or L)
Message Sender in a ‘relay’ scenario
Sequence A – General Information:
➢ Customer Specified Reference (Field 21R)
➢ Requested Execution Date (Field 30)
➢ Ordering Customer (Field 50 F, G or H)*
➢ Account Servicing Institution (Field 52 A or C)*
Sequence B – Transaction Details:
➢ Transaction Reference (Field 21)
➢ Currency/Transaction Amount (Field 32B)
➢ Details of Charges (Field 71A)
➢ Account With Institution (Field 57 A, C or D)
➢ Beneficiary (Field 59 no letter,A or F)
ISO 20022 message element MT Field Name & (Tag option)
*or in Sequence B – Transaction Detail
```

## H0044

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=44|PDF 44]] · [[pain.001#Dari perintah ke pelaksanaan|Dari perintah ke pelaksanaan]]

**pain.001 Interbank Customer Credit Transfer Initiation**

```text
pain.001 Interbank Customer Credit Transfer Initiation
pain.001
Group Header
Payment
Information
Credit Transfer
Transaction
Information Payment messages in a many-to-many payment are
considered as a single transaction.
The pain.001 message is composed of three blocks:
• Group Header contains a set of characteristics that relates
to all individual transaction.
• Payment Information contains a set of characteristics that
relates to the debit side of the transaction, such as Debtor
and Debtor Agent.
• Credit Transfer Transaction Information contains, among
others, elements related to the credit side of the transaction,
such as Creditor and Creditor Agent.
44
```

## H0045

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=45|PDF 45]] · [[pain.001#Tiga jalur|Tiga jalur]]

**High-Level serial message flow: Payment Initiation “Relay”**

```text
High-Level serial message flow: Payment Initiation “Relay”
FINplus pain.001
pacs.008 FINplus pain.002
pacs.002
F
A
B
pain.001
FINplus Customer Credit Transfer Initiation message is sent by the Initiating Party to the Forwarding Agent or the Debtor Agent. It is used to
request movement of funds from the debtor account to a creditor. There are three common use cases:
Relay: The pain.001 message is sent by the Initiating party (the Debtor or authorised party) to the Forwarding Agent which acts as a
concentrating financial institution. It will forward the pain.001 message to the DebtorAgent
camt.053
Debtor Agent
1
Debtor
Noting in CGI–MP a pain.001 may also be sent by the Initiating Party/Debtor directly to the Debtor Agent which is outside of the scope of CBPR+,
however the CBPR+ FINplus pain.001 message is interoperable with CGI-MP.
Creditor Creditor Agent
Forwarding
Agent
Initiating Party*
pain.001**
*Initiating Party may alternative represent an authorised party such as a head office
**or other proprietary method for instructing a payment initiation request.
pain.002
A Payment Initiation Rulebook, available in the Standards Documentation Centre, replaces the legacy MT
Request for Transfer Service Level Agreement.
45
```

## H0046

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=46|PDF 46]] · [[pain.001#Tiga jalur|Tiga jalur]]

**High-Level serial message flow: Payment Initiation “Authorised Party Initiation”**

```text
High-Level serial message flow: Payment Initiation “Authorised Party Initiation”
FINplus pain.001
pacs.008 FINplus pain.002
pacs.002
I A B
pain.001
FINplus Customer Credit Transfer Initiation message is sent by the Initiating Party to the Forwarding Agent or the Debtor Agent. It is used to
request movement of funds from the debtor account to a creditor. There are three common use cases:
Authorised Party Initiation: The pain.001 message is sent by the Financial Institution as an Initiating Party to the DebtorAgent to
initiate a payment on behalf of the Debtor who is the account holder. For example, a FI Initiates; a liquidity sweep on behalf of a
corporate customer or payment from the Debtor account based on Tri-party agreement (agreement from the Debtor with the Debtor
Agent to provide authority that the Initiating Party is authorised to execute payments from their account)
camt.053
Debtor Agent
Initiating
Party
2
Debtor
Noting in CGI-MP a pain.001 may also be sent by the Initiating Party/Debtor directly to the Debtor Agent which is outside of the scope of CBPR+,
however the CBPR+ FINplus pain.001 message is interoperable with CGI-MP.
Creditor Creditor Agent
This use case may not apply to all Financial Institution, depending on the products and service
provided by that Financial Institution to their customer
46
```

## H0047

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=47|PDF 47]] · [[pain.001#Tiga jalur|Tiga jalur]]

**High-Level serial message flow: Payment Initiation “FI Payment Initiation”**

```text
High-Level serial message flow: Payment Initiation “FI Payment Initiation”
Interbank pain.001
pacs.008
Interbank pain.002
pacs.002
A B C
pain.001
Interbank Customer Credit Transfer Initiation message is sent by the Initiating Party to the Forwarding Agent or the Debtor Agent. It is used to
request movement of funds from the debtor account to a creditor. There are three common use cases:
Financial Institution Payment Initiation (to non-FI) : The pain.001 message is sent by the Financial Institution as both the Debtor
and Initiating Party to initiate a payment from their account with the Debtor Agent to move funds to a non-Financial Institution Creditor
camt.053
3
Debtor Creditor Creditor Agent Initiating Party
I
pacs.008
pacs.002
Debtor Agent
47
```

## H0048

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=48|PDF 48]] · [[pain.001#Tiga jalur|Tiga jalur]]

**pain.001 Interbank Customer Credit Transfer Initiation – Core Party Descriptions**

```text
48
pain.001 Interbank Customer Credit Transfer Initiation – Core Party Descriptions
Forwarding Agent - “Financial institution that receives the instruction from the initiating party and forwards it to the next
agent in the payment chain for execution”. Applicable for pain.001 use case 1 only
Debtor Agent - “Financial institution servicing an account
for the debtor.”
Initiating Party – “Party that initiates the payment.” which
may be the Debtor or a Party acting on behalf of the
Debtor e.g., the Agent initiating a liquidity sweep service
Debtor - “Party that owes an amount of money to the
(ultimate) creditor.”
Creditor Agent - “Financial institution servicing an account
for the creditor.”
Creditor - “Party to which an amount of money is due.”
The following descriptions are defined in the ISO 20022 Standard for core parties participating in an Interbank Customer Credit Transfer Initiation relationship.
Noting with the exception of the Forwarding Agent (which is only present in the ‘Relay’ use case) all of these Parties are applicable to each of the use
case described in the high-level pain.001 Interbank Customer Credit Transfer Initiation serial message flow.
```

## H0049

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=49|PDF 49]] · [[pain.001#Identitas kiriman|Identitas kiriman]]

**Group Header**

```text
Group Header
49
```

## H0050

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=50|PDF 50]] · [[pain.001#Identitas kiriman|Identitas kiriman]]

**pain.001 Interbank Customer Credit Transfer Initiation – Message Identification**

```text
Each ISO20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For the Payment Initiation (pain) messages the Message Identification has no exact equivalent
in the legacy MT payment message. However, the Sender’s Reference (Field 20) could be
considered as a similar comparison where a pain message contains a single Transaction.
For a relay scenario, Forwarding Agent should respect the Message ID provided
by the Initiating Party (Debtor or authorized third party) of the pain.001.
Min 1 – Max 1
Group Header Message Identification
pain.001 Interbank Customer Credit Transfer Initiation – Message Identification
Each transaction’s Credit Transfer Transaction Information contains a variety of nested
Payment Identification elements to capture reference related to the individual transaction
such as a UETR (Unique End-to-end Transaction Reference).
CGI
50
```

## H0051

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=51|PDF 51]] · [[pain.001#Identitas kiriman|Identitas kiriman]]

**pain.001 Interbank Customer Credit Transfer Initiation – Creation Date Time**

```text
The pain.001 message Creation Date Time captures the date and time which the message was created.
pain.001 Interbank Customer Credit Transfer Initiation – Creation Date Time
Min 1 – Max 1
Group Header Creation Date Time
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
U
51
```

## H0052

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=52|PDF 52]] · [[pain.001#Identitas kiriman|Identitas kiriman]]

**pain.001 Interbank Customer Credit Transfer Initiation – Authorisation**

```text
pain.001 Interbank Customer Credit Transfer Initiation – Authorisation
Min 0 – Max 2
Group Header Authorisation
For single transactions in the CBPR+ usage guidelines, the most applicable code will be ILEV for
Instruction Level Authorisation. The use of Authorisation is only allowed when bilaterally agreed.
The pain.001 message Authorisation allows the Initiating Party to specify if a file requires either File Level
or Transaction Level approval by additional security provisions, such as digital signature or user key. The
Authorisation uses an embedded code set or free text form. It has no exact equivalent in the legacy MT
payment message, however, the Authorisation (Field 25) could be considered as a similar comparison.
Code Description Description
ILEV Instruction Level Authorisation File requires all customer transactions to be authorised or approved.
FDET File Level Authorisation Details Additional file level approval, with the ability to view both the payment information block
and supporting transaction detail.
FSUM File Level Authorisation Summary Additional file level approval, with the ability to view only the payment information block.
AUTH Pre Authorised File File has been pre-authorised or approved within the originating customer environment
and no further approval is required.
52
```

## H0053

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=53|PDF 53]] · [[pain.001#Identitas kiriman|Identitas kiriman]]

**pain.001 Interbank Customer Credit Transfer Initiation – Number of Transactions**

```text
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
53
The pain.001 message Number of Transactions captures the number of individual transaction
contained within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
pain.001 Interbank Customer Credit Transfer Initiation – Number of Transactions
```

## H0054

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=54|PDF 54]] · [[pain.001#Pengirim perintah|Pengirim perintah]]

**pain.001 Interbank Customer Credit Transfer Initiation – Initiating Party**

```text
The Initiating Party can either be the Debtor or an Authorised Party who initiates
payment transactions on behalf of the Debtor. The Initiating Party can be, for
example, the Head Office which has the authority to debit the account of its
subsidiary. In the centralization model, the Initiating Party can also be a payment
factory or shared service center or third-party agent, which has authority to send the
message on behalf of the Debtor.
There are three common use cases in the context of interbank pain.001 message:
1. Relay: The Initiating Party, which is either the Debtor themselves or authorised
party, sends the pain.001 message to the Forwarding Agent which acts as a
concentrating financial institution. It will forward the pain.001 message to the
Debtor Agent. This is commonly known as a relay scenario. Whereby the
Forwarding Agent is performing a technical role in the payment transaction, they
would not be represented in the payment, clearing and settlement message.
2. Authorised Party: The Initiating Party is the Financial Institution which has the
authority to send the pain.001 message on behalf of the Debtor, e.g., multi-bank
liquidity sweeps.
3. Financial Institution Payment Initiation: The Initiating Party is the Financial
Institution which is the Debtor who initiate a payment from their account to move
funds to a non-Financial Institution Creditor
Min 1 – Max 1
54
pain.001 Interbank Customer Credit Transfer Initiation – Initiating Party
For the second and the
third use case, BIC of the
Initiating Party is required.
Group Header Initiating Party
Forwarding Agent / FI
Initiating Party
Debtor Authorised Party
```

## H0055

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=55|PDF 55]] · [[pain.001#Pengirim perintah|Pengirim perintah]]

**pain.001 Interbank Customer Credit Transfer Initiation – Initiating Party**

```text
The Initiating Party can either be the Debtor or an authorised party,
such as Financial Institution, in the context of interbank pain.001.
Sub elements describe the Initiating Party in greater detail.
Name
Mandatory Name
where Postal
Address is provided.
Identification
Nested element capturing the
various types of identifiers, e.g.,
BIC, LEI etc. BIC is mandatory
for an Authorised Party initiation
and FI payment initiation.
Country of
Residence
Optional element to
capture the Initiating
Party’s ISO country code
of residence
Postal
Address
Nested element capturing
structured or hybrid Postal
Address including at least Town
Name and Country if used.
55
Initiating
Party
pain.001 Interbank Customer Credit Transfer Initiation – Initiating Party
Contact
Details
Optional contact details
Group Header Initiating Party
```

## H0056

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=56|PDF 56]] · [[pain.001#Pengirim perintah|Pengirim perintah]]

**pain.001 Interbank Customer Credit Transfer Initiation – Forwarding Agent**

```text
The Forwarding Agent is mandatory in a relay scenario whereby the Initiating Party (the
Debtor or authorised third party) has to provide Business Identifier Code (BIC FI) of the
Forwarding Agent in the original pain.001 message. The Forwarding Agent acts as a
concentrating financial institution and forwards the pain.001 message to the Debtor Agent for
execution.
Other options to identify the Forwarding Agent
include:
• Clearing System Member ID
• LEI (Legal Entity Identifier)
Group Header Forwarding Agent
pain.001 Interbank Customer Credit Transfer Initiation – Forwarding Agent
For the use cases of Authorised Party initiation and FI payment initiation, Forwarding
Agent is not required.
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
Various sub-
element
Min 0 – Max 1
56
```

## H0057

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=57|PDF 57]] · [[pain.001#Bentuk alamat|Bentuk alamat]]

**Payment Information**

```text
Payment Information
57
```

## H0058

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=58|PDF 58]] · [[pain.001#Bentuk alamat|Bentuk alamat]]

**Postal Address – Structured versus Hybrid**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
58
Postal Address – Structured versus Hybrid
The CBPR+ pain.001 Interbank Usage Guideline aligns to the Usage Guideline of CGI-MP, to remain interoperable. It
is important to recognise that the CGI Postal Address allows the Postal Address information to be captured as
structured or hybrid (structured and address line) data, of which the Country Code and Town Name within the Postal
Address is mandatory.
As a payment initiation could instruct various types of Payment Methods settled across various Clearing Methods, it
should also be recognized that the Usage Guideline specification of those instructions need to be adhered to, which
may need some enrichment or repair of the data from the payment initiation message.
Postal Address is a good example of such data enrichment or repair, where many domestic payment methods
exclusively support unstructured postal addresses. Likewise, CBPR+ and HVPS+ payments consider structured and
hybrid postal addresses to be mutually exclusive. i.e., only one format may be used.
Structured
Structured
CGI-MP payment Initiation/
CBPR+ payment initiation interbank
CBPR+ payments
HVPS+ payments
Many domestic proprietary
payments
Unstructured
pain.001
U
Hybrid
Hybrid
```

## H0059

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=59|PDF 59]] · [[pain.001#Apa dan kapan|Apa dan kapan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Payment Information Identification**

```text
pain.001 Interbank Customer Credit Transfer Initiation – Payment Information Identification
This 35 character identifier is a point-to-point reference used to unambiguously
identify the payment information group within the message. It is also known as a
batch reference number if the message contains multiple transactions.
Payment Information Payment Information Identification
For single transactions in the CBPR+ usage guidelines, the value in Payment Information
Identification is the same as the Message Identification of the Group Header.
Min 1 – Max 1
The Interbank Customer Credit Transfer Initiation Payment Information Identification provides a
mandatory element to identify the payment initiation.
59
```

## H0060

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=60|PDF 60]] · [[pain.001#Apa dan kapan|Apa dan kapan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Payment Method**

```text
pain.001 Interbank Customer Credit Transfer Initiation – Payment Method
The pain.001 message Payment Method specifies the means of payment that will be used to move the
amount of money. One of the following payment method codes must be used:
Code Name Definition
CHK Cheque Written order to a bank to pay a certain amount of
money from one person to another person.
TRF Credit Transfer Transfer of an amount of money in the books of the
account servicer.
Min 1 – Max 1
Payment Information Payment Method
60
```

## H0061

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=61|PDF 61]] · [[pain.001#Apa dan kapan|Apa dan kapan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Payment Type Information**

```text
A nested element which may either use an external ISO Service Level
code or a proprietary code. It is used to identify a particular agreed
service level which should be applied to the payment. Where a
service level is not agreed, it may be ignored.
Payment
Type
Information
The pain message Payment Type Information provides a set of optional elements where the payment type
can be described.
A nested element which may either use an external ISO
Local Instrument code or a proprietary code. It can be
used in combination with Service Level to identify the
type of local instrument. For example, INST – Instant
Credit Transfer for SEPA Service Level.
A nested element which may either use an external ISO Category Purpose code or
a proprietary code. It is used to identify the category of payment. For example, DIVI
is the payment of dividends.
i
Instruction
Priority
Service
Level
Local
Instrument
Category
Purpose
pain.001 Interbank Customer Credit Transfer Initiation – Payment Type Information
Min 0 – Max 1
Payment Information Payment Type Information
Min 0 – Max 3
Min 0 – Max 1
Note: the ISO instrument codes are registered by
specific community group (captured in the code list)
Min 0 – Max 1
A choice of
imbedded codes
representing the
urgency
considered by the
instructing party.
This point-to-point
information may
be used by the
instructed party to
differentiate the
processing
priority.
Min 0 – Max 1
Payment Type Information at Payment Information Level and Transaction Level is mutually
exclusive. It should be used at the Transaction Level unless bilaterally determined.
61
```

## H0062

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=62|PDF 62]] · [[pain.001#Apa dan kapan|Apa dan kapan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Requested Execution Date**

```text
pain.001 Interbank Customer Credit Transfer Initiation – Requested Execution Date
Payment Information Requested Execution Date
Min 1 – Max 1
The pain.001 message mandatory Requested Execution Date element, captures the date and time at
which the initiating party requests the clearing agent to process the payment.
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
U
62
```

## H0063

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=63|PDF 63]] · [[pain.001#Apa dan kapan|Apa dan kapan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Pooling Adjustment Date**

```text
It is defined by ISO Date expressed in the YYYY-MM-DD format
10
pain.001 Interbank Customer Credit Transfer Initiation – Pooling Adjustment Date
Payment Information Pooling Adjustment Date
Min 0 – Max 1
The pain.001 message optional Pooling Adjustment Date element, is used for the correction of the value
date of a cash pool movement that has been posted with a different value date.
This element is not widely used in the payment industry. For
the use case of interbank, it is even less likely to be utilized.
63
```

## H0064

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=64|PDF 64]] · [[pain.001#Empat objek yang mudah tertukar|Empat objek yang mudah tertukar]]

**pain.001 Interbank Customer Credit Transfer Initiation – Debtor**

```text
The ISO 20022 pain messages describes the party whose account
is debited for a transaction as the Debtor.
The Debtor sub elements describe the Debtor in greater detail.
pain.001 Interbank Customer Credit Transfer Initiation – Debtor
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
address details.
Payment Information Debtor
Min 1 – Max 1
In order to process the pain.001 interbank into a CBPR+ payment, CBPR+
requires either structured or hybrid postal address.
Take me to an explanation of CGI Postal Address
U
64
```

## H0065

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=65|PDF 65]] · [[pain.001#Empat objek yang mudah tertukar|Empat objek yang mudah tertukar]]

**The pain.001 Debtor Account is used to capture the account information for which debit entry will be pain.001 Interbank Customer Credit Transfer Initiation – Debtor Account**

```text
65
The pain.001 Debtor Account is used to capture the account information for which debit entry will be
made as a result of the transaction, which will be also reflected in their account Statement.
Min 1 – Max 1
The Debtor Account uses a variety of nested elements to capture information related to
the account.
Min 1 – Max 1 Identification identifies the account maintained at the Debtor Agent (Account Servicing
Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account, recommended.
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
pain.001 Interbank Customer Credit Transfer Initiation – Debtor Account
Indication of Currency of the Debtor Account is recommended in case of multi-currency
accounts whereby a single account number is allocated to the Debtor Account.
Payment Information Debtor Account
CGI
65
```

## H0066

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=66|PDF 66]] · [[pain.001#Empat objek yang mudah tertukar|Empat objek yang mudah tertukar]]

**pain.001 Interbank Customer Credit Transfer Initiation – Debtor Agent**

```text
The Debtor Agent is a static role in the pain.001 Customer Credit Transfer Initiation. This agent maintains a
relationship with their customers, the Debtor.
Note: Although the Debtor Agent, Creditor Agent, Debtor and Creditor all maintain static roles in the
pain messages, the description of these parties change in the reporting messages (camt) where the
Debtor Agent and Creditor Agent become the Statement Account Servicer and the Debtor and Creditor
become the Statement Account Owner. This will be explored further in the camt Cash Management
Reporting section.
Min 1 – Max 1
66
pain.001 Interbank Customer Credit Transfer Initiation – Debtor Agent
For Agent Identification, BIC is preferred, alternatively Clearing Member
ID together with Name and Address may be provided.
Payment Information Debtor Agent
```

## H0067

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=67|PDF 67]] · [[pain.001#Empat objek yang mudah tertukar|Empat objek yang mudah tertukar]]

**pain.001 Interbank Customer Credit Transfer Initiation – Debtor Agent Account**

```text
67
pain.001 Interbank Customer Credit Transfer Initiation – Debtor Agent Account
The pain.001 Debtor Agent Account is used to capture the account information related to the Debtor
Agent.
Min 0 – Max 1
The Debtor Agent Account uses a variety of nested elements to capture information
related to the account.
Min 1 – Max 1 Identification identifies the account maintained at the Account Servicing Institution
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Account Servicing Institution
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element is
used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Debtor Agent and Creditor Agent are Financial Institutions, therefore
the nested elements Name and Proxy are unlikely to be used.
Payment Information Debtor Agent Account
```

## H0068

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=68|PDF 68]] · [[pain.001#Empat objek yang mudah tertukar|Empat objek yang mudah tertukar]]

**pain.001 Interbank Customer Credit Transfer Initiation – Instruction For Debtor Agent**

```text
The Instruction for Debtor Agent element within the pain.001 message optionally provides information
related to the processing of the payment.
The Instruction for Debtor Agent element offers a maximum of 140 characters to
further information related to the processing of the payment instruction, that may need to
be acted upon by the Debtor Agent, depending on bilateral agreement.
pain.001 Interbank Customer Credit Transfer Initiation – Instruction For Debtor Agent
Min 0 – Max 1
68
Payment Information Instruction For Debtor Agent
```

## H0069

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=69|PDF 69]] · [[pain.001#Pemilik kewajiban dan biaya|Pemilik kewajiban dan biaya]]

**Ultimate Debtor**

```text
The pain.001 message introduces Ultimate Debtor and Ultimate Creditor.
The Ultimate Debtor element should not be confused with an Initiating
Party who may send a payment initiation request on behalf of the Debtor,
for example, Payment Factory.
CBPR+ premise is that an Ultimate Debtor has no financial regulated direct
account relationship with the corresponding Debtor. Likewise, an Ultimate
Creditor has no financial regulated account relationship with the
corresponding Creditor.
Ultimate
Party
Ultimate
Creditor
Ultimate
Debtor
pain.001 Interbank Customer Credit Transfer Initiation – Ultimate Debtor
The Ultimate Debtor and Ultimate Creditor can be identified by a combination of Name and structured or
hybrid address or Organisation ID (e.g., BIC, LEI), Private ID and Country Of Residence.
Min 0 – Max 1
Ultimate Debtor exists at the Payment Information Level and Transaction Level. Since CBPR+ interbank pain.001 is
restricted to single transaction, Ultimate Debtor should be used at the Transaction Level unless bilaterally determined.
Country of Residence (where the party physically lives) should be used only if different from PostalAddress/Country
(country linked to the owner of the account used for contact purposes).
Min 0 – Max 1
69
Payment Information Ultimate Debtor
U
```

## H0070

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=70|PDF 70]] · [[pain.001#Pemilik kewajiban dan biaya|Pemilik kewajiban dan biaya]]

**pain.001 Interbank Customer Credit Transfer Initiation – Charge Bearer**

```text
The Charge Bearer element exists at the Payment Information level and Transaction level. It uses an
embedded code to specify which party/parties would bear any charges associated with processing the
payment transaction. This element is comparable with MT Field 71A ‘Details of Charges’
71A: Details
of Charges
Code Description
BEN Beneficiary
OUR Our Customer Charges
SHA Shared Charges
Charge
Bearer
(0.1)
Code Description
CRED Creditor
DEBT Debtor
SHAR Shared
70
Min 0 – Max 1
pain.001 Interbank Customer Credit Transfer Initiation – Charge Bearer
Charge Bearer at the Payment Information Level and the Transaction Level is mutually
exclusive. It should be used at the Transaction Level unless bilaterally determined.
Payment Information Charges Account
```

## H0071

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=71|PDF 71]] · [[pain.001#Pemilik kewajiban dan biaya|Pemilik kewajiban dan biaya]]

**pain.001 Interbank Customer Credit Transfer Initiation – Charges Account**

```text
Charges account should be used when charges have to be booked to an account different
from the account identified in debtor's account.
pain.001 Interbank Customer Credit Transfer Initiation – Charges Account
Payment Information Charges Account
Min 0 – Max 1
The pain.001 optional Charges Account element, which is used to process charges associated with a
transaction.
This element is not widely used in the payment industry.
71
```

## H0072

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=72|PDF 72]] · [[pain.001#Pemilik kewajiban dan biaya|Pemilik kewajiban dan biaya]]

**pain.001 Interbank Customer Credit Transfer Initiation – Charges Account Agent**

```text
Charges account agent should only be used when the charges account agent is different
from the debtor agent.
pain.001 Interbank Customer Credit Transfer Initiation – Charges Account Agent
Payment Information Charges Account Agent
Min 0 – Max 1
The pain.001 optional Charges Account Agent element, which is used to specify the agent that services a
charges account.
This element is not widely used in the payment industry. It should also be noted that the
ChargesAccountAgentRule inherited from the base message should be ignored as the optional
Branch of DebtorAgent is removed from this Usage Guideline.
72
```

## H0073

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=73|PDF 73]] · [[pain.001#Identifikasi dan jumlah|Identifikasi dan jumlah]]

**Credit Transfer Transaction Information**

```text
Credit Transfer Transaction Information
73
```

## H0074

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=74|PDF 74]] · [[pain.001#Identifikasi dan jumlah|Identifikasi dan jumlah]]

**pain.001 Interbank Customer Credit Transfer Initiation - Payment Identification**

```text
a point-to-point reference of 35 characters long will be returned
to account statements if provided by the initiating party.
an end-to-end reference provided by the Debtor which
must be passed unchanged throughout the payment and
reported to the Creditor.
note: if the Debtor has not provide an end-to-end identifier, the
Debtor Agent may populate “NOTPROVIDED” to comply the
mandatory need of this element.
the Unique End-to-end Transaction Reference created using the
UUID v4 standard. This reference must be passed unchanged
throughout the payment, it may also be created by the Debtor within
their Payment Initiation request, and also included in reporting
messages.
Payment
Identification
$
Instruction
Identification
The pain.001 message contains Payment Identification which provides a set of elements to identify the
payment of which several are mandatory elements.
End to End
Identification
UETR
pain.001 Interbank Customer Credit Transfer Initiation - Payment Identification
Note: Instruction Id is mandatory in other CBPR+ messages as it
maps directly with the mandatory Sender’s Reference (Field 20)
of the legacy MT payment messages.
Min 0 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
74
Payment Identification
Credit Transfer Transaction Information
```

## H0075

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=75|PDF 75]] · [[pain.001#Identifikasi dan jumlah|Identifikasi dan jumlah]]

**pain.001 Interbank Customer Credit Transfer Initiation – Payment Type Information**

```text
A nested element which may either use an external ISO Service Level
code or a proprietary code. It is used to identify a particular agreed
service level which should be applied to the payment. Where a
service level is not agreed, it may be ignored.
Payment
Type
Information
The pain.001 Payment Type Information provides a set of optional elements where the payment type can
be described.
A nested element which may either use an external ISO
Local Instrument code or a proprietary code. It can be
used in combination with Service Level to identify the
type of local instrument. For example, INST – Instant
Credit Transfer for SEPA Service Level.
A nested element which may either use an external ISO Category Purpose code or
a proprietary code. It is used to identify the category of payment. For example, DIVI
is the payment of dividends.
i
Instruction
Priority
Service
Level
Local
Instrument
Category
Purpose
pain.001 Interbank Customer Credit Transfer Initiation – Payment Type Information
Min 0 – Max 1
Min 0 – Max 3
Min 0 – Max 1
Note: the ISO instrument codes are registered by
specific community group (captured in the code list)
Min 0 – Max 1
A choice of
imbedded codes
representing the
urgency
considered by the
instructing party.
This point-to-point
information may
be used by the
instructed party to
differentiate the
processing
priority.
Min 0 – Max 1
Payment Type Information at the Payment Information Level and Transaction Level is
mutually exclusive. It should be used at the Transaction Level unless bilaterally determined.
CGI
Payment Type Information
Credit Transfer Transaction Information
75
```

## H0076

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=76|PDF 76]] · [[pain.001#Identifikasi dan jumlah|Identifikasi dan jumlah]]

**pain.001 Interbank Customer Credit Transfer Initiation – Currency and Amount**

```text
The Instructed Amount captures currency and amount of money to be moved
between the Debtor and Creditor, before deduction of charges, expressed in the
currency as ordered by the initiating party. This amount has to be transported
unchanged through the transaction chain. This element is comparable with the
legacy Field 33B in the MT103.
The pain.001 nested Amount element has a choice of either Instructed Amount or Equivalent Amount to
capture the amount and currency of the Customer Credit Transfer Initiation.
Instructed
Amount
Equivalent
Amount
The Equivalent Amount nested element captures currency and Amount of
money to be moved between the Debtor and Creditor, before deduction of
charges, and is expressed in the currency of the Debtor's account. The
Currency Of Transfer element capture the equivalent currency to be
transferred which the first agent will convert the credit transfer into.
pain.001 Interbank Customer Credit Transfer Initiation – Currency and Amount
Min 1 – Max 1
Instructed Amount
Equivalent Amount
£
$
¥
Credit Transfer Transaction Information Currency and Amount
76
```

## H0077

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=77|PDF 77]] · [[pain.001#Identifikasi dan jumlah|Identifikasi dan jumlah]]

**pain.001 Interbank Customer Credit Transfer Initiation – Exchange Rate Information**

```text
The factor used for conversion of an amount from one
currency to another. This reflects the price at which one
currency was bought with another currency.
The pain.001 Exchange Rate Information element provides details on the currency exchange rate and
contract.
Specifies the type used to complete the currency
exchange, such as SPOT, SALE or AGRD (Agreed).
pain.001 Interbank Customer Credit Transfer Initiation – Exchange Rate Information
Min 0 – Max 1
Exchange
Rate
Information
Unit
Currency
Exchange
Rate
Rate Type
Contract
Identification
Currency in which the rate of exchange is expressed in a currency
exchange. For example, 1GBP = xxxCUR, the unit currency is GBP.
Unique and unambiguous reference to the foreign
exchange contract agreed between the Initiating
Party/Debtor and the Debtor Agent.
Exchange Rate Information
Credit Transfer Transaction Information
77
```

## H0078

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=78|PDF 78]] · [[pain.001#Biaya dan cek|Biaya dan cek]]

**pain.001 Interbank Customer Credit Transfer Initiation – Charge Bearer**

```text
The Charge Bearer element exists at the Payment Information level and Transaction level. It uses an
embedded code to specify which party/parties would bear any charges associated with processing the
payment transaction. This element is comparable with MT Field 71A ‘Details of Charges’
71A: Details
of Charges
Code Description
BEN Beneficiary
OUR Our Customer Charges
SHA Shared Charges
Charge
Bearer
(0.1)
Code Description
CRED Creditor
DEBT Debtor
SHAR Shared
78
Min 0 – Max 1
pain.001 Interbank Customer Credit Transfer Initiation – Charge Bearer
Charge Bearer at the Payment Information Level and the Transaction Level is
mutually exclusive. It should be used at the Transaction Level unless bilaterally
determined.
Charge Bearer
Credit Transfer Transaction Information
```

## H0079

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=79|PDF 79]] · [[pain.001#Biaya dan cek|Biaya dan cek]]

**pain.001 Interbank Customer Credit Transfer Initiation – Cheque Instruction**

```text
79
Cheque
Type
Code Description
Bank
Cheque
BCHQ Cheque drawn on the account of the debtor's financial institution, which is debited
on the debtor's account when the cheque is issued. These cheques are printed by
the debtor's financial institution and payment is guaranteed by the financial
institution. Synonym is 'cashier's cheque'.
Customer
Cheque
CCHQ Cheque drawn on the account of the debtor and debited on the debtor's account
when the cheque is cashed. Synonym is 'corporate cheque'.
Draft DRFT A guaranteed bank cheque with a future value date (do not pay before], which in
commercial terms is a 'negotiatable instrument': the beneficiary can receive early
payment from any bank under subtraction of a discount. The ordering customer's
account is debited on value date.
The Cheque Instruction information block contains a set of elements needed to issue a cheque. The following
types of cheques are commonly used in the market:
The Delivery Method element specifies the method to be used in delivering the cheque by the Debtor Agent.
For example, a code CRCD is used to courier the cheque to the Creditor.
pain.001 Interbank Customer Credit Transfer Initiation – Cheque Instruction
12,000
Min 0 – Max 1
Cheque Instruction
Credit Transfer Transaction Information
```

## H0080

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=80|PDF 80]] · [[pain.001#Rute penerima|Rute penerima]]

**Ultimate Debtor**

```text
The pain.001 message introduces Ultimate Debtor and Ultimate Creditor.
The Ultimate Debtor element should not be confused with an Initiating
Party who may send a payment initiation request on behalf of the Debtor,
for example, Payment Factory.
CBPR+ premise is that an Ultimate Debtor has no financial regulated direct
account relationship with the corresponding Debtor. Likewise, an Ultimate
Creditor has no financial regulated account relationship with the
corresponding Creditor.
Ultimate
Party
Ultimate
Creditor
Ultimate
Debtor
pain.001 Interbank Customer Credit Transfer Initiation – Ultimate Debtor
The Ultimate Debtor and Ultimate Creditor can be identified by a combination of Name and structured or
hybrid address or Organisation ID (e.g., BIC, LEI), Private ID and Country Of Residence.
Min 0 – Max 1
Ultimate Debtor exists at the Payment Information Level and Transaction Level. Since CBPR+ interbank pain.001 is
restricted to single transaction, Ultimate Debtor should be used at the Transaction Level unless bilaterally determined.
Country of Residence (where the party physically lives) should be used only if different from PostalAddress/Country
(country linked to the owner of the account used for contact purposes).
Min 0 – Max 1
80
Ultimate Debtor
Credit Transfer Transaction Information
U
```

## H0081

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=81|PDF 81]] · [[pain.001#Rute penerima|Rute penerima]]

**pain.001 Interbank Customer Credit Transfer Initiation – Intermediary Agents**

```text
• If more than one intermediary agent is present, then Intermediary Agent 1 identifies the
agent between the Debtor Agent and the Intermediary Agent 2.
• If more than two intermediary agents are present, then Intermediary Agent 2 identifies the
agent between the Intermediary Agent 1 and the Intermediary Agent 3.
• If Intermediary Agent 3 is present, then it identifies the agent between the Intermediary
Agent 2 and the Creditor Agent.
More commonly the ISO 9362 Financial Institution Business Identifier Code is considered the
best practice de factor standard for ‘many to many’ / correspondent banking payments.
Other options to identify the Intermediary Agent
include:
• Clearing System Member ID
• LEI (Legal Entity Identifier)
• Name and either structured or hybrid Postal
Address
pain.001 Interbank Customer Credit Transfer Initiation – Intermediary Agents
Min 0 – Max 1
1
2
3
The pain.001 has three optional Intermediary Agent (1,2 and 3) elements. These agents represent the agent(s)
that exist between the Debtor Agent and the Creditor Agent.
81
Intermediary Agent 1
Credit Transfer Transaction Information
Intermediary Agent 2
Intermediary Agent 3
In order to process the pain.001 interbank into a CBPR+ payment, CBPR+
requires either structured or hybrid postal address.
Take me to an explanation of CGI Postal Address
U
```

## H0082

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=82|PDF 82]] · [[pain.001#Rute penerima|Rute penerima]]

**pain.001 Interbank Customer Credit Transfer Initiation – Intermediary Agent Account**

```text
82
The pain.001 Intermediary Agent (1,2 and 3) Accounts are used to capture the account information
related to these Agents.
Min 0 – Max 1
The Intermediary Agent Account uses a variety of nested elements to capture
information related to the account.
Min 1 – Max 1 Identification identifies the account maintained at the Account Servicing Institution.
Type uses the external Cash Account Type code list to identify the type of account.
Currency identifies the currency of the account.
Name identifies the name of the account as assigned by the Account Servicing Institution.
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element is
used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Intermediary Agent is a Financial Institution, therefore the nested
elements Name and Proxy are unlikely to be used.
pain.001 Interbank Customer Credit Transfer Initiation – Intermediary Agent Account
Intermediary Agent Account 1
Credit Transfer Transaction Information
Intermediary Agent Account 2
Intermediary Agent Account 3
```

## H0083

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=83|PDF 83]] · [[pain.001#Rute penerima|Rute penerima]]

**pain.001 Interbank Customer Credit Transfer Initiation – Creditor Agent**

```text
The Creditor Agent is a static roles in the pain.001 Customer Credit Transfer Initiation. This agent maintain a
relationship with their customers, the Creditor.
Note: Although the Debtor Agent, Creditor Agent, Debtor and Creditor all maintain static roles in the
pain messages, the description of these parties change in the reporting messages (camt) where the
Debtor Agent and Creditor Agent become the Statement Account Servicer and the Debtor and Creditor
become the Statement Account Owner. This will be explored further in the camt Cash Management
Reporting section.
Min 0 – Max 1
83
pain.001 Interbank Customer Credit Transfer Initiation – Creditor Agent
Creditor Agent
Credit Transfer Transaction Information
For Agent Identification, BIC is preferred, alternatively Clearing Member
ID together with Name and Address may be provided.
```

## H0084

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=84|PDF 84]] · [[pain.001#Rute penerima|Rute penerima]]

**pain.001 Interbank Customer Credit Transfer Initiation – Creditor Agent Account**

```text
84
pain.001 Interbank Customer Credit Transfer Initiation – Creditor Agent Account
The pain.001 Creditor Agent Account is used to capture the account information related to the Creditor Agent.
Min 0 – Max 1
The Creditor Agent Account uses a variety of nested elements to capture information
related to the account.
Min 1 – Max 1 Identification identifies the account maintained at the Account Servicing Institution
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Account Servicing Institution
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element is
used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Debtor Agent and Creditor Agent are Financial Institutions, therefore
the nested elements Name and Proxy are unlikely to be used. Creditor Agent Account
Credit Transfer Transaction Information
```

## H0085

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=85|PDF 85]] · [[pain.001#Rute penerima|Rute penerima]]

**pain.001 Interbank Customer Credit Transfer Initiation – Creditor**

```text
The ISO 20022 pain messages describe the Creditor as the party
whose account was credited for a transaction. The Creditor sub
elements describe the Creditor in greater detail.
pain.001 Interbank Customer Credit Transfer Initiation – Creditor
Creditor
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
capture the Creditor’s ISO
country code of residence
Postal
Address
Nested element capturing either
structured or hybrid Creditor
address details.
Credit Transfer Transaction Information
Creditor
Min 1 – Max 1
In order to process the pain.001 interbank into a CBPR+ payment, CBPR+
requires either structured or hybrid postal address.
Take me to an explanation of CGI Postal Address
U
85
```

## H0086

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=86|PDF 86]] · [[pain.001#Rute penerima|Rute penerima]]

**The pain.001 Creditor Account is used to capture the account information for which credit entry will be pain.001 Interbank Customer Credit Transfer Initiation – Creditor Account**

```text
The pain.001 Creditor Account is used to capture the account information for which credit entry will be
made as a result of the transaction, which will be also reflected in their account Statement.
Min 0 – Max 1
The Creditor Account uses a variety of nested elements to capture information related to
the account.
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
pain.001 Interbank Customer Credit Transfer Initiation – Creditor Account
CreditorAccount is not required for cheque payments.
86
Creditor Account
Credit Transfer Transaction Information
```

## H0087

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=87|PDF 87]] · [[pain.001#Rute penerima|Rute penerima]]

**pain.001 Interbank Customer Credit Transfer Initiation – Ultimate Creditor**

```text
The pain.001 message introduces Ultimate Debtor and Ultimate Creditor.
The Ultimate Debtor element should not be confused with an Initiating
Party who may send a payment initiation request on behalf of the Debtor,
for example, Payment Factory.
CBPR+ premise is that an Ultimate Debtor has no financial regulated direct
account relationship with the corresponding Debtor. Likewise, an Ultimate
Creditor has no financial regulated account relationship with the
corresponding Creditor.
Ultimate
Party
Ultimate
Creditor
Ultimate
Debtor
pain.001 Interbank Customer Credit Transfer Initiation – Ultimate Creditor
The Ultimate Debtor and Ultimate Creditor can be identified by a combination of Name and structured or
hybrid address or Organisation ID (e.g., BIC, LEI), Private ID and Country Of Residence.
Min 0 – Max 1 Min 0 – Max 1
87
Credit Transfer Transaction Information
Ultimate Creditor
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
```

## H0088

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=88|PDF 88]] · [[pain.001#Instruksi dan alasan|Instruksi dan alasan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Instruction For Creditor Agent**

```text
The Instruction for Creditor Agent element within the pain.001 message optionally provides information
related to the processing of the payment for the Creditor Agent.
The Instruction for Creditor Agent element offers a multiplicity of up to 2 occurrences of
information. This element enables:
➢ the use of an embedded choice of code to describe the instruction (e.g. CHQB – Pay
Creditor by Cheque)
➢ free format instruction information
➢ or both, where the free format complements the code.
The use of this element may be bilaterally agreed with the Creditor Agent. It must be passed
on throughout the life cycle of the transaction until the payment reaches the Credit Agent.
pain.001 Interbank Customer Credit Transfer Initiation – Instruction For Creditor Agent
Min 0 – Max 2
Instruction for Creditor Agent
Credit Transfer Transaction Information
Note that usage of these codes may trigger non-STP with potential
additional costs involved or potential rejects of payments. 88
```

## H0089

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=89|PDF 89]] · [[pain.001#Instruksi dan alasan|Instruksi dan alasan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Instruction For Debtor Agent**

```text
The Instruction for Debtor Agent element within the pain.001 message optionally provides information
related to the processing of the payment.
The Instruction for Debtor Agent element offers a maximum of 140 characters to
further information related to the processing of the payment instruction, that may need to
be acted upon by the Debtor Agent, depending on bilateral agreement.
pain.001 Interbank Customer Credit Transfer Initiation – Instruction For Debtor Agent
Min 0 – Max 1
89
Credit Transfer Transaction Information
Instruction for Debtor Agent
```

## H0090

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=90|PDF 90]] · [[pain.001#Instruksi dan alasan|Instruksi dan alasan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Purpose**

```text
The Purpose element within the pain.001 message captures the reason for the payment transaction which
may either use an external ISO Purpose code or a proprietary code.
The purpose is used to capture the nature of the payment, e.g., IVPT Invoice Payment, FEES Payment of
Fees etc. and should not be confused with Regulatory Reporting codes. By definition this information is
typically defined by the Debtor.
The externalised Purpose code set is classified by the purpose, for example commercial, for
which the numerous codes within the classification are each described by Name and
Definition.
For example, LIMA is classified within the Cash Management categorisation, with the Name
Liquidity Management described as a Bank initiated account transfer to support zero target
balance management, pooling or sweeping.
pain.001 Interbank Customer Credit Transfer Initiation – Purpose
Min 0 – Max 1
Category Purpose also captures a high-level purpose, which unlike Purpose is less granular but can
trigger special processing e.g., Category Purpose code SALA ‘Salary Payment’ may trigger a reporting
process which restricts sensitive data i.e., individual salary names.
90
Credit Transfer Transaction Information
Purpose
```

## H0091

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=91|PDF 91]] · [[pain.001#Instruksi dan alasan|Instruksi dan alasan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Regulatory Reporting**

```text
The Regulatory Reporting block within the pain.001 message is nested to capture regulatory and statutory
information needed to report to the appropriate authority/s.
The Debit Credit Reporting Indicator utilises an embedded choice
of code to indicate whether the regulatory reporting applies to the:
• DEBT (debit)
• CRED (credit)
• BOTH
The Authority element captures the Name and Country code of the
Authority/Entity requiring the regulatory reporting information.
The Details element provides the detail on the regulatory reporting
information.
pain.001 Interbank Customer Credit Transfer Initiation – Regulatory Reporting
Min 0 – Max 10
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max *
Credit Transfer Transaction Information Regulatory Reporting
Debit Credit Reporting Indicator
Authority
Details
91
```

## H0092

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=92|PDF 92]] · [[pain.001#Instruksi dan alasan|Instruksi dan alasan]]

**pain.001 Interbank Customer Credit Transfer Initiation – Tax**

```text
The pain.001 nested Tax element captures information related to tax. The tax information block is applicable
when tax information is used by the clearing or the local regulatory authority(s).
pain.001 Interbank Customer Credit Transfer Initiation – Tax
Tax information block is also available within the Structured Remittance Information block which is applicable
when tax information is used by the creditor as part of remittance information.
Min 0 – Max 1
Credit Transfer Transaction Information
Tax
This element caters for two main types of tax related payments:
• Tax payment obligation that is required to be transmitted with a payment
• Information that accompanies an actual payment of a tax obligation
The follow nested elements may be used to capture detailed tax information:
Debtor
Min 0 – Max 1
Administration
Zone
Min 0 – Max 1
Reference
Number
Min 0 – Max 1
Method
Min 0 – Max 1
Creditor
Min 0 – Max 1
Total
Taxable
Base Amount
Min 0 – Max 1
Date
Min 0 – Max 1
Total Tax
Amount
Min 0 – Max 1
Sequence
Number
Min 0 – Max 1
Record
Min 0 – Max *
92
```

## H0093

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=93|PDF 93]] · [[pain.001#Mencocokkan faktur|Mencocokkan faktur]]

**pain.001 Interbank Customer Credit Transfer Initiation – Related Remittance Information**

```text
The Related Remittance Information element within the pain.001 message is nested to provide information
related to the handling of remittance information.
The Remittance Identification captures a unique reference assigned by the initiating party of the payment
to identify the remittance information sent separately from the payment instruction.
The Remittance Location Details uses a set of nested elements to provide information on either the
location of or the delivery of remittance information.
• Method requires a code from an embedded list to detail the method used to deliver the remittance
advise information e.g. EMAL (email)
• Electronic Address provides an electronic address for which an agent is to send the remittance
information to e.g. the email address. It may also reference a URL where remittance information
may be deposited or retrieved.
pain.001 Interbank Customer Credit Transfer Initiation – Related Remittance Information
Unlike CBPR+ pacs messages, in the interbank pain.001 message, Related Remittance Information and
Remittance Information are non-mutually exclusive due to a corporate use case of populating both information
blocks for detailing remittance advices which are part of value-added service offered by the Debtor Agent.
Min 0 – Max 10
Min 0 – Max 1
Min 0 – Max *
SCORE Guideline: If the Related Remittance Information is used, and a Remittance Identification is
provided, it is recommended that the Remittance Identification equal the End To End Identification.
Credit Transfer Transaction Information
Related Remittance Information
93
U
```

## H0094

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=94|PDF 94]] · [[pain.001#Mencocokkan faktur|Mencocokkan faktur]]

**pain.001 Customer Credit Transfer Initiation – Remittance Information**

```text
The optional Remittance Information element within the pain.001 message is nested to provide either
Structured or Unstructured information related to payment, such as invoices.
Remittance Information enables the matching/reconciliation of an entry that the payment is intended to settle.
The Unstructured sub element captures free format Remittance Information which is
restricted in interbank CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
pain.001 Customer Credit Transfer Initiation – Remittance Information
The Structured element is nested capturing rich structured Remittance Information, and is
unlimited in its multiplicity, but must not exceed 9,000 characters of business information
(does not include the xml element identification)
The use of this nested element should be bilaterally/multilaterally agreed, to ensure end-to-
end transportation of this data.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max *
Recommend to refer to CGI-MP Document Centre for Country
requirements on Remittance Information.
Credit Transfer Transaction Information
Remittance Information
Structured
Unstructured
94
```

## H0095

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=95|PDF 95]] · [[pain.001#Mencocokkan faktur|Mencocokkan faktur]]

**pain.001 Interbank Customer Credit Transfer Initiation – Structured Remittance Information**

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
Information and its nested elements have
multiplicity which support up to 9,000
character of information. Whereby this
element can be repeated to include more
coded information such as another invoice.
element names
xml tag
business
information
example of Structured invoice information
pain.001 Interbank Customer Credit Transfer Initiation – Structured Remittance Information
The bilaterally/multilaterally agreed Remittance Information which is Structured must not exceed 9,000 characters of business
content (i.e. the information). This nested element is used to capture a variety of structured remittance information.
The Creditor Remittance Information is provided to
the Creditor in the Cash Management Reporting
messages’ Remittance Information component, for
example, the camt.053 Bank to Customer Statement.
Remittance Information
Structured
Credit Transfer Transaction Information
95
```

## H0096

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=96|PDF 96]] · [[pain.001#Mencocokkan faktur|Mencocokkan faktur]]

**pain.001 Interbank Customer Credit Transfer Initiation – Structured Remittance Information**

```text
The Creditor Reference in the Creditor Remittance Information component in the structured remittance
information is generated by Creditor to inform the Debtor who has to include the reference in the Remittance
Information component of the pain.001.
Creditor Reference in the Structured Remittance Information is based on ISO 11649
• 2 letters “RF”
• 2 digits check digit
• 21 letters/digits creditor reference
Facilitates STP and auto-match with the creditor reference and its account receivable
• A vendor can add the creditor reference to its invoice. When a customer pays the invoice, they write the creditor
reference instead of the invoice number in the payment message (e.g., MT 101 F70 which will be carried in MT
103)
• When the vendor receives the payment, it can auto-match the incoming credit entry and the creditor reference
extracted from the statement (e.g., MT 940 F61/86)
ISO 20022 Programme 2021 Corporate Work Group Confidentiality: Restricted
SCORE Guideline: For Creditor Reference information, in instances where the
Creditor Reference Type code is SCOR (Structured Communication Reference)
and the Creditor Reference is structured in accordance with ISO 11649, the
Issuer should be specified with the text ‘ISO’ (without the quote marks)
pain.001 Interbank Customer Credit Transfer Initiation – Structured Remittance Information
Remittance Information
Structured
Credit Transfer Transaction Information
96
```

## H0097

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=97|PDF 97]] · [[pain.001#Relay dan sweep|Relay dan sweep]]

**Index of pain.001 Use Cases**

```text
Index of pain.001 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g., a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Interbank Customer Credit Transfer Initiation - Relay
Use Case pn.1.1.1 – High-Level Payment Initiation Interbank ‘relay’ (pain.001)
Use Case pn.1.1.1.a – High-Level Payment Initiation Interbank ‘relay’ (pain.001) Multi-bank Sweep
Use Case pn.1.1.2 – High-Level Payment Initiation Interbank ‘relay’ (pain.001) involving a Payment Market Infrastructure
Interbank Customer Credit Transfer Initiation – Authorised Party
Use Case pn.1.2.1 – High-Level Payment Initiation Interbank (pain.001) by an Authorised Party
Use Case pn.1.2.1.a. – High-Level Payment Initiation Interbank (pain.001) FI-Initiated Sweep (Long position at the SecondaryAccount)
Use Case pn.1.2.1.b. – High-Level Payment Initiation Interbank (pain.001) by an Authorised Party to pay themselves as the Creditor
Interbank Customer Credit Transfer Initiation – Financial Institution
Use Case pn.1.3.1 – High-Level Payment Initiation Interbank (pain.001) Financial Institution Payment Initiation
Interbank Customer Credit Transfer Initiation – Batch Payment, Batch Booking
Use Case pn.1.4.1 – High-Level Payment Initiation Interbank (pain.001) Batch Payment, Batch Booking
Interbank Customer Credit Transfer Initiation – Securities Related Payment
Use Case pn.1.SC.1 – FI to Corporate arising from Security trade
Use Case pn.1.SC.2 – FI to Corporate Creditor for cash securities split settlement scenario
Use Case pn.1.SC.3 – FI to Corporate Creditor for cash securities split settlement scenario – Custodian is CSD Participant
Use Case pn.1.SC.4 – FI to Corporate for securities and other transactions
Use Case pn.1.SC.5 – By an Authorised Party for securities transactions
97
U
```

## H0098

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=98|PDF 98]] · [[pain.001#Relay dan sweep|Relay dan sweep]]

**High-Level Payment Initiation Interbank ‘relay’ (pain.001)**

**Cara membaca kasus** · Pemrakarsa mengirim ke F, lalu F meneruskan ke A. Tandai tempat A mulai menangani transfer. F memegang pesan, sedangkan A memegang rekening.

```text
camt.053
High-Level Payment Initiation Interbank ‘relay’ (pain.001)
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
In the interbank relay scenario, the Forwarding Agent relays the pain.001 message to the Debtor Agent which
will debit the account of the Debtor and initiate a credit transfer.
A F B
98
Interbank pain.001
Interbank pain.002
1
pain.001
pain.002
Creditor Agent (B) processes the
payment and sends the statement to
Creditor
Debtor Agent (A) debits the
account of Debtor and
initiates a credit transfer by
forwarding a local credit
transfer message pacs.008
Use Case pn.1.1.1
2 3
3
4
4
3a 3b
3a
3b
```

## H0099

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=99|PDF 99]] · [[pain.001#Relay dan sweep|Relay dan sweep]]

**High-Level Payment Initiation Interbank ‘relay’ (pain.001) Multi-bank Sweep**

**Cara membaca kasus** · Saldo berlebih anak usaha dipindahkan ke rekening induk. Cocokkan debit anak dan kredit induk sebagai satu kegiatan pengelolaan kas.

```text
camt.053
High-Level Payment Initiation Interbank ‘relay’ (pain.001) Multi-bank Sweep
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
In the interbank relay scenario, the Forwarding Agent relaying the pain.001 message to the Debtor Agent(s)
in this case to sweep excess cash from the account of the Debtor and consolidate cash for a Corporate.
A F B
99
Interbank pain.001
Interbank pain.002
1
pain.001
pain.002
Creditor Agent (B) processes the
payment and notifies Creditor of a
successful sweep through the
statement
Debtor Agent (A) debits the
account of Debtor and
initiates a credit transfer by
forwarding a local credit
transfer message pacs.008
Use Case pn.1.1.1.a
2 3
3
4
4
3a 3b
3a
3b
```

## H0100

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=100|PDF 100]] · [[pain.001#Relay dan sweep|Relay dan sweep]]

**High-Level Payment Initiation Interbank ‘relay’ (pain.001) involving a Payment Market Infrastructure**

**Cara membaca kasus** · F tetap menangani inisiasi. Di antara bank pelaksana ada infrastruktur dengan aturan sendiri. Tandai batas pergantian profil.

```text
High-Level Payment Initiation Interbank ‘relay’ (pain.001) involving a Payment
Market Infrastructure
1
pacs.008
In the interbank relay scenario, the Forwarding Agent relays the pain.001 message to the Debtor Agent which
will debit the account of the Debtor initiate a credit transfer through a Payment Market Infrastructure.
A F B
100
Interbank pain.001
Interbank pain.002
1
pain.001
pain.002
Creditor Agent (B) receives local
credit transfer message via the
Payment Market Infrastructure
(PMI) and credits the Creditor
Use Case pn.1.1.2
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

## H0101

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=101|PDF 101]] · [[pain.001#Kuasa|Kuasa]]

**High-Level Payment Initiation Interbank (pain.001) by an Authorised Party**

**Cara membaca kasus** · Pemilik memberi kuasa debit sebelum I bertindak. Jika kuasa tidak mencakup rekening ini, mengenali I saja belum cukup.

```text
High-Level Payment Initiation Interbank (pain.001) by an Authorised Party
As a pre-requisite the Debtor
provides Debit Authorisation to
Agent A, which allows Agent I
to Initiate Payment from their
account
pacs.008
In the scenario Authorised Party Initiation, the Initiating Party (Agent I) initiates a payment from the Debtor’s
account based on Debit Authorisation already in place between the Debtor and the Debtor Agent
B I
101
Interbank pain.001
Interbank pain.002
2
Use Case pn.1.2.1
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
2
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
```

## H0102

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=102|PDF 102]] · [[pain.001#Kuasa|Kuasa]]

**High-Level Payment Initiation Interbank (pain.001) FI-Initiated Sweep (Long position at the Secondary Account)**

**Cara membaca kasus** · Agen I menerima laporan intrahari dan menemukan saldo positif di rekening sekunder. Laporan memberi data untuk keputusan sweep. Otorisasi sweep berasal dari kesepakatan.

```text
High-Level Payment Initiation Interbank (pain.001) FI-Initiated Sweep (Long
position at the Secondary Account)
Agent I receives intraday
balance report from Debtor
Agent (A) on behalf of their
mutual customer.
pacs.008
In the interbank sweep scenario, the Initiating Party (Agent I) initiates the pain.001 message to the Debtor
Agent to sweep excess cash from the account of the Debtor and consolidate the cash for a Corporate.
B I
102
Interbank pain.001
Interbank pain.002
2
Use Case pn.1.2.1.a
3a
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
2
3
Debtor Agent (A) optionally provides a
status update to the Initiating Party
(Agent I), based upon a bilateral
agreement
Debtor Agent (A) debits the account of
Debtor and initiates a credit transfer
3
3a
See use case p.8.1.2 for a sweeping contract with
a short position
Creditor Agent (B) receives credit transfer
message, credits the Creditor, and sends
a camt.053 (statement) at the end of the
business day to the Creditor. An optional
status report is sent to the previous Agent
based upon a bilateral agreement
```

## H0103

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=103|PDF 103]] · [[pain.001#Kuasa|Kuasa]]

**High-Level Payment Initiation Interbank (pain.001) by an Authorised Party to pay themselves as the Creditor**

**Cara membaca kasus** · Pemegang kuasa juga penerima uang. Justru karena kedua peran berimpit, periksa batas penerima yang diperbolehkan oleh kuasa.

```text
High-Level Payment Initiation Interbank (pain.001) by an Authorised Party to
pay themselves as the Creditor
As a pre-requisite the Debtor
provides Debit Authorisation to
Agent I to Initiate Payment from their
account with the Debtor Agent (A)
pacs.008
In the Authorised Party Initiation scenario, the Initiating Party (Agent I) initiates a payment from the Debtor’s
account based on Debit Authorisation already in place to move money to themselves as the Creditor
B I
103
Interbank pain.001
Interbank pain.002
2
Use Case pn.1.2.1.b
3a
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
2
3
Debtor Agent (A) optionally provides a
status update to the Initiating Party
(Agent I), based upon a bilateral
agreement
Debtor Agent (A) debits the account of
Debtor and initiates a credit transfer
3
3a
Creditor Agent (B) receives the credit transfer
message, credits the Creditor, and sends a
camt.053 (statement) at the end of the
business day to the Creditor. An optional
status report is sent to the previous Agent
based upon a bilateral agreement
DA
I
```

## H0104

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=104|PDF 104]] · [[pain.001#Kuasa|Kuasa]]

**High-Level Payment Initiation Interbank (pain.001) Financial Institution Payment Initiation**

**Cara membaca kasus** · Lembaga memerintahkan transfer dari rekeningnya sendiri ke pihak nonlembaga. Pemrakarsa berupa bank tidak otomatis membuat pembayaran menjadi pacs.009.

```text
High-Level Payment Initiation Interbank (pain.001) Financial Institution
Payment Initiation
pacs.008
The Initiating Party (Agent I) initiates a payment from their own account with the Debtor Agent to move the
funds to a non-Financial Institution Creditor
B I
104
Interbank pain.001
Interbank pain.002
1
Use Case pn.1.3.1
2a
Agent (I), the Debtor, initiates a
payment request (pain.001) to
the Debtor Agent (A) to move
funds from their own account
camt.053
A pacs.002
3
3 1
2
Debtor Agent (A) optionally provides a
status update to the Initiating Party
(Agent I), based upon a bilateral
agreement
Debtor Agent (A) debits the account of
Agent (I), the Debtor and initiates a
credit transfer
2
2a
Creditor Agent (B) receives credit
transfer message, credits the Creditor,
and sends the camt.053 (statement) at
the end of the business day to the non-
FI Creditor. An optional status report is
sent to the previous Agent based upon a
bilateral agreement
```

## H0105

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=105|PDF 105]] · [[pain.001#Satu debit untuk banyak gaji|Satu debit untuk banyak gaji]]

**High-Level Payment Initiation Interbank (pain.001) Batch Payment, Batch Booking 1/2**

**Cara membaca kasus** · Permintaan gaji berisi beberapa transaksi. F memecahnya sebelum diteruskan dan mempertahankan referensi debit gabungan. Jika bagian kedua terlambat, jumlah kumpulan belum dapat dipastikan.

```text
High-Level Payment Initiation Interbank (pain.001) Batch Payment,
Batch Booking 1/2
The Debtor / Initiating Party requires the Debtor Agent to perform a Consolidated debit for all the payment
transaction using a reference the customer provided in their request.
camt.053
1
Debtor / Initiating Party sends a payment
instruction to the Forwarding Agent with
Consolidated Debit Ref and Amount Total for
batch booking, together with multiple payment
transactions information, e.g., salary payments.
1
Forwarding Agent (F) forwards the payment
instruction to the Debtor Agent (A) in multiple
pain.001’s using the same Payment Information
Id to convey the Consolidated Debit Ref and
Instruction For Debtor Agent to indicate batch
payment and convey number of each transaction
/ total number of transactions, e.g. 1/3, 2/3...
2
pacs.008
A F
Interbank pain.001
Interbank pain.002
Batch
Payment
pain.002
2 3
Debtor Agent (A) batch booking the
account of Debtor (one debit) and
initiates credit transfers by
forwarding credit transfer
messages pacs.008.
3
4
Creditor Agents (B, C, D…)
processes the payment and
sends the statement to Creditors.
4
3a 3b
Debtor Agent (A) provides a status
update ACSP (accepted settlement
in progress) to the Forwarding
Agent (F), based upon a bilateral
agreement.
3a
Forwarding Agent (F) relays the
status ACSP (accepted
settlement in progress) to the
Initiating Party, based upon a
bilateral agreement.
3b
Interbank pain.001 Interbank pain.001
B
C
D
Interbank pain.002
Interbank pain.002
pain.002 pain.002
camt.053
camt.053
Use Case pn.1.4.1
105
```

## H0106

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=106|PDF 106]] · [[pain.001#Satu debit untuk banyak gaji|Satu debit untuk banyak gaji]]

**High-Level Payment Initiation Interbank (pain.001) Batch Payment, Batch Booking 2/2**

**Cara membaca kasus** · Cari ABCD1234 di kedua kiriman dan urutan 1/2 serta 2/2. EUR 250.000 adalah total yang dituju. Hindari menjumlah total kelompok dua kali.

```text
High-Level Payment Initiation Interbank (pain.001) Batch Payment,
Batch Booking 2/2
pain.001
pain.001
Payment Info Id: ABCD1234
Instruction for Debtor Agent: 1/2
Payment Info Id: ABCD1234
Instruction for Debtor Agent: 2/2
Consolidated Debit Ref: ABCD1234
Amount Total EUR 250000.00
Consolidated Debit Ref: ABCD1234
EUR 250000.00
1 Debit
Multiple
Payments
Forwarding Agent Debtor Agent Debtor
Use Case pn.1.4.1
A F
Batch
Payment
Interbank pain.001 Interbank pain.001 Interbank pain.001
106
```

## H0107

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=107|PDF 107]] · [[pain.001#Penyelesaian sekuritas|Penyelesaian sekuritas]]

**High Level Payment Initiation Interbank (pain.001) Financial Institution Payment Initiation to make Securities related payment to Corporate arising from Security trade**

**Cara membaca kasus** · Manajer investasi membayar perusahaan dari rekeningnya pada kustodian. Salinan transaksi efek untuk pelaporan dan instruksi uang mempunyai fungsi berbeda.

```text
High Level Payment Initiation Interbank (pain.001) Financial Institution
Payment Initiation to make Securities related payment to Corporate arising
from Security trade
As a pre-requisite the Debtor
(A), the investment manager
provides the Debtor Agent (B),
the custodian a copy of the
Security Trade for reporting
purposes.
pacs.008
The Initiating Party who is an investment manager (Agent A) initiates a payment from their own account with
the Debtor Agent who is a custodian to move the funds to a corporate as a result of a Security Trade.
C A
107
Use Case pn.1.SC.1
Debtor (A), the investment
manager initiates a payment
request (pain.001) to the Debtor
Agent (B), the custodian to move
funds from their account.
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
4
Debtor Agent (B), the custodian provides a debit
notification (camt.054) in addition to an account
statement (camt.053) to Debtor (A), the
investment manager.
4
Security Trade
Message ST
pain.001
pain.002
2
3a
Knowledge Centre (swift.com) explains why
the pain.001 is the correct message to use
```

## H0108

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=108|PDF 108]] · [[pain.001#Penyelesaian sekuritas|Penyelesaian sekuritas]]

**High Level Payment Initiation Interbank (pain.001) to Corporate Creditor for cash securities split settlement scenario**

**Cara membaca kasus** · Kustodian menerima efek secara terpisah dari pembayaran harga transaksi ke perusahaan. Simpan acuan penyelesaian efek dan acuan pembayaran kas agar keduanya bisa dipertemukan.

```text
High Level Payment Initiation Interbank (pain.001) to Corporate Creditor for
cash securities split settlement scenario
An investment manager (Agent A) instructs their custodian (Agent B) to settle a free of payment receipt of securities
at the local central securities depository (Agent E) and to pay the deal amount to the seller (Corporate D) of the
shares, who is a corporate. The custodian’s correspondent (Agent C) also services the seller’s account.
C A
MT 548
Use Case pn.1.SC.2
The investment manager sends the split
cash/securities settlement instruction to the custodian.
B
pain.002
Agent (C) optionally provides a status update to the
custodian based upon a bilateral agreement.
Agent (C) provides a debit notification to the
custodian to confirm their account has been debited
for the credit transfer.
Investment Manager Custodian
Central
Securities
Depository
pain.001 MT 541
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
5 The custodian provides a debit notification to the
investment manager to confirm their account has
been debited for the credit transfer.
The custodian confirms securities to the investment
manager.
9
10
D
Knowledge Centre
(swift.com) explains
why the pain.001 is
the correct message
to use
E
108
```

## H0109

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=109|PDF 109]] · [[pain.001#Penyelesaian sekuritas|Penyelesaian sekuritas]]

**High Level Payment Initiation Interbank (pain.001) to Corporate Creditor for cash securities split settlement scenario – Custodian is CSD Participant**

**Cara membaca kasus** · Kustodian adalah peserta CSD. Kurangnya perantara efek tidak menghilangkan kebutuhan untuk melacak bank yang membayar kas.

```text
High Level Payment Initiation Interbank (pain.001) to Corporate Creditor for
cash securities split settlement scenario – Custodian is CSD Participant
A custodian (Agent A) who is a central securities depository participant settles a free of payment receipt of
securities at the local central securities depository (Agent B) and requests the payment of the deal amount to
the seller (Corporate D) of the shares, who is a corporate. The central securities depository’s correspondent
(Agent C) also services the seller’s account.
C A
MT 548
Use Case pn.1.SC.3
The custodian sends the split
cash/securities settlement
instruction to the central
securities depository.
B
pain.002
Agent (C) provides a debit
notification to the central
securities depository to confirm
their account has been debited
for the credit transfer.
Custodian
/ CSD
Participant
Central
Securities
Depository
pain.001 MT 540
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
D
109
```

## H0110

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=110|PDF 110]] · [[pain.001#Penyelesaian sekuritas|Penyelesaian sekuritas]]

**High Level Payment Initiation Interbank (pain.001) Financial Institution Payment Initiation to Corporate for securities and other transactions**

**Cara membaca kasus** · Perantara perdagangan efek membayar perusahaan, misalnya hasil penjualan. Cari rekening yang benar-benar didebit di A sebelum memetakan debitur.

```text
High Level Payment Initiation Interbank (pain.001) Financial Institution Payment
Initiation to Corporate for securities and other transactions
pacs.008
The Initiating Party who is a broker dealer (Agent I) initiates a payment from their own account with the Debtor
Agent to move the funds to a corporate to pay for transactions (receiving proceeds of securities sales etc.).
B I
110
pain.001
pain.002
1
Use Case pn.1.SC.4
2a
The Debtor (I), the broker dealer
initiates a payment request
(pain.001) to the Debtor Agent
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
Knowledge Centre (swift.com) explains why the pain.001 is the correct message to use.
```

## H0111

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=111|PDF 111]] · [[pain.001#Penyelesaian sekuritas|Penyelesaian sekuritas]]

**High Level Payment Initiation Interbank (pain.001) by an Authorised Party for securities transactions**

**Cara membaca kasus** · Investor memberi manajer investasi otorisasi debit melalui kustodian. Identifikasi investor sebagai pemilik rekening dan manajer sebagai pemberi perintah sesuai kuasa.

```text
High Level Payment Initiation Interbank (pain.001) by an Authorised Party for
securities transactions
As a pre-requisite the Debtor, an
institutional client of the investment
manager, informs the Debtor Agent (A),
the custodian that (I), the investment
manager has Debit Authorisation to
initiate payments from their account.
pacs.008
In the scenario Authorised Party Initiation, the Initiating Party who is an investment manager (Agent I) initiates
a payment from the Debtor’s account based on Debit Authorisation already in place between the Debtor and
the Debtor Agent who is a custodian. The creditor is a corporate.
B I
111
pain.001
pain.002
2
Use Case pn.1.SC.5
The initiating party (I), the investment
manager initiates a payment request
(pain.001) to the Debtor Agent (A) to move
fund from the Debtor’s account, as an
authorised party.
camt.053
Debit
Authorisation
A pacs.002
DA
4
4
2
3
Debtor Agent (A), the custodian
optionally provides a status update to
the initiating party (I), the investment
manager based upon a bilateral
agreement.
Debtor Agent (A), the custodian debits
the account of Debtor and initiates a
credit transfer.
3
3a
DA
Creditor Agent (B) receives the credit
transfer message, credits the Creditor, and
sends a camt.053 (statement) at the end of
the business day to the Creditor. An optional
status report is sent to the previous Agent
based upon a bilateral agreement.
Investment
Manager Custodian
3a
Institutional
Client
```
