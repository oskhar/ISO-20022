---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 142
halaman_akhir: 189
msg_def: "pain.008.001.08"
biz_svc: "swift.cbprplus.03"
---

# Sumber pain.008

Kembali ke [[pain.008]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0142

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=142|PDF 142]] · [[pain.008#Arah instruksi|Arah instruksi]]

**pain.008**

```text
pain.008
Interbank Customer
Direct Debit Initiation
142
```

## H0143

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=143|PDF 143]] · [[pain.008#Arah instruksi|Arah instruksi]]

**High-Level pain.008 comparison with legacy MT 104 Request for Direct Debit**

```text
143
High-Level pain.008 comparison with legacy MT 104 Request for Direct Debit
MT ISO
Group Header
➢ Message Identification
➢ Initiating Party – where different from Creditor
➢ Forwarding Agent
Payment Information
➢ Payment Information Identification
➢ Requested Collection Date
➢ Creditor
➢ Creditor Agent
Direct Debit Transaction Information
➢ Payment Identification
➢ Instructed Amount
➢ Charge Bearer
➢ Mandate Identification
➢ Debtor Agent
➢ Debtor
Sequence A – General Information:
➢ Sender’s Reference (Field 20)
➢ Instructing Party (Field 50 C or L)
Message Sender in a ‘relay’ scenario
Sequence A – General Information:
➢ Customer Specified Reference (Field 21R)
➢ Requested Execution Date (Field 30)
➢ Creditor (Field 50 A or K)*
➢ Creditor’s Bank (Field 52 A, C or D)*
Sequence B – Transaction Details:
➢ Transaction Reference (Field 21)
➢ Currency and Transaction Amount (Field 32B)
➢ Details of Charges (Field 71A)
➢ Mandate Reference (Field 21C)
➢ Debtor’s Bank (Field 57 A, C or D)
➢ Debtor (Field 59 no letter or A)
ISO 20022 message element MT Field Name & (Tag option)
*or in Sequence B – Transaction Details
```

## H0144

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=144|PDF 144]] · [[pain.008#Arah instruksi|Arah instruksi]]

**pain.008 Interbank Customer Direct Debit Initiation**

```text
pain.008 Interbank Customer Direct Debit Initiation
pain.008
Group Header
Payment
Information
Direct Debit
Transaction
Information
Direct Debit Initiation relay messages in a many-to-many
space allow for multiple transactions as they will be typically
cleared by Automated Clearing House (ACH) batch
processing system.
The pain.008 message is composed of three blocks:
• Group Header contains a set of characteristics that relates
to all individual transaction.
• Payment Information contains a set of characteristics that
relates to the credit side of the transaction, such as Creditor
and CreditorAgent.
• Direct Debit Transaction Information contains, among
others, elements related to the debit side of the transaction,
such as Debtor and DebtorAgent and optionally mandate
related information.
144
```

## H0145

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=145|PDF 145]] · [[pain.008#Arah instruksi|Arah instruksi]]

**High-Level serial message flow: Direct Debit Initiation “Relay”**

```text
High-Level serial message flow: Direct Debit Initiation “Relay”
pacs.002
B A F
pain.008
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
145
```

## H0146

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=146|PDF 146]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**Group Header**

```text
Group Header
146
```

## H0147

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=147|PDF 147]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Message Identification**

```text
Each ISO20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For the Payment Initiation (pain) messages the Message Identification has no exact equivalent
in the legacy MT payment message. However, the Sender’s Reference (Field 20) could be
considered as a similar comparison where a pain message contains a single Transaction.
For a relay scenario, Forwarding Agent should respect the Message ID provided
by the Initiating Party (Creditor or authorized third party) of the pain.008.
Min 1 – Max 1
Group Header Message Identification
pain.008 Interbank Customer Direct Debit Initiation – Message Identification
Each transaction’s Direct Debit Transaction Information contains a variety of nested
Payment Identification elements to capture reference related to the individual transaction
such as a UETR (Unique End-to-end Transaction Reference).
CGI
147
```

## H0148

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=148|PDF 148]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Creation Date Time**

```text
The pain.008 message Creation Date Time captures the date and time which the message was created.
pain.008 Interbank Customer Direct Debit Initiation – Creation Date Time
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
148
```

## H0149

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=149|PDF 149]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Authorisation**

```text
pain.008 Interbank Customer Direct Debit Initiation – Authorisation
Min 0 – Max 2
Group Header Authorisation
For single transactions in the CBPR+ usage guidelines, the most applicable code will be ILEV for
Instruction Level Authorisation. The use of Authorisation is only allowed when bilaterally agreed.
The pain.008 message Authorisation allows the Initiating Party to specify if a file requires either File Level
or Transaction Level approval by additional security provisions, such as digital signature or user key. The
Authorisation uses an embedded code set or free text form. It has no equivalent in the legacy MT direct debit
message.
Code Description Description
ILEV Instruction Level Authorisation File requires all customer transactions to be authorised or approved.
FDET File Level Authorisation Details Additional file level approval, with the ability to view both the payment information block
and supporting transaction detail.
FSUM File Level Authorisation Summary Additional file level approval, with the ability to view only the payment information block.
AUTH Pre Authorised File File has been pre-authorised or approved within the originating customer environment
and no further approval is required.
149
```

## H0150

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=150|PDF 150]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Number of Transactions**

```text
Multiple transactions are allowed in CBPR+ direct debit usage guidelines. However, it is
recommended to have only one single direct debit transaction unless bilaterally
determined.
Group Header Number of Transactions
150
The pain.008 message Number of Transactions captures the number of individual transaction
contained within the message.
Min 1 – Max 1
Single transactions in the CBPR+ direct debit usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant collection, supporting the next
generation of innovation.
pain.008 Interbank Customer Direct Debit Initiation – Number of Transactions
```

## H0151

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=151|PDF 151]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Initiating Party**

```text
The Initiating Party can either be the Creditor or an Authorised Party who initiates
direct debit transactions on behalf of the Creditor. The Initiating Party can be, for
example, the Head Office which is authorised by its subsidiary to request for payment
amount to be collected from the Debtor. In the centralization model, the Initiating
Party can also be a payment factory or shared service centre or third party agent,
which has authority to send the message on behalf of the Creditor.
In the interbank pain.008 ‘Relay’ message use case: The Initiating Party sends the
pain.008 message to the Forwarding Agent which acts as a concentrating financial
institution. It will forward the pain.008 message to the Creditor Agent.
Forwarding Agent / FI
Initiating Party
Creditor Authorised Party
Min 1 – Max 1
151
pain.008 Interbank Customer Direct Debit Initiation – Initiating Party
Group Header Initiating Party
Initiating Party has a mandate (debit authority agreement) to debit the account of the Debtor.
```

## H0152

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=152|PDF 152]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Initiating Party**

```text
The Initiating Party can either be the Creditor or an authorised party,
such as Financial Institution, in the context of interbank pain.008.
Sub elements describe the Initiating Party in greater detail.
Name
Mandatory Name
where Postal
Address is provided.
Identification
Nested element capturing the
various types of identifiers, e.g.
BIC, LEI etc.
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
152
Initiating
Party
pain.008 Interbank Customer Direct Debit Initiation – Initiating Party
Contact
Details
Optional contact details
Group Header Initiating Party
```

## H0153

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=153|PDF 153]] · [[pain.008#Asal dan otorisasi|Asal dan otorisasi]]

**pain.008 Interbank Customer Direct Debit Initiation – Forwarding Agent**

```text
The Forwarding Agent is mandatory in a relay scenario whereby the Initiating Party (the
Creditor or authorised third party) has to provide Business Identifier Code (BICFI) of the
Forwarding Agent in the pain.008 message. The Forwarding Agent acts as a concentrating
financial institution and forwards the pain.008 message to the Creditor Agent for execution.
Other options to complement the identity of the
Forwarding Agent include:
• Clearing System Member ID
• LEI (Legal Entity Identifier)
Group Header Forwarding Agent
pain.008 Interbank Customer Direct Debit Initiation – Forwarding Agent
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
Min 1 – Max 1
153
```

## H0154

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=154|PDF 154]] · [[pain.008#Cara menagih|Cara menagih]]

**Payment Information**

```text
Payment Information
154
```

## H0155

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=155|PDF 155]] · [[pain.008#Cara menagih|Cara menagih]]

**Postal Address – Structured versus Hybrid**

```text
155
Postal Address – Structured versus Hybrid
The CBPR+ pain.008 Interbank Usage Guideline aligns to the Usage Guideline of CGI-MP, to remain interoperable. It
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

## H0156

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=156|PDF 156]] · [[pain.008#Cara menagih|Cara menagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Payment Information Identification**

```text
pain.008 Interbank Customer Direct Debit Initiation – Payment Information Identification
This 35 character identifier is a point-to-point reference used to unambiguously
identify the payment information group within the message. It is also known as a
batch reference number if the message contains multiple transactions.
Payment Information Payment Information Identification
For a single batch in the CBPR+ usage guidelines, the value in Payment Information
Identification is the same as the Message Identification of the Group Header.
Min 1 – Max 1
The Interbank Customer Direct Debit Initiation Payment Information Identification provides a mandatory
element to identify the payment information group within the message.
156
```

## H0157

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=157|PDF 157]] · [[pain.008#Cara menagih|Cara menagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Payment Method**

```text
pain.008 Interbank Customer Direct Debit Initiation – Payment Method
The pain.008 message Payment Method specifies the means of payment that will be used to move the
amount of money. The payment method code “DD” Direct Debit must be used.
Code Name Definition
DD Direct Debit Collection of an amount of money from the Debtor’s
bank account by the Creditor. The amount of money
and dates of collections may vary.
Min 1 – Max 1
Payment Information Payment Method
157
```

## H0158

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=158|PDF 158]] · [[pain.008#Cara menagih|Cara menagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Batch Booking**

```text
pain.008 Interbank Customer Direct Debit Initiation – Batch Booking
The pain.008 message Batch Booking identifies whether a single entry per individual transaction or a batch
entry for the sum of the amounts of all transactions within the group of a message is requested.
Min 0 – Max 1
Payment Information Batch Booking
Batch booking is used to request for a consolidated credit entry on the Creditor’s account.
Where this optional element is not used, the default of single credit entries is applied on the
Creditor’s account.
158
```

## H0159

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=159|PDF 159]] · [[pain.008#Cara menagih|Cara menagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Requested Collection Date**

```text
It is defined by ISO Date expressed in the YYYY-MM-DD format.
10
pain.008 Interbank Customer Direct Debit Initiation – Requested Collection Date
Payment Information Requested Collection Date
Min 1 – Max 1
The pain.008 message mandatory Requested Collection Date element, captures the date at which the
creditor requests that the amount of money is to be collected from the debtor.
159
```

## H0160

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=160|PDF 160]] · [[pain.008#Sisi penagih|Sisi penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Creditor**

```text
The ISO 20022 pain messages describe the Creditor as the party
whose account was credited for a transaction. The Creditor sub
elements describe the Creditor in greater detail.
pain.008 Interbank Customer Direct Debit Initiation – Creditor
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
Min 1 – Max 1
Payment Information Creditor
In order to process the pain.008 interbank into a CBPR+ payment, CBPR+
requires either structured or hybrid postal address.
Take me to an explanation of CGI Postal Address
U
160
```

## H0161

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=161|PDF 161]] · [[pain.008#Sisi penagih|Sisi penagih]]

**The pain.008 Creditor Account is used to capture the account information for which credit entry will be pain.008 Interbank Customer Direct Debit Initiation – Creditor Account**

```text
161
The pain.008 Creditor Account is used to capture the account information for which credit entry will be
made as a result of the transaction, which will be also reflected in their account Statement.
Min 1 – Max 1
The Creditor Account uses a variety of nested elements to capture information related to
the account.
Min 1 – Max 1 Identification identifies the account maintained at the Creditor Agent (Account
Servicing Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account, recommended.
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
pain.008 Interbank Customer Direct Debit Initiation – Creditor Account
Indication of Currency of the Creditor Account is recommended in case of multi-currency accounts
whereby a single account number is allocated to the Creditor Account
Payment Information Creditor Account
CGI
161
```

## H0162

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=162|PDF 162]] · [[pain.008#Sisi penagih|Sisi penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Creditor Agent**

```text
The Creditor Agent is a static role in the pain.008 Customer Direct Debit Initiation. This agent maintains a
relationship with their customers, the Creditor.
Note: Although the Creditor Agent, Debtor Agent, Creditor and Debtor all maintain static roles in the
pain messages, the description of these parties change in the reporting messages (camt) where the
Creditor Agent and Debtor Agent become the Statement Account Servicer and the Creditor and the Debtor
become the Statement Account Owner. This will be explored further in the camt Cash Management
Reporting section.
Min 1 – Max 1
162
pain.008 Interbank Customer Direct Debit Initiation – Creditor Agent
Payment Information Creditor Agent
For Agent Identification, BIC is preferred, alternatively Clearing Member
ID together with Name and Address may be provided.
```

## H0163

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=163|PDF 163]] · [[pain.008#Sisi penagih|Sisi penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Creditor Agent Account**

```text
163
pain.008 Interbank Customer Direct Debit Initiation – Creditor Agent Account
The pain.008 Creditor Agent Account is used to capture the account information related to the Creditor
Agent.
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
Creditor Agent and Debtor Agent are Financial Institutions, therefore
the nested elements Name and Proxy are unlikely to be used.
Payment Information Creditor Agent Account
```

## H0164

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=164|PDF 164]] · [[pain.008#Sisi penagih|Sisi penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Charges Account**

```text
Charges account should be used when charges have to be booked to an account different
from the account identified in debtor’s account.
pain.008 Interbank Customer Direct Debit Initiation – Charges Account
Payment Information Charges Account
Min 0 – Max 1
The pain.008 optional Charges Account element, which is used to process charges associated with a
transaction.
This element is not widely used in the payment industry.
164
```

## H0165

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=165|PDF 165]] · [[pain.008#Sisi penagih|Sisi penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Charges Account Agent**

```text
Charges account agent should only be used when the charges account agent is different
from the creditor agent.
pain.008 Interbank Customer Direct Debit Initiation – Charges Account Agent
Payment Information Charges Account Agent
Min 0 – Max 1
The pain.008 optional Charges Account Agent element, which is used to specify the agent that services a
charges account.
This element is not widely used in the payment industry.
165
```

## H0166

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=166|PDF 166]] · [[pain.008#Transaksi|Transaksi]]

**Direct Debit Transaction Information**

```text
Direct Debit Transaction Information
166
```

## H0167

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=167|PDF 167]] · [[pain.008#Transaksi|Transaksi]]

**pain.008 Interbank Customer Direct Debit Initiation - Payment Identification**

```text
a point-to-point reference of 35 characters long will be returned
to account statements if provided by the initiating party.
an end-to-end reference provided by the Initiating Party
which must be passed unchanged throughout the
payment and reported to the Creditor.
note: if the Initiating Party has not provided an end-to-end
identifier, the Creditor Agent may populate “NOTPROVIDED” to
comply the mandatory need of this element.
the Unique End-to-end Transaction Reference created using the
UUID v4 standard. This reference must be passed unchanged
throughout the payment, it may also be created by the Creditor
within their Payment Initiation request, and also included in
reporting messages.
Payment
Identification
$
Instruction
Identification
The pain.008 message contains Payment Identification which provides a set of elements to identify the
payment of which several are mandatory elements.
End to End
Identification
UETR
pain.008 Interbank Customer Direct Debit Initiation - Payment Identification
Note: Instruction Id is mandatory in other CBPR+ messages as it
maps directly with the mandatory Sender’s Reference (Field 20)
of the legacy MT payment messages.
Min 0 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
167
Payment Identification
Direct Debit Transfer Transaction Information
```

## H0168

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=168|PDF 168]] · [[pain.008#Transaksi|Transaksi]]

**pain.008 Interbank Customer Direct Debit Initiation – Payment Type Information**

```text
A nested element which may either use an external ISO Service Level
code or a proprietary code. It is used to identify a particular agreed
service level which should be applied to the payment.
Payment
Type
Information
The pain message Payment Type Information provides a set of optional elements where the payment type
can be described.
A nested element which may either use an external ISO
Local Instrument code or a proprietary code. It can be
used in combination with Service Level to identify the
type of local instrument. For example, CORE is a
transaction related to SEPA Direct Debit Core.
A nested element which may either use an external ISO Category Purpose code or a
proprietary code. It is used to identify the category of payment.
i
Instruction
Priority
Service
Level
Local
Instrument
Category
Purpose
pain.008 Interbank Customer Direct Debit Initiation – Payment Type Information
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
Sequence
Type
Min 0 – Max 1
A nested element which uses an embedded code to identify the
direct debit sequence, such as first, recurrent, final or one-off
Payment Type Information
Direct Debit Transfer Transaction Information
168
```

## H0169

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=169|PDF 169]] · [[pain.008#Transaksi|Transaksi]]

**pain.008 Interbank Customer Direct Debit Initiation – Instructed Amount**

```text
The Instructed Amount captures currency and amount of money to be moved
between the Debtor and Creditor, before deduction of charges, expressed in the
currency as ordered by the initiating party. This amount has to be transported
unchanged through the transaction chain. This element is comparable with both the
legacy Field 33B and Field 32B.
The pain.008 nested Instructed Amount element captures the amount of money to be moved between the
Debtor and the Creditor before deduction of charges.
Instructed
Amount
pain.008 Interbank Customer Direct Debit Initiation – Instructed Amount
Min 1 – Max 1
£
$
¥
For multiple transactions, the currency must be the same
for each transaction.
Instructed Amount
Direct Debit Transfer Transaction Information
169
```

## H0170

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=170|PDF 170]] · [[pain.008#Transaksi|Transaksi]]

**pain.008 Interbank Customer Direct Debit Initiation – Charge Bearer**

```text
The Charge Bearer element exists at the Direct Debit Transaction Information level. It uses an embedded
code to specify which party/parties would bear any charges associated with processing the payment
transaction. This element is comparable with MT Field 71A ‘Details of Charges’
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
SLEV Following Service Level
170
Min 0 – Max 1
pain.008 Interbank Customer Direct Debit Initiation – Charge Bearer
Charge Bearer Code SLEV (Following Service Level) is not allowed in the CBPR+ pain.008 interbank.
Charge Bearer
Direct Debit Transaction Information
```

## H0171

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=171|PDF 171]] · [[pain.008#Mandat dan pemberitahuan|Mandat dan pemberitahuan]]

**pain.008 Interbank Customer Direct Debit Initiation – Direct Debit Transaction**

```text
Credit party that signs the mandate, may be used if
supported by the Direct Debit Schema. (see next page for
additional detail on this nested element)
The pain.008 Direct Debit Transaction component provides information specific to the direct debit mandate.
Unique and unambiguous identification of the pre-notification which is
sent separately from the direct debit instruction.
pain.008 Interbank Customer Direct Debit Initiation – Direct Debit Transaction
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
171
```

## H0172

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=172|PDF 172]] · [[pain.008#Mandat dan pemberitahuan|Mandat dan pemberitahuan]]

**pain.008 Interbank Customer Direct Debit Initiation – Creditor Scheme Identification**

```text
The Creditor Scheme Identification element within the pain.008 message optionally provides information
related to the credit party that signs the mandate who is different from the Creditor.
The Creditor Scheme Identification element offers the following options:
Name
Postal Address: Not used often
Identification
Country of Residence
Contact Details
pain.008 Interbank Customer Direct Debit Initiation – Creditor Scheme Identification
Min 0 – Max 1
172
CGI-MP: recommends the use of Creditor Scheme Identification only if supported by the Direct Debit
Scheme.
Direct Debit Transaction
Direct Debit Transaction Information
Creditor Scheme Identification
CGI
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
172
```

## H0173

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=173|PDF 173]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**Ultimate Creditor and Ultimate Debtor**

```text
The pain.008 message introduces Ultimate Creditor and Ultimate Debtor.
The Ultimate Creditor element should not be confused with an Initiating
Party who may send a direct debit initiation request on behalf of the
Creditor, for example, Payment Factory.
CBPR+ premise is that an Ultimate Creditor has no financial regulated
direct account relationship with the corresponding Creditor. Likewise, an
Ultimate Debtor has no financial regulated account relationship with the
corresponding Debtor.
Ultimate
Party
Ultimate
Creditor
Ultimate
Debtor
pain.008 Interbank Customer Direct Debit Initiation – Ultimate Creditor and Ultimate Debtor
The Ultimate Creditor and Ultimate Debtor can be identified by a combination of Name and structured or
hybrid address or Organisation ID (e.g., BIC, LEI), Private ID and Country Of Residence.
Min 0 – Max 1 Min 0 – Max 1
173
Ultimate Creditor
Direct Debit Transaction Information
Ultimate Debtor
In the context of direct debit, Ultimate Creditor and Ultimate Debtor are not commonly used.
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
173
```

## H0174

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=174|PDF 174]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**pain.008 Interbank Customer Direct Debit Initiation – Debtor Agent**

```text
The Debtor Agent is a static roles in the pain.008 Customer Direct Debit Initiation. This agent maintain a
relationship with their customers, the Debtor.
Note: Although the Debtor Agent, Creditor Agent, Debtor and Creditor all maintain static roles in the
pain messages, the description of these parties change in the reporting messages (camt) where the
Debtor Agent and Creditor Agent become the Statement Account Servicer and the Debtor and Creditor
become the Statement Account Owner. This will be explored further in the camt Cash Management
Reporting section.
Min 1 – Max 1
174
pain.008 Interbank Customer Direct Debit Initiation – Debtor Agent
CGI Debtor Agent
Direct Debit Transaction Information
For Agent Identification, BIC is preferred, alternatively Clearing Member
ID together with Name and Address may be provided.
```

## H0175

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=175|PDF 175]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**pain.008 Interbank Customer Direct Debit Initiation – Debtor Agent Account**

```text
175
pain.008 Interbank Customer Direct Debit Initiation – Debtor Agent Account
The pain.008 Debtor Agent Account is used to capture the account information related to the Debtor Agent.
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
the nested elements Name and Proxy are unlikely to be used. Debtor Agent Account
Direct Debit Transaction Information
```

## H0176

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=176|PDF 176]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**pain.008 Interbank Customer Direct Debit Initiation – Debtor**

```text
The ISO 20022 pain messages describes the Debtor as the party
whose account was debited for a transaction. The Debtor sub
elements describe the Debtor in greater detail.
pain.008 Interbank Customer Direct Debit Initiation – Debtor
Debtor
Name
Name by which the party is
known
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
Min 1 – Max 1
In order to process the pain.008 interbank into a CBPR+ payment, CBPR+
requires either structured or hybrid postal address.
Take me to an explanation of CGI Postal Address Debtor
Direct Debit Transaction Information
Note: it is recommended to include
the Postal Address together with
the Name
U
176
```

## H0177

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=177|PDF 177]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**The pain.008 Debtor Account is used to capture the account information for which credit entry will be pain.008 Interbank Customer Direct Debit Initiation – Debtor Account**

```text
The pain.008 Debtor Account is used to capture the account information for which credit entry will be
made as a result of the transaction, which will be also reflected in their account Statement.
Min 1 – Max 1
The Debtor Account uses a variety of nested elements to capture information related to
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
pain.008 Interbank Customer Direct Debit Initiation – Debtor Account
177
Debtor Account
Direct Debit Transaction Information
```

## H0178

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=178|PDF 178]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**Ultimate Debtor**

```text
The pain.008 message introduces Ultimate Debtor and Ultimate Creditor.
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
pain.008 Interbank Customer Direct Debit Initiation – Ultimate Debtor
The Ultimate Debtor and Ultimate Creditor can be identified by a combination of Name and structured or
hybrid address or Organisation ID (e.g., BIC, LEI), Private ID and Country Of Residence.
Min 0 – Max 1 Min 0 – Max 1
178
Ultimate Creditor
Direct Debit Transaction Information
In the context of direct debit, Ultimate Creditor and Ultimate Debtor are not commonly used.
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
```

## H0179

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=179|PDF 179]] · [[pain.008#Sisi pembayar|Sisi pembayar]]

**pain.008 Interbank Customer Direct Debit Initiation – Instruction For Creditor Agent**

```text
The Instruction for Creditor Agent element within the pain.008 message optionally provides information
related to the processing of the direct debit.
The Instruction for Creditor Agent element offers a maximum of 140 characters to
provide further information related to the processing of the direct debit instruction, that
may need to be acted upon by the Creditor Agent, depending on bilateral agreement.
Min 0 – Max 1
179
Instruction for Creditor Agent
pain.008 Interbank Customer Direct Debit Initiation – Instruction For Creditor Agent
Direct Debit Transaction Information
```

## H0180

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=180|PDF 180]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Purpose**

```text
The Purpose element within the pain.008 message captures the reason for the payment transaction which
may either use an external ISO Purpose code or a proprietary code.
The purpose is used to capture the nature of the payment, e.g., IVPT Invoice Payment, FEES Payment of
Fees etc. and should not be confused with Regulatory Reporting codes. By definition this information is
typically defined by the Debtor.
The externalised Purpose code set is classified by the purpose, for example commercial, for
which the numerous codes within the classification are each described by Name and
Definition. For example, LOAR is classified within the Finance categorisation, with the Name
Loan Repayment described as a repayment of loan to lender.
pain.008 Interbank Customer Direct Debit Initiation – Purpose
Min 0 – Max 1
Category Purpose also captures a High-Level purpose, which unlike Purpose is less granular but can
trigger special processing e.g. Category Purpose code RPRE ‘Represented’ may trigger a representation
of previously reversed or returned direct debit transactions.
180
Direct Debit Transaction Information
Purpose
```

## H0181

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=181|PDF 181]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Regulatory Reporting**

```text
The Regulatory Reporting block within the pain.008 message is nested to capture regulatory and statutory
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
pain.008 Interbank Customer Direct Debit Initiation – Regulatory Reporting
Min 0 – Max 10
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max *
Direct Debit Transaction Information Regulatory Reporting
Debit Credit Reporting Indicator
Authority
Details
181
For the purpose of direct debit, Regulatory Reporting is not commonly used.
```

## H0182

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=182|PDF 182]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Tax**

```text
The pain.008 nested Tax element captures information related to tax. The tax information block is applicable
when tax information is used by the clearing or the local regulatory authority(s).
pain.008 Interbank Customer Direct Debit Initiation – Tax
Tax information block is also available within the Structured Remittance Information block which is applicable
when tax information is used by the creditor as part of remittance information.
Tax Information is not commonly used.
Min 0 – Max 1
Direct Debit Transaction Information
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
182
```

## H0183

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=183|PDF 183]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Related Remittance Information**

```text
The Related Remittance Information element within the pain.008 message is nested to provide information
related to the handling of remittance information.
The Remittance Identification captures a unique reference assigned by the initiating party of the direct
debit to identify the remittance information sent separately from the direct debit instruction.
The Remittance Location Details uses a set of nested elements to provide information on either the
location of or the delivery of remittance information.
• Method requires a code from an embedded list to detail the method used to deliver the remittance
advise information e.g. EMAL (email)
• Electronic Address provides an electronic address for which an agent is to send the remittance
information to e.g. the email address. It may also reference a URL where remittance information
maybe deposited or retrieved.
• Postal Address provides the postal address to which an agent is to send the remittance information
pain.008 Interbank Customer Direct Debit Initiation – Related Remittance Information
Unlike CBPR+ pacs messages, in the interbank pain.008 message, Related Remittance Information and
Remittance Information are non-mutually exclusive due to a corporate use case of populating both information
blocks for detailing remittance advices which are part of value-added service offered by the Creditor Agent.
Min 0 – Max 10
Min 0 – Max 1
Min 0 – Max *
Direct Debit Transaction Information
Related Remittance Information
183
```

## H0184

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=184|PDF 184]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Customer Direct Debit Initiation – Remittance Information**

```text
The optional Remittance Information element within the pain.008 message is nested to provide either
Structured or Unstructured information related to payment, such as invoices.
Remittance Information enables the matching/reconciliation of an entry that the payment is intended to settle.
The Unstructured sub element captures free format Remittance Information which is
restricted in interbank CBPR+ to 140 characters to ensure backward compatibility with the
legacy MT message during coexistence.
pain.008 Customer Direct Debit Initiation – Remittance Information
The Structured element is nested capturing rich structured Remittance Information, and is
unlimited in its multiplicity, but must not exceed 9,000 characters of business information
(does not include the xml element identification)
The use of this nested element should be bilaterally/multilaterally agreed, to ensure end-to-
end transportation of this data.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max *
Direct Debit Transaction Information
Remittance Information
Structured
Unstructured
184
```

## H0185

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=185|PDF 185]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Structured Remittance Information**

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
pain.008 Interbank Customer Direct Debit Initiation – Structured Remittance Information
The bilaterally/multilaterally agreed Remittance Information which is Structured must not exceed 9,000 characters of business
content (i.e. the information). This nested element is used to capture a variety of structured remittance information.
The Creditor Remittance Information is provided by
the Creditor in the Cash Management Reporting
messages’ Remittance Information component, for
example, the camt.053 Bank to Customer Statement.
Remittance Information
Structured
Direct Debit Transaction Information
185
```

## H0186

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=186|PDF 186]] · [[pain.008#Bukti untuk penagih|Bukti untuk penagih]]

**pain.008 Interbank Customer Direct Debit Initiation – Structured Remittance Information**

```text
The Creditor Reference in the Creditor Reference Information component in the structured remittance
information is generated by Creditor to allow for the identification of the underlying documents and enable
reconciliation by the Creditor upon receipt of the amount of money.
Creditor Reference in the Structured Remittance Information can be based on ISO 11649
• 2 letters “RF”
• 2 digits check digit
• 21 letters/digits creditor reference
By providing the Creditor Reference in the pain.008, such as invoice number for collection, it will facilitate STP and
auto-match the incoming credit entry. The Creditor Reference can be extracted from the statement (e.g., camt.053
Structured Remittance information within the Transaction Details or MT 940 Field 61 or Field 86).
Equally the End-To-End Identification could perform a similar function
SCORE Guideline: For Creditor Reference information, in instances where the
Creditor Reference Type code is SCOR (Structured Communication Reference)
and the Creditor Reference is structured in accordance with ISO 11649, the
Issuer should be specified with the text ‘ISO’ (without the quote marks)
pain.008 Interbank Customer Direct Debit Initiation – Structured Remittance Information
Remittance Information
Structured
Direct Debit Transaction Information
186
```

## H0187

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=187|PDF 187]] · [[pain.008#Dua jalur|Dua jalur]]

**Index of pain.008 Use Cases**

```text
Index of pain.008 Use Cases
Use case should be considered as a principle example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Interbank Customer Direct Debit Initiation - Relay
Use Case pn.8.1.1 – High-Level Direct Debit Initiation Interbank ‘relay’ (pain.008)
Use Case pn.8.1.2 – High-Level Direct Debit Initiation Interbank ‘relay’ (pain.008) involving a Payment Market Infrastructure
187
```

## H0188

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=188|PDF 188]] · [[pain.008#Dua jalur|Dua jalur]]

**High-Level Direct Debit Initiation Interbank ‘relay’ (pain.008)**

**Cara membaca kasus** · F meneruskan pain.008 ke bank kreditur. Perintah debit antarbank berikutnya mempunyai penerima dan acuan sendiri.

```text
camt.053
High-Level Direct Debit Initiation Interbank ‘relay’ (pain.008)
1
1
Initiating Party sends a direct
debit instruction to the
Forwarding Agent
Forwarding Agent (F) forwards
the direct debit instruction to
the Creditor Agent (A)
2
Creditor Agent (A) provides a
status update ACSP (accepted
settlement in progress) to the
Forwarding Agent (F), based
upon a bilateral agreement
pacs.003
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
In the interbank relay scenario, the Forwarding Agent relays the pain.008 message to the Creditor Agent to
request the collections of funds from the debtor's accounts for a creditor.
A B
188
Interbank pain.008
Interbank pain.002
pain.008
pain.002
Debtor Agent (B) processes the
direct debit and sends the statement
to Debtor
Creditor Agent (A) instructs
Debtor Agent (B) to perform a
direct debit transaction by
sending a local direct debit
message or pacs.003
Use Case pn.8.1.1
2
3
4
4
3a
3a
3b
F
3
camt.053 3b
```

## H0189

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=189|PDF 189]] · [[pain.008#Dua jalur|Dua jalur]]

**High-Level Direct Debit Initiation Interbank ‘relay’ (pain.008) involving a Payment Market Infrastructure**

**Cara membaca kasus** · Infrastruktur memproses bagian antarbank. Bandingkan dengan h.188 dan tandai bagian yang masih tunduk pada kesepakatan penerusan.

```text
High-Level Direct Debit Initiation Interbank ‘relay’ (pain.008) involving a
Payment Market Infrastructure
1
In the interbank relay scenario, the Forwarding Agent relays the pain.008 message to the Creditor Agent to
request the collection of funds from the debtor's accounts for a creditor (through a Payment Market
Infrastructure).
A B F
189
Interbank pain.008
Interbank pain.002
pain.008
pain.002
Debtor Agent (B) receives a local
direct debit message via the
Payment Market Infrastructure
(PMI) and debits the account of the
Debtor
Use Case pn.8.1.2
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
message or pacs.003 to a
Payment Market Infrastructure
Forwarding Agent (F) relays the
status ACSP (accepted settlement
in progress) to the Initiating Party,
based upon a bilateral agreement
3
3
4
3a
3a
3b
pacs.003
4
camt.053
camt.053 3b
```
