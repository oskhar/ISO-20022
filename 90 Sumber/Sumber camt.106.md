---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 892
halaman_akhir: 916
msg_def: "camt.106.001.03"
biz_svc: "swift.cbprplus.01"
---

# Sumber camt.106

Kembali ke [[camt.106]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0892

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=892|PDF 892]] · [[camt.106#Permintaan|Permintaan]]

**camt.106**

```text
camt.106
Charges Payment Request
892
```

## H0893

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=893|PDF 893]] · [[camt.106#Permintaan|Permintaan]]

**camt.106 Charges Payment Request**

```text
camt.106 Charges Payment Request
camt.106
Group Header
Charge
The ChargesPaymentRequest message is sent by a
financial institution to another financial institution to
request the payment of charges, interest and/or other
expenses which are previously unknown to the
receiver.
893
The Charges Payment Request is restricted to a transaction charge
per InterAct message. For multiple transactions please refer to the
dedicated camt.106 Usage Guideline for multiple transactions
```

## H0894

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=894|PDF 894]] · [[camt.106#Permintaan|Permintaan]]

**High-Level Flows of Charges Payment Request (camt.106)**

```text
High-Level Flows of Charges Payment Request (camt.106)
Agent A sends a Business Message, such as a Customer Credit Transfer (pacs.008) message to Agent B indicating
charge will be born by the Debtor.
Agent B may use the Charges Payment Request message to request an amount of charges related to an underlying
business message. This request is settled using the Financial Institution Credit Transfer message (pacs.009).
A B
894
Business Message
Instructing
Agent
Instructed
Agent
camt.106
pacs.009
```

## H0895

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=895|PDF 895]] · [[camt.106#Permintaan|Permintaan]]

**High-Level camt.106 equivalents to the legacy MT 191 / MT 291**

```text
High-Level camt.106 equivalents to the legacy MT 191 / MT 291
Charges / Per Transaction / Record / Total Charges per Record / Total Charges
Group Header / Charges Account Agent or Charges / Per Transaction / Record / Debtor Agent
Field 32B Currency Code, Amount
895
Charges / Per Transaction / Underlying Transaction Field 21 Related Reference
Field 52 Ordering Institution
Charges / Per Transaction / Charges Identification Field 20 Transaction Reference Number
Charges / Per Transaction / Record / Charges Breakdown
MT ISO
ISO 20022 message element MT 191 Field Name & (Tag option)
Field 71B Details of Charge
Field 72 Sender to Receiver Information Charges / Per Transaction / Record / Instruction For Instructed Agent
```

## H0896

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=896|PDF 896]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**Group Header**

```text
Group Header
896
```

## H0897

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=897|PDF 897]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**camt.106 Charges Payment Request – Message Identification**

```text
The Charges Payment Request message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For the Charges Payment Request message, the Message Identification has no exact
equivalent in the legacy MT payment message. However, the Sender’s Reference (Field 20)
could be considered as a similar comparison.
Min 1 – Max 1
Group Header Message Identification
camt.106 Charges Payment Request – Message Identification
897
```

## H0898

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=898|PDF 898]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**camt.106 Charges Payment Request – Creation Date Time**

```text
The Charges Payment Request message Creation Date Time captures the date and time which the message
was created.
10
camt.106 Charges Payment Request – Creation Date Time
Min 1 – Max 1
Group Header Creation Date Time
It is defined by ISO Date Time with mandatory date and time components expressed
in the following formats:
1.Universal Time Coordinated (UTC) time YYYY-MM-DDThh:mm:ss.sssZ
2.Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
3.Local time format YYYY-MM-DDThh:mm:ss.sss
898
```

## H0899

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=899|PDF 899]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**camt.106 Charges Payment Request – Charges Requestor**

```text
The Charges Payment Request message mandatory Charges Requestor element identifies the Agent that is
requesting the charge, and who wishes to receive the charge amount in a successfully settled Charges
Request. This Agent is not necessarily the sender of the message.
camt.106 Charges Payment Request – Charges Requestor
Min 1 – Max 1
Group Header Charges Requestor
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
Name
Postal Address Various sub-
element
The Charges Requestor would become the Creditor in the pacs.009
used to successfully settle the Charges Payment Request.
899
```

## H0900

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=900|PDF 900]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**camt.106 Charges Payment Request – Settlement Instruction**

```text
The Charges Payment Request message Settlement Instruction nested element captures the details on
how the settlement of the subsequent transaction(s) is completed. The following five elements are nested
beneath Settlement Instruction.
camt.106 Charges Payment Request – Settlement Instruction
Min 0 – Max 1
Charges Per Transaction
Record
Creditor
Account
The Creditor Account captures the
account information related to the
Creditor.
Min 0 – Max 1
Creditor
Agent
Account
The Creditor Agent Account captures the account information related to
the CreditorAgent.
Min 0 – Max 1
Creditor
Used to identify the Creditor of the charges payment and should be the
Charges Requestor.
Min 0 – Max 1
Settlement
Instruction
Requested
Settlement
Date
The Date at which the message sender or Charges Requestor expects to
be credited for the payment of the charges.
Min 0 – Max 1
Creditor
Agent
Used to identify the Creditor Agent of the Charges Requestor.
Min 1 – Max 1
This agent and party data
should be mapped as-is onto
the resulting message for the
payment of the charges.
900
```

## H0901

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=901|PDF 901]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**camt.106 Charges Payment Request – Charges Account Agent**

```text
The Charges Payment Request message optional Charges Account Agent identifies the Agent that services
the account (others known as the Account Servicing Institution in statement messages) from which the
charges are being requested from. The Charges Account Agent should only be used where the Charges being
requested does not relate to an underlying payment for example a charge request related to an investigation.
camt.106 Charges Payment Request – Charges Account Agent
Min 0 – Max 1
Group Header Charges Account Agent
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
Name
Postal Address Various sub-
element
Commonly the Charges Account Agent performed the role of the Debtor Agent in an underlying payment
transaction, for example when requesting Charge Bearer DEBT charges, where the Debtor Agent should be
used within the Charges > Record information, instead of the Charges Account Agent.
901
```

## H0902

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=902|PDF 902]] · [[camt.106#Instruksi pelunasan|Instruksi pelunasan]]

**camt.106 Charges Payment Request – Charges Account Agent Account**

```text
The Charges Payment Request message optional Charges Account Agent Account identifies the Account
the charges is being request from. This account is serviced by the Charges Account Agent. The Charges
Account Agent Account should only be used where the Charges being requested does not relate to an
underlying payment for example a charge request related to an investigation.
camt.106 Charges Payment Request – Charges Account Agent Account
Min 0 – Max 1
Group Header Charges Account Agent Account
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
902
```

## H0903

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=903|PDF 903]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**Charges**

```text
Charges
903
```

## H0904

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=904|PDF 904]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**camt.106 Charges Payment Request – Per Transaction**

```text
The Charges Payment Request message Per Transaction nested element captures the details of charges
being requested, including the underlying transaction the charges relates to and as necessary a breakdown of
the charge being requested.
camt.106 Charges Payment Request – Per Transaction
Min 1– Max 1
Charges Per Transaction
904
```

## H0905

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=905|PDF 905]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**camt.106 Charges Payment Request – Charges Identification**

```text
The Charges Payment Request message Charges Identification element captures the unique reference
associated with the charges request which can be used by the Charges Requestor to reconcile the payment
(settlement) of this charges payment request.
camt.106 Charges Payment Request – Charges Identification
Min 1– Max 1
Charges Per Transaction
Charges Identification
Unique reference assigned by the Charges Requestor to unambiguously
identify the Charges Payment Request.
For Charges messages the Charges Identification can be considered an
equivalent in the legacy MT directly comparable with the Transaction
Reference Number (Field 20) of the legacy MT charge messages.
The Charges Identification would become the End-to-end Identification in
the pacs.009 used to successfully settle the Charges Payment Request.
905
```

## H0906

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=906|PDF 906]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**camt.106 Charges Payment Request – Record**

```text
The Charges Payment Request message Record nested element captures the Charges record details
including, as necessary, any breakdown of charges being requested. The following three mandatory elements
are nested beneath Record
camt.106 Charges Payment Request – Record
Min 1 – Max 1
Charges Per Transaction
Record
Record
Nested element used to identify the Underlying Transaction by providing
the ability to capture references from the underlying business
message/transaction the Charges Payment Request relates to. See the next
page for details on the reference available.
Min 1 – Max 1
Total Charges
Per Record
Used to capture the Total Charges Per Record as a total sum
of the Number of Charges Breakdown Items records. E.g., the
number 2 identified that there are 2 occurrences of the Charges
Breakdown element, and the Total Charges Amount as a sum
of Charges Breakdown Amount records.
Min 1 – Max 1
Charges
Breakdown
The Charges Breakdown provides a detailed breakdown of
total charges by the type of charge e.g. DEBT where the
pacs.008 Charge Bearer indicated all charges to be borne by
the Debtor. NSTP for non straight through processing
charges etc.
Min 1 – Max *
Underlying
Transaction
906
```

## H0907

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=907|PDF 907]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**camt.106 Charges Payment Request – Underlying Transaction**

```text
The Charges Payment Request message Underlying Transaction nested element identifies details from the
underlying Payment Transaction for which charges are being requested. In addition to the mandated
Message Name Identification element, at least one other identification must be provided, this allows the
receiver to identify from this reference the underlying business transaction the charges related to, which can
be compared to Field 21 ‘Related Reference’ of the legacy MT Charge Advice message.
camt.106 Charges Payment Request – Underlying Transaction
Min 1 – Max 1
Charges Per Transaction
Record
Message
Identification
Min 0 – Max 1
Account
Servicers
Reference
Min 0 – Max 1
Payment
Information
Identification
Min 0 – Max 1
Instruction
Identification
Min 0 – Max 1
Message
Name
Identification
Min 1 – Max 1
End To End
Identification
Min 0 – Max 1
UETR
Min 0 – Max 1
Transaction
Identification
Min 0 – Max 1
Cheque
Number
Min 0 – Max 1
Account
Owner
Transaction Id
Min 0 – Max 1
Mandate
Identification
Min 0 – Max 1
Account
Servicers
Transaction Id
Min 0 – Max 1
Processing
Identification
Min 0 – Max 1
907
```

## H0908

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=908|PDF 908]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**camt.106 Charges Payment Request – Charges Breakdown**

```text
The Charges Payment Request message Charges Breakdown nested element captures a detailed
breakdown on charges per the type of charge. The following elements are nested within Charges Breakdown.
camt.106 Charges Payment Request – Charges Breakdown
Min 1 – Max *
Charges Per Transaction
Record
Min 1 – Max 1 Amount identifies the charges amount for each Charges
Breakdown Type. Each occurrence of the Charges
Breakdown Amount must collectively equal the sum
represented as a Record / Total Charges Per Record /
Total Charges Amount
Credit Debit Indicator is fixed to Debit (DBIT)
Type identifies the charge type code.
Min 1 – Max 1
Min 1 – Max 1
Charges
Breakdown
Amount 10
Credit Debit
Indicator
DBIT
Type DEBT
Charges
Breakdown
Amount 5
Credit Debit
Indicator
DBIT
Type NSTP
Total
Charges
Per Record
Number of Charges
Breakdown Items
2
Total Charges
Amount
15
Credit Debit
Indicator
DBIT
10 + 5 =15
example of Charges Breakdown information
908
```

## H0909

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=909|PDF 909]] · [[camt.106#Lacak dasar tarif|Lacak dasar tarif]]

**camt.106 Charges Payment Request – Record (continued)**

```text
The Charges Payment Request message Record nested element captures the Charges record details
including, as necessary, any breakdown of charges being requested. The following five optional elements are
nested beneath Record.
camt.106 Charges Payment Request – Record (continued)
Min 1 – Max 1
Charges Per Transaction
Record
Record
Instruction
For Instructed
Agent
Capture an instruction for the receiver
of the Charges Payment Request.
Where the Information is additionally
qualified with a Code.
Min 0 – Max 1
Debtor
Agent
Used to identify the Debtor Agent of an underlying payment transaction
where the Charges Payment Request relates to an underlying payment.
Min 0 – Max 1
Debtor Agent
Account
The Account at the Debtor Agent for which the Charge is being
requested where the Charges Payment Request relates to an
underlying payment.
Min 0 – Max 1
U
Debtor
Used to identify the Debtor of an underlying payment transaction where
the Charges Payment Notification relates to an underlying payment and it
may be useful to understand the original Debtor.
Min 0 – Max 1
Debtor
Account
The Account at the Debtor for which the Charge is being requested where
the Charges Payment Notification relates to an underlying payment and it
may be useful to understand the original Debtor Account.
Min 0 – Max 1
909
```

## H0910

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=910|PDF 910]] · [[camt.106#Peminta pertama|Peminta pertama]]

**Index of camt.106 Use Cases**

```text
Index of camt.106 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Charges Payment Request
Use Case c.106.1.1 High-Level First Intermediary Agent Charges Payment Request
Use Case c.106.1.2 High-Level Direct and Cover payment Creditor Agent Charges Payment Request
Use Case c.106.2.1.a. High-Level Second Intermediary Agent Charges Payment Request
Use Case c.106.2.1.b. High-Level Second Intermediary Agent Charges Payment Request (Forwarded)
Use Case c.106.3.1.a. High-Level Creditor Agent Charges Payment Request
Use Case c.106.3.1.b. High-Level Creditor Agent Charges Payment Request (Forwarded)
910
```

## H0911

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=911|PDF 911]] · [[camt.106#Peminta pertama|Peminta pertama]]

**High-Level First Intermediary Agent Charges Payment Request**

**Cara membaca kasus** · Perantara pertama menagih ke bank pembayar. Pembayaran biaya merupakan transaksi baru dengan UETR baru dan acuan tagihan yang dipertahankan.

```text
High-Level First Intermediary Agent Charges Payment Request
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
Use Case c.106.1.1
911
1a
pacs.009
Agent A settles the Charges
Payment Request by executing a
pacs.009 quoting the Charges
Identification reference as in the
End-to-end Identifier of the
payment, together with a new UETR
1b
1b
```

## H0912

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=912|PDF 912]] · [[camt.106#Peminta pertama|Peminta pertama]]

**High-Level Direct and Cover payment Creditor Agent Charges Payment Request**

**Cara membaca kasus** · Bank penerima meminta biaya pada transfer langsung dan cover. Jangan menghitung biaya sebagai selisih pokok otomatis. Cari pelunasan terpisah.

```text
Agent C receives the payment and
credits the account of Agent D
Agent B processes the payment on
Agent C, via the Payment Market
Infrastructure.
High-Level Direct and Cover payment Creditor Agent Charges Payment Request
pacs.008
pacs.009 cov
1
Debtor Agent (A) initiates a
payment (with Charge Bearer
DEBT) using the cover method to
the Creditor Agent (D)
1
2
Agent A settles the Charges Payment
Request by executing a pacs.009
towards Agent D quoting the Charges
Identification reference as in the End-
to-end Identification of the payment,
together with a new UETR
3 5
pacs.009 cov
camt.106
Payment Market Infrastructure,
settles the payment between Agent
B and Agent C as direct
participants of the Market
Infrastructure.
4
A D
B C
Market Infrastructure will either conform to HVPS+ guidelines or establish their own
usage guidelines based on the ISO 20022 standard.
912
Use Case c.106.1.2
1a
Creditor Agent (D) requests that
the Debtor (DEBT) pays a charge
for processing the payment.
Agent D send this request to the
Debtor’s bank (Debtor Agent)
1a
2
pacs.009 pacs.009
3 4 5
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
See use case p.9.2.1 for pacs.009 cov example
```

## H0913

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=913|PDF 913]] · [[camt.106#Penerusan|Penerusan]]

**High-Level Second Intermediary Agent Charges Payment Request**

**Cara membaca kasus** · Perantara kedua meminta biaya. Bedakan peminta dari pihak yang akan membuat transfer pelunasan dan terapkan referensi biaya.

```text
High-Level Second Intermediary Agent Charges Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial payment
towards the Creditor Agent (D)
using Agent C as an
intermediary.
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
As Agent B’s previous Charges Payment Request was sufficient to settle additional Charges Requestor claims,
Agent B can settle this Charges Payment Request themselves.
B C A D
Use Case c.106.1.2.a
913
2
camt.106 2a
3
pacs.009 2b
See use case c.106.1.1 for an example where
Agent B issues a Charges Payment Request
2 2a Agent B settles the Charges
Payment Request by executing a
pacs.009 (with a new UETR) quoting
the Charges Identification reference
as in the End to end Identifier of the
payment, together with a new UETR
2b
Based upon the receipt of a
payment with charge bearer
DEBT, Agent C may request a
charge via Agent B (as the
Instructing Agent of the payment)
```

## H0914

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=914|PDF 914]] · [[camt.106#Penerusan|Penerusan]]

**High-Level Second Intermediary Agent Charges Payment Request (Forwarded)**

**Cara membaca kasus** · Permintaan perantara kedua diteruskan melalui bank lain. Rekam acuan pengirim asal serta kiriman terbaru agar tidak terjadi penagihan ganda.

```text
High-Level Second Intermediary Agent Charges Payment Request
(Forwarded)
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial payment
towards the Creditor Agent (D)
using Agent C as an
intermediary.
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106
As Agent B’s previous Charges Payment Request had only requested their charges i.e. was not sufficient to settle
additional Charges Requestor claims, Agent B forwards this Charges Payment Request.
B C A D
Use Case c.106.1.2.b
914
2
camt.106 2a
3
pacs.009 2d
See use case c.106.1.1 for an example where
Agent B issues a Charges Payment Request
2 2a
camt.106
pacs.009
2b
2c
Agent B executes the
payment which settles the
Charges Payment Request
2d 2c Agent A settles the Charges Payment Request by
executing a pacs.009 (with a new UETR) towards
Agent C quoting the Charges Identification
reference as in the End to end Identifier of the
payment, together with a new UETR
2b
Agent B forwards the request to
the Debtor’s bank (Debtor Agent)
Based upon the receipt of a
payment with charge bearer
DEBT, Agent C may request a
charge via Agent B (as the
Instructing Agent of the payment)
```

## H0915

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=915|PDF 915]] · [[camt.106#Penerusan|Penerusan]]

**High-Level Creditor Agent Charges Payment Request**

**Cara membaca kasus** · Bank kreditur meminta pelunasan atas jasa yang diberikan. Pemetaan EndToEndId pembayaran perlu menunjuk tagihan, bukan faktur nasabah awal.

```text
High-Level Creditor Agent Charges Payment Request
pacs.008
camt.106
1
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial payment
towards the Creditor Agent (D)
using Agent C as an
intermediary.
pacs.008 pacs.008
1
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106.
As Agent C’s previous Charges Payment Request was sufficient to settle additional Charges Requestor claims,
Agent C can settle this Charges Payment Request themselves.
B C A D
Use Case c.106.1.3.a
915
2
camt.106 3a
3
pacs.009 3b
See use case c.106.1.1 for an example where
Agent B issues a Request and use case c.106.2 (a
& b) where Agent C issues a Request.
2 3a Agent C settles the Charges
Payment Request by executing a
pacs.009 (with a new UETR) quoting
the Charges Identification reference
as in the End to end Identifier of the
payment, together with a new UETR
3b
camt.106
Based upon the receipt of a
payment with charge bearer
DEBT, Agent D may request a
charge via Agent C (as the
Instructing Agent of the payment)
```

## H0916

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=916|PDF 916]] · [[camt.106#Penerusan|Penerusan]]

**High-Level Creditor Agent Charges Payment Request (Forwarded)**

**Cara membaca kasus** · Permintaan bank penerima sampai lewat penerus. Lacak penerima manfaat pembayaran biaya di instruksi setelmen terkait.

```text
High-Level Creditor Agent Charges Payment Request (Forwarded)
pacs.008
camt.106
1
pacs.008 pacs.008
Following a pacs.008 with Charge Bearer DEBT, the Instructed Agent may request a charge using the camt.106.
As Agent C’s previous Charges Payment Request had only requested their charges i.e. was not sufficient to settle
additional Charges Requestor claims, Agent C forwards this Charges Payment Request.
B C A D
Use Case c.106.1.3.b
2
camt.106 3a
3
pacs.009 3f
See use case c.106.1.1 for an
example where Agent B issues a
Request and use case c.106.2 (a &
b) where Agent C issues a Request
camt.106
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
Agent B initiates a serial
payment towards the
Creditor Agent (D) using
Agent C as an intermediary.
1
2 3a Agent B executes the payment which
settles the Charges Payment Request
3e
3d Agent A settles the Charges Payment Request by
executing a pacs.009 (with a new UETR) towards
Agent D quoting the Charges Identification reference
as in the End to end Identifier of the payment,
together with a new UETR
3b Agent C forwards the request
that the Debtor pays a charge for
processing the payment to the
Debtor’s bank (Debtor Agent) via
Agent B
Agent C initiates a serial
payment towards the
Creditor Agent (D) using
Agent C as an intermediary.
3
camt.106 3b
pacs.009 3e
camt.106
pacs.009
3c
3d
3c
Agent B forwards the request
that the Debtor pays a charge for
processing the payment to the
Debtor’s bank (Debtor Agent)
Agent C executes the payment which
settles the Charges Payment Request
3f
Based upon the receipt of a payment
with charge bearer DEBT, Agent D may
request a charge via Agent C (as the
Instructing Agent of the payment)
916
```
