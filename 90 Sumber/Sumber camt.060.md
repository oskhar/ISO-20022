---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 741
halaman_akhir: 762
msg_def: "camt.060.001.05"
biz_svc: "swift.cbprplus.04"
---

# Sumber camt.060

Kembali ke [[camt.060]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0741

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=741|PDF 741]] · [[camt.060#Permintaan aktif|Permintaan aktif]]

**camt.060**

```text
camt.060
Account Reporting Request
741
```

## H0742

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=742|PDF 742]] · [[camt.060#Permintaan aktif|Permintaan aktif]]

**camt.060 Account Report Request**

```text
camt.060 Account Report Request
camt.060
Group Header
Reporting Request
The AccountReportingRequest message is sent by the
account owner, either directly or through a forwarding
agent, to one of its account servicing institutions.
It is used to ask the account servicing institution to
send a report for the account owner's account:
▪ BankToCustomerAccountReport (camt.052) or
▪ BankToCustomerStatement (camt.053) or
▪ BankToCustomerDebitCreditNotification
(camt.054).
Account reports are often configured by the Account Servicing Institution as
part of a static configuration. The Account Report Request could however be
used as an alternative mechanism to request reports on a frequent or ad hoc
basis.
Account Report Request can contain multiple Reporting Request elements as
the maximum multiplicity is unbounded. This effectively allows multiple
requests within a single message up to the maximum size limitation of an
InterAct message (100,000 bytes) It is however recommended only include
one request per message.
742
```

## H0743

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=743|PDF 743]] · [[camt.060#Permintaan aktif|Permintaan aktif]]

**High-Level Account Report Request (camt.060)**

```text
High-Level Account Report Request (camt.060)
Role of the CreditorAgent and Creditor in the payment changes by description in the Bank to Customer Report Request
message to Account Servicer and Account Owner. Whereby the report request is sent by the Account Owner or authorised
party to the Account Servicer. This message is used to request a report/s of the entries on an account, and/or to provide
the owner with balance information on the account at a given point in time.
pacs.008
pacs.002
pacs.008
camt.060
camt.060
camt.060
camt.060
A B C
camt.060
743
camt report
camt report
camt report camt report
```

## H0744

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=744|PDF 744]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**Group Header**

```text
Group Header
744
```

## H0745

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=745|PDF 745]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**camt.060 Account Report Request - Message Identification**

```text
camt.060 Account Report Request - Message Identification
Each ISO 20022 cash management reporting message has a Message Identification element,
located in the Group Header. This 35 character identifier is a point to point reference used to
unambiguously identify the message.
For Cash Management (camt) messages the Message Identification has no exact equivalent in
the legacy MT Customer Statement message. However the Transaction Reference Number
(Field 20) could be considered a similar comparison.
Group Header Message Identification
745
Min 1 – Max 1
```

## H0746

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=746|PDF 746]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**camt.060 Account Report Request – Creation DateTime**

```text
camt.060 Account Report Request – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
746
```

## H0747

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=747|PDF 747]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**camt.060 Account Report Request – Message Sender**

```text
camt.060 Account Report Request – Message Sender
The Account Report Request Message Sender nested element provides details of the party that is
sending the request.
This element should only be used to identify the Message Sender when different from the account
owner.
Group Header Message Sender
Party
Agent
Min 0 – Max 1
Where Message Sender is used, a choice of nested Party or Agent may be used to
identify the Sender.
Party: Agent:
• Name
• Postal Address
• Identification
• Country of Residence
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
747
Take me to the Agent identification
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
```

## H0748

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=748|PDF 748]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**Reporting Request**

```text
Reporting Request
748
```

## H0749

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=749|PDF 749]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**camt.060 Account Report Request – Reporting Request**

```text
camt.060 Account Report Request – Reporting Request
The Account Reporting Request Reporting Request nested element capture the detail related the request.
Reporting Request
Min 1 – Max *
Many Account Servicing Institutions service their Account Owner
customers through statics account configuration/s. Whereby a variety of
reports can be generated on either a time or event bases routine.
The Reporting Request may be used as either an alterative to a static
configuration or to request ad hoc reports (whether that be an additional
report to the statics configuration or to resend reports previous
reported).
749
```

## H0750

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=750|PDF 750]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**camt.060 Account Reporting Request - Identification**

```text
camt.060 Account Reporting Request - Identification
The Account Reporting Request message Identification provides a mandatory element to identify the
Request
Unique reference assigned by the account owner (or
Message Sender on behalf of the account owner) to
unambiguously identify the account statement. Directly
comparable with the Transaction Reference Number
(Field 20) of the legacy MT request message.
Min 1 – Max 1
Reporting Request Identification
750
```

## H0751

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=751|PDF 751]] · [[camt.060#Kiriman dan permintaan|Kiriman dan permintaan]]

**camt.060 Account Reporting Request – Requested Message Name Identification**

```text
camt.060 Account Reporting Request – Requested Message Name Identification
The Account Reporting Request message Requested Message Name Identification provides a mandatory
element to identify the name of the report being request.
This element specifies which type of report is begin
requested. The report is represented by its full name.
For example:
camt.052.001.08 or
camt.053.001.08 or
camt.054.001.08
Min 1 – Max 1
Reporting Request
751
Requested Message Name Identification
```

## H0752

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=752|PDF 752]] · [[camt.060#Rekening yang diizinkan|Rekening yang diizinkan]]

**camt.060 Account Reporting Request – Account**

```text
camt.060 Account Reporting Request – Account
The Account Reporting Request message Account provides nested elements to identify the account for
which the request relates to. A number of elements are nested beneath Account, of which the Identification
element is mandatory.
Min 0 – Max 1
Reporting Request Account
752
a unique Identification for the account, between the
Account Servicer and Account Owner. The element is
further nested by choice of IBAN or Other to capture the
account.
Min 1 – Max 1
```

## H0753

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=753|PDF 753]] · [[camt.060#Rekening yang diizinkan|Rekening yang diizinkan]]

**camt.060 Account Reporting Request – Account (continued)**

```text
camt.060 Account Reporting Request – Account (continued)
An element which may either use an external ISO Cash Account Type code or
a proprietary code. It is used to identifier a particular type of account.
A nested element which contains a Proxy Identifier together with
the Proxy Type represented by either use an external ISO Proxy
Account Type code or a proprietary code.
Account
The Account Reporting Request message Account also provides an number of optional nested element to
identify the account for which the request relates to.
Currency
The Currency for which the account is held. This is identified
using the three characters ISO currency code.
The Name of the Account, as Assigned by the servicing
institution.
Min 1 – Max 1 Min 0 – Max 1
Type
Name
Proxy
753
Reporting Request Account
```

## H0754

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=754|PDF 754]] · [[camt.060#Rekening yang diizinkan|Rekening yang diizinkan]]

**camt.060 Account Reporting Request – Account Owner**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
camt.060 Account Reporting Request – Account Owner
The Account Reporting Request message Account Owner identifiers the mandatory owner of the account
that the Account Report Request relates to.
Min – Max 1
Reporting Request Account Owner
754
Where Account Owner is used, a choice of nested Party or Agent may be used to
identify the owner.
Party: Agent:
• Name
• Postal Address
• Identification
• Country of Residence
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Take me to the Agent identification
Typically the Account Name (see the previous page) represents the Account Owner’s Name in accordance
with standard Know Your Customer (KYC). The mandatoryAccount Owner elements enables more detail to
be captured such as an address for a Party or a BIC for an Agent.
Country of Residence (where the party physically lives) should be used only if different from
PostalAddress/Country (country linked to the owner of the account used for contact purposes).
U
```

## H0755

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=755|PDF 755]] · [[camt.060#Rekening yang diizinkan|Rekening yang diizinkan]]

**camt.060 Account Reporting Request – Account Servicer**

```text
camt.060 Account Reporting Request – Account Servicer
The Account Reporting Request message Account Servicer provides an optional element to capture the
Agent who is acting as an Account Servicing Institution. Typically, this would be the same Agent the Account
Reporting Request is sent to, who is also identified in the Business Application Header.
Min 0 – Max 1
Reporting Request Account Servicer
755
Take me to the Agent identification
Financial Institution Identification:
• BICFI
• Clearing System Member Identification
• LEI
• Name
• Postal Address
```

## H0756

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=756|PDF 756]] · [[camt.060#Filter|Filter]]

**camt.060 Account Reporting Request – Report Period**

```text
camt.060 Account Reporting Request – Report Period
The Account Reporting Request message Report Period provides the ability to specify the period for which
the request relates. Where used this nested element captures a mandatory From to Date and an optionally
From to Time element.
Min 0 – Max 1
Reporting Request Report Period
From to Date captures a mandatory From Date and an optional To Date. It allows the
request to specify the date period for which the report is being requested.
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
10
Min 1 – Max 1
Min 0 – Max 1
From to Date
To Date Time
756
```

## H0757

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=757|PDF 757]] · [[camt.060#Filter|Filter]]

**camt.060 Account Reporting Request – Report Sequence**

```text
camt.060 Account Reporting Request – Report Sequence
The Account Reporting Request message Reporting Sequence specifies the choice of identification
sequences. This can be used as an alterative to the Reporting Period to request a sequence of reports, where
the Account Servicing Institution uses this element within the reports they provide.
Min 0 – Max 1
Report Request Report Sequence
757
Where used the Reporting Sequence mandate a choice of nested element:
• From Sequence identifies the start of a sequence range.
• To Sequence identifies the end of a sequence range.
• From To Sequence identifies the start and end of a sequence range.
• Equal Sequence identifies a sequence.
• Not Equal Sequence identifies a sequence to be excluded.
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max *
Min 1 – Max *
Min 1 – Max *
A B
C D
```

## H0758

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=758|PDF 758]] · [[camt.060#Filter|Filter]]

**camt.060 Account Reporting Request – Requested Transaction Type**

```text
camt.060 Account Reporting Request – Requested Transaction Type
The Account Reporting Request message Requested Transaction Type provides the ability to identify the
specific type of transactions the request wishes to be reported.
Min 0 – Max 1
Reporting Request Requested Transaction Type
758
Where used the Status element and Credit Debit Indicator elements are mandatory.
• Status is a nested element which may either use a choice of external ISO Entry Status
code or a proprietary code. It is used to indicate the transaction entry status for which
the requested reported should reflect.
• Credit Debit Indicator is a choice of embedded code to indicate whether Debit or
Credit transaction entries should be reported.
An optional Floor Limit element may also be used. This element requests a minimum
value, for which transaction entries above this value should be reported.
Where used the Amount and Credit Debit Indicator elements are mandatory.
Min 1 – Max 1 Min 1 – Max 1
Min 0 – Max 1
As a request for specific transaction type/s to be reported, typically this request would relate to a camt.052
Bank to CustomerAccount Report where the specified balance information is an intraday report. The use of
the camt.060Account Reporting Request and the ability to specify specific reporting requirements in the
request is dependent on the Account Servicing Institution and should bilaterally agreed by Account Owner
with them.
```

## H0759

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=759|PDF 759]] · [[camt.060#Filter|Filter]]

**camt.060 Account Reporting Request – Request Balance Type**

```text
camt.060 Account Reporting Request – Request Balance Type
The Account Reporting Request message Requested Balance Type provides the ability to identify the
specific type of balances the request wishes to be reported.
Min 0 – Max *
Reporting Request Requested Balance Type
759
Where used a choice of balance Code is mandatory which may either use a choice of
external ISO Balance Type code or a proprietary code.
An optional Sub Type element may also be used which a choice of external ISO Balance
Sub Type code or a proprietary code.
Min 1 – Max 1
Min 0 – Max 1
As a request for specific balance type/s (or sub balance type/s) to be reported, typically this request would
relate to a camt.052 Bank to Customer Account Report where the specified balance information is an intraday
report. The use of the camt.060Account Reporting Request and the ability to specify specific reporting
requirements in the request is dependent on the Account Servicing Institution and should bilaterally agreed by
Account Owner with them.
```

## H0760

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=760|PDF 760]] · [[camt.060#Harian atau sementara|Harian atau sementara]]

**Index of camt.060 Use Cases**

```text
Index of camt.060 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Financial Institution Account Reporting Request
Use Case c.60.1.1 – High-Level Financial Institution daily Account Reporting Request
Use Case c.60.1.2 – Financial Institution interim Account Reporting Request
760
```

## H0761

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=761|PDF 761]] · [[camt.060#Harian atau sementara|Harian atau sementara]]

**High-Level Financial Institution daily Account Reporting Request**

**Cara membaca kasus** · D membutuhkan statement harian yang tidak dibuat otomatis. D meminta melalui camt.060 dan C menyediakan camt.053.

```text
Agent C credits the account of the
Creditor (Agent D)
High-Level Financial Institution daily Account Reporting Request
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
pacs.009
camt.053
pacs.009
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
Use Case c.60.1.1
761
camt.060
Agent D requests a daily statement
using a camt.060 (not having an
automatic statement produced by
their account servicing institution
5
Agent C produces a customer
statement (camt.053) following the
request from Agent D
5
```

## H0762

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=762|PDF 762]] · [[camt.060#Harian atau sementara|Harian atau sementara]]

**High-Level Financial Institution interim Account Reporting Request**

**Cara membaca kasus** · Permintaan laporan sementara menghasilkan camt.052. Bandingkan dengan h.761, identitas laporan yang diminta mengubah jenis jawaban.

```text
Agent C credits the account of the
Creditor (Agent D)
High-Level Financial Institution interim Account Reporting Request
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
pacs.009
camt.053
pacs.009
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
Use Case c.60.1.2
762
camt.060
Agent D requests an interim
statement using a camt.060 (not
having an automatic interim statement
produced by their account servicing
institution
5
Agent C produces a customer statement
(camt.052) following the request from
Agent D
5
camt.052
```
