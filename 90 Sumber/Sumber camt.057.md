---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 692
halaman_akhir: 718
msg_def: "camt.057.001.06"
biz_svc: "swift.cbprplus.04"
---

# Sumber camt.057

Kembali ke [[camt.057]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0692

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=692|PDF 692]] · [[camt.057#Perkiraan penerimaan|Perkiraan penerimaan]]

**camt.057**

```text
camt.057
Notification to Receive
692
```

## H0693

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=693|PDF 693]] · [[camt.057#Perkiraan penerimaan|Perkiraan penerimaan]]

**Notification to Receive**

```text
camt.057
camt.057
Group Header
Notification
The NotificationToReceive message is
sent by an account owner or by a party
acting on the account owner's behalf to
one of the account owner's account
servicing institutions. It is an advance
notice that the account servicing
institution will receive funds to be credited
to the account of the account owner. The
NotificationToReceive message is used
to advise the account servicing institution
of funds that the account owner expects
to have credited to its account.
The Notification to Receive message is the ISO 20022 equivalent of
the legacy MT210 Notice to Receive. It can be cancelled using the
camt.058 where in the meantime the legacy MT 292 can be used to
request its cancelation.
693
```

## H0694

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=694|PDF 694]] · [[camt.057#Perkiraan penerimaan|Perkiraan penerimaan]]

**High-Level Notification to Receive (camt.057)**

```text
High-Level Notification to Receive (camt.057)
Role of the CreditorAgent and Creditor in the payment changes description in the Notification to Receive message
(camt.057). The Account Owner is typically the Creditor and the Account Servicer is typically the CreditorAgent. This will
be followed up with a pacs transferring the funds to the Account Servicer on the expected value date.
camt.057
694
B A
pacs
camt.057
camt.058
```

## H0695

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=695|PDF 695]] · [[camt.057#Perkiraan penerimaan|Perkiraan penerimaan]]

**High-Level message flow demonstrating the relationship of party roles between the payment message (pacs.008/pacs.009) and the Notification to Receive (camt.057)**

```text
High-Level message flow demonstrating the relationship of party roles between the
payment message (pacs.008/pacs.009) and the Notification to Receive (camt.057)
The Parties defined within the Notification to Receive (camt.0057)
provide advance information to the Account Servicer of information
included in the payment message. Noting a Debtor must always be
present in the camt.057 (it is mandatory in the pacs payment
message) but Debtor Agent may not be provided (Debtor Agent is
mandatory in the pacs..08 but not he pacs.009)
camt.053
pacs.002
camt.057
C A B
Camt.057
pacs camt.057 Party
Debtor
Debtor Agent
Creditor
Account Servicer Creditor Agent
Debtor Agent
Debtor
Account Owner
695
D
pacs
pacs.002
pacs
pacs.002
pacs
D
```

## H0696

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=696|PDF 696]] · [[camt.057#Siapa mengirim|Siapa mengirim]]

**Group Header**

```text
Group Header
696
```

## H0697

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=697|PDF 697]] · [[camt.057#Siapa mengirim|Siapa mengirim]]

**camt.057 Notification to Receive - Message Identification**

```text
camt.057 Notification to Receive - Message Identification
Each ISO 20022 cash management reporting message has a Message Identification element,
located in the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
The Message Identification in the Cash Management (camt) messages is equivalent to field 20
Transaction Reference Number of the MT 210 in the legacy MT Notice to Receive.
Group Header Message Identification
697
Min 1 – Max 1
```

## H0698

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=698|PDF 698]] · [[camt.057#Siapa mengirim|Siapa mengirim]]

**camt.057 Notification to Receive – Creation DateTime**

```text
camt.057 Notification to Receive – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
698
The camt.057 message Creation Date Time captures the date and time which the message was created.
Min 1 – Max 1
```

## H0699

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=699|PDF 699]] · [[camt.057#Siapa mengirim|Siapa mengirim]]

**camt.057 Notification to Receive – Message Sender**

```text
camt.057 Notification to Receive – Message Sender
The Notification to Receive Message Sender nested element provides details of the party that is sending the
message, where the Message Sender is different from the account owner.
Group Header Message Sender
Name
Postal Address
Identification
Contact Details
Min 0 – Max 1
699
Where Message Sender, Party is used the nested:
• Name
• Postal Address
• Identification
• Contact Details
May be used to capture information related to this party.
Where Message Sender, Agent is used the nested Financial Institution:
• BICFI
• Clearing System Member Identification
• LEI
May be used to capture information related to this Agent.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 1 – Max 1
Min 0 – Max 1
```

## H0700

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=700|PDF 700]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**Notification**

```text
Notification
700
```

## H0701

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=701|PDF 701]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**camt.057 Notification to Receive – Notification**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
camt.057 Notification to Receive – Notification
The Notification to Receive Notification element contains nested elements to provide further details on
the account notification such as the related parties, the expected amount to be received and value date
of the expected receipt.
Notification
Min 1 – Max 1
1
The Notification nested element Item can contain multiple Credits. Where there is
only one expected credit then only the Item element will contain the Item
Identification and the Amount.
701
Today the status of a camt.057 has no documented ISO 20022 reporting
process, to the Account Owner by the Account Servicer.
Generally, if the Account Servicer does not require notification the message
will be ignored.
```

## H0702

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=702|PDF 702]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**camt.057 Notification to Receive – Notification Identification**

```text
camt.057 Notification to Receive – Notification Identification
The Notification to Receive message Notification Identification provides a mandatory element to identify
the account notification.
Unique reference assigned by the account owner to
unambiguously identify the account notification. There is
no equivalent in the MT210. It is recommended that the
Message Identification is repeated for the Notice to
Receive Identification.
Min 1 – Max 1
Notification Identification
702
```

## H0703

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=703|PDF 703]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**camt.057 Notification to Receive - Account**

```text
camt.057 Notification to Receive - Account
The Notification to Receive message Account element provides nested elements to identify the account for
which the credit entry has been made. The following two mandatory elements are nested beneath Account.
Min 0 – Max 1
Min 1 – Max 1
703
An element which may either use an external ISO Cash Account
Type code or a proprietary code. It is used to identifier a particular
type of account.
A nested element which contains a Proxy Identifier together with the Proxy
Type represented by either use an external ISO Proxy Account Type code
or a proprietary code.
Account
Currency
The Currency for which the account is held. This is identified
using the three characters ISO currency code.
The Name of the Account, as Assigned by the servicing
institution.
Type
Name
Proxy
a unique Identification for the account, between the Account Servicer and
Account Owner. The element is further nested by choice of IBAN or Other to
capture the account.
Identification
Notification Account
```

## H0704

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=704|PDF 704]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**camt.057 Notification to Receive – Account Owner and Account Servicer**

```text
camt.057 Notification to Receive – Account Owner and Account Servicer
The Account Owner is the Creditor, and the Account Servicer is the Creditor Agent. They are static roles in
the camt.057 Notification to Receive.
The Account Owner must be identified either by the Party name and postal address or as an Agent using a
Financial Institution identification. The Account Servicer must be identified as an Agent by using the
Financial Institution identification.
Notification
Account Owner
Account Servicer
Min 0 – Max 1 Min 0 – Max 1
704
The Account Owner and the Account Servicer are the Creditor and Creditor
Agent respectively in a pacs.008 FI to FI Customer.
Where utilised, it is recommended to use the element at the Item level.
```

## H0705

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=705|PDF 705]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**camt.057 Notification to Receive – Related Account**

```text
camt.057 Notification to Receive – Related Account
The Notification to Receive message Related Account element allows the identification of a related parent
account for the account notification. For example sweeping, pooling or virtual account for which the notification
is produced can identify the parent account they hierarchically relate to.
In the context of a Notification to Receive this element provides little business value.
Min 0 – Max 1
Notification Related Account
When Related Account is utilized, like Account, the Identification and Currency
element become mandatory.
Additionally, the nested Type element, Name and nested Proxy element are optionally
available.
Min 1 – Max 1 Min 0 – Max 1
Min 0 – Max 1 Min 0 – Max 1 Min 0 – Max 1
Type
Identification
Currency
Name
Proxy
Related Account uses a variety of common elements described in more detail
within the Account section.
705
```

## H0706

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=706|PDF 706]] · [[camt.057#Apa yang diperkirakan|Apa yang diperkirakan]]

**camt.057 Notification to Receive – Total Amount and Expected Value Date**

```text
camt.057 Notification to Receive – Total Amount and Expected Value Date
The Notification to Receive message Total Amount provides the sum of all the amounts of all the Item
entries. Where utilised the Item element is a mandatory element which contains information about the
expected receipt. The Notification to Receive can contain multiple items. Expected Value Date is the date on
which the final receiving agent expects to receive the total amount.
Min 0 – Max 1
Notification Total Amount
The Expected Value Date takes the format YYYY-MM-DD
706
Notification Expected Date
Min 0 – Max 1
The Total Amount provides a control total where there are multiple credits
recorded within the Item element. The Total Amount element should not be
used where there is a single expected credit.
10
$
```

## H0707

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=707|PDF 707]] · [[camt.057#Dari siapa|Dari siapa]]

**camt.057 Notification to Receive – Debtor**

```text
camt.057 Notification to Receive – Debtor
The Notification to Receive message describes the Party or Agent
that owes the amount of money as the Debtor. The following
describes the Debtor nested Party elements in greater detail.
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
707
Notification to Receive Debtor
Party
U
```

## H0708

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=708|PDF 708]] · [[camt.057#Dari siapa|Dari siapa]]

**camt.057 Notification to Receive – Debtor**

```text
camt.057 Notification to Receive – Debtor
The Notification to Receive message describes the Party or Agent that
owes the amount of money as the Debtor. The following describes the
Debtor nested Agent elements in greater detail.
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
708
LEI Legal entity identifier of the
financial institution.
Notification to Receive Debtor
Agent
U
```

## H0709

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=709|PDF 709]] · [[camt.057#Dari siapa|Dari siapa]]

**camt.057 Notification to Receive – Debtor Agent and Intermediary Agent**

```text
camt.057 Notification to Receive – Debtor Agent and Intermediary Agent
The Debtor Agent element in the camt.057 Notification to Receive captures the Debtor Agent
of the payment i.e., the Financial Institution servicing an account for the Debtor.
The Debtor Agent and Intermediary Agent elements allow the Treasury function at the
Creditor Agent to chase up the actual payment if it fails to arrive at the scheduled time.
Notification
Debtor Agent
Creditor Agent
Min 0 – Max 1
Min 0 – Max 1
709
The Intermediary Agent element in the camt.057 Notification to Receive capture the
Intermediary agent between the Debtor Agent and the Account Servicer i.e. the Agent from
whom the Creditor Agent expects to receive the payment from.
The Debtor Agent and Intermediary Agent elements allow the Treasury function at the
Creditor Agent to chase up the actual payment if it fails to arrive at the scheduled time.
The Debtor Agent and Intermediary Agent elements allow the Account Servicing
Institution’s Treasury department to proactively follow up, as necessary, the actual payment if
it fails to arrive by an expected time.
```

## H0710

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=710|PDF 710]] · [[camt.057#Dari siapa|Dari siapa]]

**camt.057 Notification to Receive – Item**

```text
camt.057 Notification to Receive – Item
The Notification to Receive message mandatory Item element provides details of the expected amount on the
account serviced by the account servicer. There is no equivalent field in the legacy MT210 Notice to Receive.
Min 1 – Max *
Notification Item
Type
Identification
Currency
710
The various nested elements within the Item element are very useful in the case where
there are multiple credits. The Creditor Agent will be able to reconcile the incoming
receipts against the list of expected receipts detailed in the Item element and will be
check completeness of all expected receipts and identify any missing receipts.
A single occurrence of Item should be used unless bilaterally agreed.
```

## H0711

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=711|PDF 711]] · [[camt.057#Dari siapa|Dari siapa]]

**camt.057 Notification to Receive – Item**

```text
camt.057 Notification to Receive – Item
The Notification to Receive message mandatory Item element provides details of the expected amount on the
account serviced by the account servicer. There is no equivalent field in the legacy MT210 Notice to Receive.
Min 1 – Max *
Only the Identification and
Amount elements are mandatory.
Notification Item
Identification
Min 1 – Max 1
UETR
Min 0 – Max 1
Account
Min 0 – Max 1
Account
Owner
Min 0 – Max 1
Account
Servicer
Min 0 – Max 1
Related
Account
Min 0 – Max 1
Amount
Min 1 – Max 1
Expected
Value
Date
Min 0 – Max *
Debtor
Min 0 – Max 1
Debtor
Agent
Min 0 – Max 1
Intermediary
Agent
Min 0 – Max 1
Purpose
Min 0 – Max 1
711
End to End
Identification
Min 0 – Max 1
```

## H0712

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=712|PDF 712]] · [[camt.057#Nasabah, bank dan cover|Nasabah, bank dan cover]]

**Index of camt.057 Use Cases**

```text
Index of camt.057 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Notification to Receive multiple receipts
Use Case c.57.1.1 – Notification to Receive (camt.057) followed by Customer Credit Transfers (pacs.008)
Use Case c.57.1.2 – Notification to Receive (camt.057) followed by FI Credit Transfers (pacs.009)
Use Case c.57.1.3 – Notification to Receive (camt.057) where the receipt is settled by the cover method.
Use Case c.57.1.4 – Notification to Receive (camt.057) for a FI Credit Transfers cover (pacs.009 cov).
Notification to Receive (camt.057) for Securities related payment
Use Case c.57.SC.1 – from Corporate arising from Security trade
Use Case c.57.SC.2 – from Financial Institution arising from Security trade
712
U
```

## H0713

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=713|PDF 713]] · [[camt.057#Nasabah, bank dan cover|Nasabah, bank dan cover]]

**Notification to Receive (camt.057) followed by Customer Credit Transfers (pacs.008)**

**Cara membaca kasus** · Penerima mengabari C sebelum transfer nasabah datang. Keluarkan nilai dari proyeksi ketika sudah cocok dengan mutasi, agar dana tidak terhitung dua kali.

```text
Notification to Receive (camt.057) followed by Customer Credit Transfers
(pacs.008)
pacs.008
2
2
Debtor initiates a payment
instruction to the Debtor Agent (A).
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (C) using
Agents B as an intermediary.
Agent (B) processes the
payment on to the Creditor
Agent (C).
camt.053
pacs.008
Creditor is expecting to receive a
payment from the Debtor. As the
Account Owner sends a
Notification to Receive to Agent
C as Account Servicer.
A B
Use Case c.57.1.1
713
camt.057 C
5
Creditor Agent (C) as Account
Servicer sends and end of day
statement to Creditor as
Account Owner confirming
accounting entries.
5
3 4
1
1
3
4
```

## H0714

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=714|PDF 714]] · [[camt.057#Nasabah, bank dan cover|Nasabah, bank dan cover]]

**Notification to Receive (camt.057) followed by FI Credit Transfers (pacs.009)**

**Cara membaca kasus** · Pemilik berupa lembaga mengantisipasi transfer pacs.009. Periksa korelasi dengan rekening lembaga dan tanggal nilai yang diharapkan.

```text
Notification to Receive (camt.057) followed by FI Credit Transfers (pacs.009)
pacs.009
Debtor (A) initiates a serial payment
towards the Creditor Agent (C) using
Agents (B) as an intermediary.
Agent (B) processes the payment on
to the Creditor Agent (C).
camt.053
pacs.009
A B
Use Case c.57.1.2
714
camt.057 C
Creditor is expecting to receive a
payment from Debtor. As the
Account Owner sends a
Notification to Receive to Agent C
as Account Servicer.
4
4
Creditor Agent (C) as Account
Servicer sends and end of day
statement to Creditor as
Account Owner confirming
accounting entries.
1
1 2
2 3
3
4
```

## H0715

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=715|PDF 715]] · [[camt.057#Nasabah, bank dan cover|Nasabah, bank dan cover]]

**Notification to Receive (camt.057) where the receipt is settled by the cover method.**

**Cara membaca kasus** · Setelah menerima instruksi langsung, D mengirim pemberitahuan kepada C untuk mengantisipasi pendanaan. Bukti penerimaan sebenarnya tetap perlu dicari.

```text
Notification to Receive (camt.057) where the receipt is settled by the cover
method.
pacs.008
pacs.009 cov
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
Agent B processes the payment
on to Agent C
Agent C receives the payment and
credits the account of Agent D as
the Creditor, producing an end of
day account statement report. An
optional real time notifications e.g.
advice of credit may have also
been created at the time of the
credit posting.
A D
B C
Use Case c.57.1.3
715
1
1
Debtor initiates a payment
instruction to the Debtor Agent
Upon receipt of the pacs.008
advising settlement will occur
via a cover payment. Agent D
sends a Notification to
Receive to Agent C.
2b
2b
3
4
4
5
5
3
```

## H0716

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=716|PDF 716]] · [[camt.057#Nasabah, bank dan cover|Nasabah, bank dan cover]]

**Notification to Receive (camt.057) for a FI Credit Transfers cover (pacs.009 cov).**

**Cara membaca kasus** · B memberi tahu C atas nama D mengenai kredit yang diharapkan. Pihak pembuat notifikasi dan pemilik rekening yang akan dikredit berbeda.

```text
Notification to Receive (camt.057) for a FI Credit Transfers cover (pacs.009
cov).
pacs.008
pacs.009 cov
2a
Debtor Agent (A) initiates a payment
using the cover method towards the
Creditor Agent (D)
2a
In parallel the Debtor Agent (A)
initiates a covering payment to credit
the account of Agent (D) who become
the Creditor of the cover payment
(pacs.009 cov).
Agent B processes the cover payment
on to Agent E
Agent E processes the cover payment on to Agent
F.
A D
B C
Use Case c.57.1.4
716
1
1
Debtor initiates a payment
instruction to the Debtor Agent
Agent B also sends a notification to
receive on behalf of Agent D to notify
Agent C a credit is expect on their
account.
2b
2b
3b
3a
4
5
4
3b
E F
pacs.009 cov
pacs.009 cov
6
3a
Agent F processes the cover payment on to Agent
C.
5
Agent C receives the cover payment (as the
Creditor Agent) recognising they have also be
Notified they would receive this payment (by
camt.057) They apply value to Agent D.
6
```

## H0717

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=717|PDF 717]] · [[camt.057#Efek|Efek]]

**Notification to Receive (camt.057) for Securities related payment from Corporate arising from Security trade**

**Cara membaca kasus** · Dalam transaksi efek dengan pembayaran dari perusahaan, gunakan informasi perdagangan dari manajer investasi untuk membantu kustodian menemukan setoran yang tepat.

```text
Notification to Receive (camt.057) for Securities related payment from
Corporate arising from Security trade
As a pre-requisite the Creditor
(A), the investment manager
provides the Creditor Agent (B),
the custodian a copy of the
Security Trade for reporting
purposes.
The Creditor who is an investment manager (Agent A) expects to receive a payment to their own account with
the Creditor Agent who is a custodian (Agent B) from a corporate as a result of a Security Trade.
A
717
camt.057 2
Use Case c.57.SC.1
Creditor (A), the investment
manager sends a Notification to
Receive (camt.057) to Creditor
Agent (B), the custodian.
Security Trade
Message
B
ST
2
3
ST
Investment
Manager Custodian
camt.053
camt.054
4
Creditor Agent (B), the custodian
provides a credit notification
(camt.054) in addition to an account
statement (camt.053) to the Creditor
(A), the investment manager.
4
Creditor Agent (B), the custodian
credits the account of Creditor (A) the
investment manager upon receipt.
3
pacs.008
C
pain.001
pacs.002 pain.002
```

## H0718

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=718|PDF 718]] · [[camt.057#Efek|Efek]]

**Notification to Receive (camt.057) for Securities related payment from Financial Institution arising from Security trade**

**Cara membaca kasus** · Dalam variasi pembayaran dari lembaga keuangan, bandingkan jenis transfer kas dengan h.717. Kustodian tetap perlu mencocokkan transaksi efek.

```text
Notification to Receive (camt.057) for Securities related payment from Financial
Institution arising from Security trade
As a pre-requisite the Creditor
(A), the investment manager
provides the Creditor Agent (B),
the custodian a copy of the
Security Trade for reporting
purposes.
pacs.009
The Creditor who is an investment manager (Agent A) expects to receive a payment to their own account with
the Creditor Agent who is a custodian (Agent B) from a financial institution as a result of a Security Trade.
C A
718
camt.057 2
Use Case c.57.SC.2
Creditor (A), the investment
manager sends a Notification to
Receive (camt.057) to Creditor
Agent (B), the custodian.
pacs.009
Security Trade
Message
B pacs.002
ST
2
3
ST
Investment
Manager Custodian
camt.053
camt.054
4
Creditor Agent (B), the custodian
provides a credit notification
(camt.054) in addition to an account
statement (camt.053) to the Creditor
(A), the investment manager.
4
pacs.002
Creditor Agent (B), the custodian
credits the account of Creditor (A) the
investment manager upon receipt.
3
```
