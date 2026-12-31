---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 872
halaman_akhir: 891
msg_def: "camt.105.001.03"
biz_svc: "swift.cbprplus.mlp.01"
---

# Sumber camt.105 MLP

Kembali ke [[camt.105 MLP]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0872

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=872|PDF 872]] · [[camt.105 MLP#Kesepakatan beberapa transaksi|Kesepakatan beberapa transaksi]]

**camt.105**

```text
camt.105
Charges Payment Notification (Multiple Charges)
872
```

## H0873

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=873|PDF 873]] · [[camt.105 MLP#Kesepakatan beberapa transaksi|Kesepakatan beberapa transaksi]]

**camt.105 Charges Payment Notification (Multiple Charges)**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
camt.105 Charges Payment Notification (Multiple Charges)
camt.105
Group Header
Charge
The ChargesPaymentNotification message is sent by
the account servicing institution to the account owner
to advise charges, interest or other adjustments to the
owner's account. It provides details of charges which
are previously unknown to the Receiver
873
The Charges Payment Notification (Multiple Charges)allows multiple
transaction charges per InterAct message*, this must be bilaterally
agreed. For single transactions please refer to the dedicated camt.105
Usage Guideline for multiple transactions.
*note – as the camt.105 Charges Payment Notification (Multiple Charges)does not have any form of
pagination, FileAct may be an alternative for a message larger than the Interact message size.
```

## H0874

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=874|PDF 874]] · [[camt.105 MLP#Kesepakatan beberapa transaksi|Kesepakatan beberapa transaksi]]

**High-Level Flows of Charges Payment Notification (camt.105)**

```text
High-Level Flows of Charges Payment Notification (camt.105)
The Account Servicing Institution sends a Charges Payment Notification (camt.105) message to the Account Owner to
notify them of a charges due to be taken from their account.
The subsequent total charges is reported as a debit entry in a statement report such as the camt.053 Customer Statement
message.
874
Account
Owner
Account
Servicing
Institution
camt.105
camt.053
```

## H0875

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=875|PDF 875]] · [[camt.105 MLP#Kesepakatan beberapa transaksi|Kesepakatan beberapa transaksi]]

**High-Level camt.105 equivalents to the legacy MT 190 / MT 290**

```text
High-Level camt.105 equivalents to the legacy MT 190 / MT 290
875
MT
ISO
ISO 20022 message element MT 190 Field Name & (Tag option)
MT
The Charges Payment Notification (Multiple Charges)message allow the bilateral exchange of Charges
Payment Notifications which would otherwise be exchange in single Charges Payment Notifications. As the
legacy MTn90 did not allow the notification of multiple charges many of the elements do not have an
equivalent in the legacy MT message, the below provides a comparison to MT for familiarization only.
Group Header / Total Charges
Charges / Per Transaction / Record / Debtor Agent
Field 32B Value Date, Currency Code, Amount
Charges / Per Transaction / Underlying Transaction Field 21 Related Reference
Field 52 Ordering Institution
Charges / Per Transaction / Charge Identification Field 20 Transaction Reference Number
Charges / Per Transaction / Record / Charges Breakdown Field 71B Details of Charge
Charges / Per Transaction / Record / Value Date
Group Header / Charges Account Field 25 Account Identifier
```

## H0876

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=876|PDF 876]] · [[camt.105 MLP#Total kepala|Total kepala]]

**Group Header**

```text
Group Header
876
```

## H0877

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=877|PDF 877]] · [[camt.105 MLP#Total kepala|Total kepala]]

**camt.105 Charges Payment Notification (Multiple Charges)– Message Identification**

```text
Min 1 – Max 1
Group Header Message Identification
camt.105 Charges Payment Notification (Multiple Charges)– Message Identification
The Charges Payment Notification message has a Message Identification element, located in
the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For the Charges Payment Notification message, the Message Identification has no exact
equivalent in the legacy MT payment message. However, the Sender’s Reference (Field 20)
could be considered as a similar comparison.
877
```

## H0878

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=878|PDF 878]] · [[camt.105 MLP#Total kepala|Total kepala]]

**camt.105 Charges Payment Notification (Multiple Charges)– Creation Date Time**

```text
The Charges Payment Notification message Creation Date Time captures the date and time which the
message was created.
10
camt.105 Charges Payment Notification (Multiple Charges)– Creation Date Time
Min 1 – Max 1
Group Header Creation Date Time
It is defined by ISO Date Time with mandatory date and time components expressed
in the following formats:
1.Universal Time Coordinated (UTC) time YYYY-MM-DDThh:mm:ss.sssZ
2.Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
3.Local time format YYYY-MM-DDThh:mm:ss.sss
878
```

## H0879

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=879|PDF 879]] · [[camt.105 MLP#Total kepala|Total kepala]]

**camt.105 Charges Payment Notification (Multiple Charges)– Total Charges**

```text
The Charges Payment Notification message Total Charges captures the Number of Charges Records as a
sum of the number of Charge Breakdown Records. E.g., the number 2 identified that there are 2 occurrences
of the Record element, the Total Charges Amount as a sum of the Total Charges Per Records and the
Credit Debit Indicator.
camt.105 Charges Payment Notification (Multiple Charges)– Total Charges
Min 1 – Max 1
Group Header Total Charges
Number of Charges Records
Total Charges Amount
Credit Debit Indicator
Min 1 – Max 1 Number of Charges Records provides a sum of the number of Record element
occurrences.
Total Charges Amount provides a sum of the occurrences of Total Charges Per
Record. The Total Charges Amount is the amount the Charges Requestor is requesting
settlement for.
Credit Debit Indicator is fixed to Debit (DBIT)
Min 1 – Max 1
Min 1 – Max 1
879
```

## H0880

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=880|PDF 880]] · [[camt.105 MLP#Total kepala|Total kepala]]

**camt.105 Charges Payment Notification (Multiple Charges)– Charges Account**

```text
The Charges Payment Notification message Charges Account identifies the account that the charges will be
taken from.
camt.105 Charges Payment Notification (Multiple Charges)– Charges Account
Min 1 – Max 1
Group Header Charges Account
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
880
```

## H0881

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=881|PDF 881]] · [[camt.105 MLP#Total kepala|Total kepala]]

**camt.105 Charges Payment Notification (Multiple Charges)– Charges Account Owner**

```text
The Charges Payment Notification message Charges Account Owner identifies the Agent that owns the
account the charges will be taken from.
camt.105 Charges Payment Notification (Multiple Charges)– Charges Account Owner
Min 0 – Max 1
Group Header Charges Account Owner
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
881
U
```

## H0882

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=882|PDF 882]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**Charges**

```text
Charges
882
```

## H0883

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=883|PDF 883]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges)– Per Transaction**

```text
The Charges Payment Notification message Per Transaction nested element captures the details of charge,
including the underlying transaction the charge relates to and as necessary a breakdown of the charge being
collected.
camt.105 Charges Payment Notification (Multiple Charges)– Per Transaction
Min 1– Max 1
Charges Per Transaction
883
```

## H0884

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=884|PDF 884]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges)– Charge Identification**

```text
camt.105 Charges Payment Notification (Multiple Charges)– Charge Identification
Min 1– Max 1
Charges Per Transaction
Charges Identification
The Charges Payment Notification message Charges Identification element captures the unique reference
associated with the charges notification which can be used by the Charges Account Owner to reconcile the
payment (settlement) of this charge on their account statement.
Unique reference assigned by the Charges Requestor to unambiguously
identify the Charges Payment Notification.
For Charges messages the Charges Identification can be considered an
equivalent in the legacy MT directly comparable with the Transaction
Reference Number (Field 20) of the legacy MT charge messages.
The Charges Identification should be captured within the camt.053
Customer Statement Transaction Details/References as the Transaction
Identification. 884
```

## H0885

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=885|PDF 885]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges)– Record**

```text
The Charges Payment Notification message Record nested element captures the Charge record details
including, as necessary, any breakdown of charge being collected. Five mandatory elements are nested
beneath Record
camt.105 Charges Payment Notification (Multiple Charges)– Record
Min 1 – Max *
Charges Per Transaction
Record
Record
Nested element used to identify the Charges Requestor who is the Agent
that is providing notice of the charge.
Min 1 – Max 1
Underlying
Transaction
Min 1 – Max 1
Charges
Requestor
Total Charges
Per Record
Min 1 – Max 1
Used to capture the Total Charges Per Record as a total sum of the
Number of Charges Breakdown Items records. E.g., the number 2
identified that there are 2 occurrences of the Charges Breakdown
element, and the Total Charges Amount as a sum of Charges
Breakdown Amount records.
Nested element used to identify the Underlying Transaction by
providing the ability to capture references from the underlying
business message/transaction the Charges Payment Request
relates to. See the next page for details on the reference available.
885
```

## H0886

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=886|PDF 886]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges) – Record (continued)**

```text
The Charges Payment Notification message Record nested element captures the Charges record details
including, as necessary, any breakdown of charge being collected. The following four optional elements are
nested beneath Record.
camt.105 Charges Payment Notification (Multiple Charges) – Record (continued)
Min 1 – Max *
Charges Per Transaction
Record
Record
Debtor Agent
Used to identify the Debtor Agent of an underlying payment transaction
where the Charges Payment Notification relates to an underlying payment
and it may be useful to understand the original Debtor Agent.
Min 0 – Max 1
Debtor Agent
Account
The Account at the Debtor Agent for which the Charge is being requested where the
Charges Payment Notification relates to an underlying payment and it may be useful
to understand the original Debtor Agent Account.
Min 0 – Max 1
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
As the Total Charges are represented as a total (consolidate) account
debit, each Record Value Date must be the same date.
U
886
```

## H0887

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=887|PDF 887]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges)– Underlying Transaction**

```text
The Charges Payment Notification message Underlying Transaction nested element identifies details from
the underlying Payment Transaction for which charges are being notifed. At least one other identification must
be provided, this allows the receiver to identify from this reference the underlying business transaction the
charges related to, which can be compared to Field 21 ‘Related Reference’ of the legacy MT Charge Advice
message. Account Servicers Reference should be used as a default, if no other identification element is
relevant for the underlying transaction.
camt.105 Charges Payment Notification (Multiple Charges)– Underlying Transaction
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
Min 0 – Max 1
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
887
```

## H0888

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=888|PDF 888]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges)– Charges Breakdown**

```text
The Charges Payment Notification message Charges Breakdown nested element captures a detailed
breakdown on charges per the type of charge. The following elements are nested within Charges Breakdown.
camt.105 Charges Payment Notification (Multiple Charges)– Charges Breakdown
Min 1 – Max *
Charges Per Transaction
Record
Min 1 – Max 1 Amount identifies the charge amount for each Charges
Breakdown Type. Each occurrence of the Charges
Breakdown Amount must collectively equal the sum
represented as a Record / Total Charges Per Record /
Total ChargesAmount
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
888
```

## H0889

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=889|PDF 889]] · [[camt.105 MLP#Di mana pengulangan terjadi|Di mana pengulangan terjadi]]

**camt.105 Charges Payment Notification (Multiple Charges)– Record (continued)**

```text
The Charges Payment Notification message Record nested element captures the Charges record details
including, as necessary, any breakdown of charges being collected. The following three optional elements are
nested beneath Record.
camt.105 Charges Payment Notification (Multiple Charges)– Record (continued)
Min 1 – Max 1
Record
Debtor Agent
Used to identify the Debtor Agent of an underlying payment
transaction where the Charges Payment Request relates to an
underlying payment.
Min 0 – Max 1
Debtor Agent
Account
The Account at the Debtor Agent for which the Charge is
being requested where the Charges Payment Request
relates to an underlying payment.
Min 0 – Max 1
Record
Identification
Used to identify the Record Identification for an individual Charges
Payment Notifcations relates to an underlying payment for which there
maybe a charges breakdown.
Min 0 – Max 1
Charges Per Transaction
Record
889
```

## H0890

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=890|PDF 890]] · [[camt.105 MLP#Pengawasan|Pengawasan]]

**Index of camt.105 (Multiple Transaction) Use Cases**

```text
Index of camt.105 (Multiple Transaction) Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Charges Payment Notification
Use Case c.105.1.m High-Level Account Servicer’s multiple transaction Charges Payment Notification
890
```

## H0891

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=891|PDF 891]] · [[camt.105 MLP#Pengawasan|Pengawasan]]

**High-Level Account Servicer’s Multiple Transaction Charges Payment Notification**

**Cara membaca kasus** · B memberi tahu A mengenai biaya gabungan selama periode tertentu. Rekonsiliasi total dengan komisi di statement dan simpan rincian record untuk penelusuran.

```text
High-Level Account Servicer’s Multiple Transaction Charges Payment
Notification
camt.105
In accordance with the agreed
account conditions. Agent B
notifies Agent A that a total
(consolidated) charge will be
debited from their account.
1
Following a period (day, week, month etc.) where the Account Owner’s account has accrued several charges on
their account. The Account Servicing Institution notifies the Account Owner of the total (consolidated) charge for
the various charges records. The total charges will be taken from the account (as agreed as part of the account
terms) on the value date specified and represented in a Customer Statement.
Use Case c.105.3.m
891
1
camt.053
Agent B, as the Account Servicing
Institution send an end of day
Customer Statement to Agent A as
the Account owner. The Statement
contain a Debit Entry for the
commission notified in the Charges
Payment Notification
2
2
```
