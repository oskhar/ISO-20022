---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 998
halaman_akhir: 1014
msg_def: "admi.024.001.01"
biz_svc: "swift.cbprplus.02"
---

# Sumber admi.024

Kembali ke [[admi.024]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0998

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=998|PDF 998]] · [[admi.024#Korespondensi satu arah|Korespondensi satu arah]]

**Administration (admi) messages**

```text
Administration (admi) messages
998
```

## H0999

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=999|PDF 999]] · [[admi.024#Korespondensi satu arah|Korespondensi satu arah]]

**admi.024**

```text
admi.024
Notification of Correspondence
999
```

## H1000

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1000|PDF 1000]] · [[admi.024#Korespondensi satu arah|Korespondensi satu arah]]

**admi.024 Notification of Correspondence**

```text
admi.024 Notification of Correspondence
admi.024
Group Header
Notification Data
The Notification Of Correspondence message is sent
by the sender to the receiver to notify them of an
event or information that impacts both parties.
1000
The Notification of Correspondence is a one-way point-to-point
communication.
This message should not be used for any form of Investigation.
```

## H1001

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1001|PDF 1001]] · [[admi.024#Korespondensi satu arah|Korespondensi satu arah]]

**High-Level Notification of Correspondence (admi.024)**

```text
The Notification Of Correspondence message is sent by Agent A to Agent B to notify them of an event or information
where Agent A, as the sender, expects no response from Agent B, the receiver
A B
1001
High-Level Notification of Correspondence (admi.024) admi.024
admi.024
```

## H1002

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1002|PDF 1002]] · [[admi.024#Pengalamatan|Pengalamatan]]

**Group Header**

```text
Group Header
1002
```

## H1003

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1003|PDF 1003]] · [[admi.024#Pengalamatan|Pengalamatan]]

**admi.024 Notification of Correspondence - Message Identification**

```text
admi.024 Notification of Correspondence - Message Identification
Group Header Message Identification
1003
The admi.024 message has a Message Identification element, located in the Group Header.
This 35-character identifier is a point-to-point reference used to unambiguously identify the
message.
Min 1 – Max 1
```

## H1004

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1004|PDF 1004]] · [[admi.024#Pengalamatan|Pengalamatan]]

**admi.024 Notification of Correspondence - DateTime**

```text
admi.024 Notification of Correspondence - DateTime
CBPR+ Usage Guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Date Time
1004
The admi.024 message Creation Date captures the date and time on which the message was created.
Min 1 – Max 1
```

## H1005

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1005|PDF 1005]] · [[admi.024#Pengalamatan|Pengalamatan]]

**admi.024 Notification of Correspondence – Sender**

```text
admi.024 Notification of Correspondence – Sender
The admin.024 Notification of Correspondence Sender element identifies the BIC of the Agent which created
the notification.
Min 1 – Max 1
Sender
1005
This nested Agent element uses Financial Institution Identification to identify a Financial
Institution by their BICFI
Financial Institution Identifier
Agent
```

## H1006

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1006|PDF 1006]] · [[admi.024#Pengalamatan|Pengalamatan]]

**admi.024 Notification of Correspondence – Receiver**

```text
admi.024 Notification of Correspondence – Receiver
The admin.024 Notification of Correspondence Receiver element identifies the BIC of the Agent which will
consume the Notification.
Min 1 – Max 1
1006
This nested Agent element uses Financial Institution Identification to identify a Financial
Institution by their BICFI
Receiver
Financial Institution Identifier
Agent
```

## H1007

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1007|PDF 1007]] · [[admi.024#Jenis informasi|Jenis informasi]]

**Notification Data**

```text
Notification Data
1007
```

## H1008

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1008|PDF 1008]] · [[admi.024#Jenis informasi|Jenis informasi]]

**admi.024 Notification of Correspondence – Sender Notification Identification**

```text
admi.024 Notification of Correspondence – Sender Notification Identification
1008
Notification Data
Sender Notification Identification
The admi.024 message has a Sender Notification Identification element, located in the
Notification Data. This 35-character identifier is a point-to-point reference used to unambiguously
identify the notification.
Min 1 – Max 1
```

## H1009

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1009|PDF 1009]] · [[admi.024#Jenis informasi|Jenis informasi]]

**admi.024 Notification of Correspondence – Notification Type**

```text
The Notification Type nested element within the admi.024 message captures the reason for the notification,
which uses an externalised ISO NotificationType1code.
The externalised NotificationType code set is used to capture the nature of the notification
e.g., CUHO Currency Holiday, which allows the Receiver to direct the Notification to the
correct place within their organization, and who, in turn, can consume the information and
take any necessary action.
admi.024 Notification of Correspondence – Notification Type
Min 1 – Max 1
1009
Notification Data
Notification Type
10
HOLIDAY
```

## H1010

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1010|PDF 1010]] · [[admi.024#Jenis informasi|Jenis informasi]]

**admi.024 Notification of Correspondence – Notification Type**

```text
admi.024 Notification of Correspondence – Notification Type
1010 1010
Code Name ISO Definition High-Level Use Case
ADDR ChangeOfAddress Notification of a change of address Sent by an Agent to provide change of address information.
ATAC AccountTermsAndConditions
Notification of new or amended terms and conditions for
an account.
Sent by an Agent to provide information related to a change of account terms
and conditions
COUP ContactDetailsUpdate Notification of new or amended contact details. Sent by an Agent to either provide or update their existing contact details
CUHO CurrencyHoliday Notification of a currency holiday. Sent by an Agent to either provide, update or retract
INFO InformationSharing Sharing of information
Sent by an Agent to share general information with the Receiving Agent.
Sent by an Agent to share general information with the Receiving Agent where
no other code applies
MERG AdviceOfMerger Notification of a merger and any associated changes Sent by an Agent to notify the receiving Agent to a merger or acquisition
OPEN
Change of bank branch
opening hours
Notification of a change to opening hours
Sent by an Agent to notify the receiving Agent of a change to payment cut off
time or branch operating hours.
SSIS
Standing Settlement
Instructions Update
Notification of a change to Standing Settlement
Instructions (SSIs)
Sent by an Agent to share updated Standing Settlement Instructions with the
receiving Agent.
SUSP Suspension Notification of a process suspension due to an incident.
Sent by an Agent to notify the receiver that a system disruption has caused a
suspension of a service.
SYST System Access Request Request for access to a system
Sent by an Agent to notify the receiving Agent of a request to gain access to
their system.
TERM ServiceTermination
Notification of termination of a service, such as an account
closure
Sent by an Agent to notify the receiving Agent of the termination of a Product
or Service.
INCH IndustryChanges Notification of any pertinent industry or market changes. Sent by an Agent to notify the receiving Agent of industry or market changes
affecting payment processing, such as the adoption of IBAN in a jurisdiction or
the inclusion of new territories in SEPA.
Definitions and High-Level Use Cases
Notification Data
Notification Type
```

## H1011

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1011|PDF 1011]] · [[admi.024#Narasi|Narasi]]

**admi.024 Notification of Correspondence – Notification Narrative**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
admi.024 Notification of Correspondence – Notification Narrative
The Notification of Correspondence Notification Narrative element optionally captures the
correspondence detail, i.e., the information the sender of this message wishes to share with the receiver.
Each occurrence of Notification Narrative allows up to 2,000 characters
and may be repeated up to 3 times (i.e., allows information to continue into
the next occurrence), therefore allowing to capture up to 6,000 characters
of narrative notification detail.
Notification Data
Min 1 – Max 3
1011
Notification Narrative
```

## H1012

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1012|PDF 1012]] · [[admi.024#Kalender|Kalender]]

**Index of admi.024 Use Cases**

```text
Index of admi.024 Use Cases
Use cases should be considered as a principal example whereby use cases may be cross-referenced e.g. a use case involving a
Market Infrastructure can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution Customer Direct Debit
Use Case a.24.1.1 – High-Level Notification of Correspondence (admi.024)
1012
```

## H1013

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1013|PDF 1013]] · [[admi.024#Kalender|Kalender]]

**High-Level Notification of Correspondence (admi.024)**

**Cara membaca kasus** · Koresponden memberi tahu bank lain tentang libur mata uang. Arahkan ke pengelola kalender dan periksa dampak pembayaran terjadwal sebelum menerapkan perubahan.

```text
High-Level Notification of Correspondence (admi.024)
admi.024
Agent A, as the currency correspondent
of Agent B, sends them a Notification of
Correspondence to make them aware of
an upcoming currency holiday.
1
B A
Use Case a.24.1.1
1013
1
```

## H1014

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=1014|PDF 1014]] · [[admi.024#Kalender|Kalender]]

**Swift · Penutup**

```text
www.swift.com
```
