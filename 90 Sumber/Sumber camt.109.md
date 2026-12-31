---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 978
halaman_akhir: 997
msg_def: "camt.109.001.01"
biz_svc: "swift.cbprplus.04"
---

# Sumber camt.109

Kembali ke [[camt.109]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0978

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=978|PDF 978]] · [[camt.109#Laporan tindakan|Laporan tindakan]]

**camt.109**

```text
camt.109
Cheque Cancellation or Stop Report
978
```

## H0979

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=979|PDF 979]] · [[camt.109#Laporan tindakan|Laporan tindakan]]

**camt.109 Cheque Cancellation or Stop Report**

```text
camt.109 Cheque Cancellation or Stop Report
camt.109
Group Header
Cheque
The Cheque Cancellation or Stop Report message is
sent by the drawee agent (on which a cheque is
drawn) to the drawer agent, or the agent acting on
behalf of the drawer agent, to indicate what actions
have been taken in attempting to cancel the
presentment and/or stop the payment of the cheque
referred to in the message.
979
The Cheque Cancelation or Stop Request is restricted to a single
cheque per InterAct message.
```

## H0980

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=980|PDF 980]] · [[camt.109#Laporan tindakan|Laporan tindakan]]

**High-Level Flows of Cheque Cancellation or Stop Report (camt.109)**

```text
High-Level Flows of Cheque Cancellation or Stop Report (camt.109)
The Agent B (Drawee Agent) sends a ChequeCancelationOrStopReport message to Agent A (the Drawer Agent).
The ChequeCancelationOrStopReport message reports the outcome of a Cheque Cancellation or Stop Request.
A B
980 CBPR+ Workshop – June 21,22,23 2022
camt.107
Drawer Agent Drawee Agent
camt.108
camt.109
```

## H0981

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=981|PDF 981]] · [[camt.109#Identitas jawaban|Identitas jawaban]]

**Group Header**

```text
Group Header
981
```

## H0982

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=982|PDF 982]] · [[camt.109#Identitas jawaban|Identitas jawaban]]

**camt.109 Cheque Cancellation or Stop Report - Message Identification**

```text
camt.109 Cheque Cancellation or Stop Report - Message Identification
Each ISO 20022 cash management message has a Message Identification element, located in
the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Cash Management (camt) messages the Message Identification has no exact equivalent in
the legacy MT Advice of Cheque message. However, the Sender’s Reference (Field 20) could be
considered a similar comparison.
Group Header Message Identification
982
```

## H0983

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=983|PDF 983]] · [[camt.109#Identitas jawaban|Identitas jawaban]]

**camt.109 Cheque Cancellation or Stop Report – Creation DateTime**

```text
camt.109 Cheque Cancellation or Stop Report – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
983
```

## H0984

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=984|PDF 984]] · [[camt.109#Identitas jawaban|Identitas jawaban]]

**camt.109 Cheque Cancellation or Stop Report – Number Of Cheques**

```text
camt.109 Cheque Cancellation or Stop Report – Number Of Cheques
Group Header Number Of Cheques
984
The number of Cheques in CBPR+ cheque payment usage guidelines is fixed to 1.
12,000
```

## H0985

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=985|PDF 985]] · [[camt.109#Identitas jawaban|Identitas jawaban]]

**Cheque**

```text
Cheque
985
```

## H0986

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=986|PDF 986]] · [[camt.109#Identitas jawaban|Identitas jawaban]]

**camt.109 Cheque Cancellation or Stop Report – Cheque**

```text
camt.109 Cheque Cancellation or Stop Report – Cheque
Cheque
986
This Cheque element has been restricted to one cheque occurrence.
The Cheque Cancellation or Stop Report Cheque nested element specifies the details of the Cheque.
Min 1 – Max 1
12,000
```

## H0987

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=987|PDF 987]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Instruction Identification**

```text
camt.109 Cheque Cancellation or Stop Report – Instruction Identification
Cheque Instruction Identification
987
Point to point reference that can be used between the Drawee Agent providing
the Cheque Cancellation or Stop Report and the Drawee Agent (Agent receiving
this message) to refer to the individual instruction.
The Cheque Cancellation or Stop Report Instruction Identification provides an optional element to
identify unambiguously the instruction
Min 0 – Max 1
```

## H0988

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=988|PDF 988]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Original Instruction Identification**

```text
camt.109 Cheque Cancellation or Stop Report – Original Instruction Identification
Cheque Original Instruction Identification
988
Point to point reference that can be used to identify the original Cheque
Cancellation or Stop Request between the Agent instructing the Cheque
Presentment Notification and the Drawee Agent (Agent receiving the request
message) to refer to the individual request.
The Cheque Cancellation or Stop Request Original Instruction Identification provides an optional
element to identify unambiguously the original instruction
Min 1 – Max 1
```

## H0989

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=989|PDF 989]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Cheque Number**

```text
camt.109 Cheque Cancellation or Stop Report – Cheque Number
Cheque Cheque Number
989
Unique and unambiguous number for the cheque as assigned by the Drawee
Agent. This cheque number is often found as part of the Magnetic Ink Character
Recognition (MICR) encoding at the bottom of a cheque
The Cheque Cancellation or Stop Request Cheque Number provides a mandatory element to identify
unambiguously the Cheque.
Min 1 – Max 1
```

## H0990

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=990|PDF 990]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Issue Date and Stale Date**

```text
camt.109 Cheque Cancellation or Stop Report – Issue Date and Stale Date
Cheque
990
The Issue Date is a mandatory element, and represents the date when the cheque was
issued by the payer, or on behalf of the payer
The Stale Date is an optional element and represents the date after which a cheque is no
longer valid. The validity period of a cheque is calculated from the issue date on the face
of the cheque. The period may be indicated on the face of the cheque itself such as "Valid
for 90 days” or may be determined in accordance with domestic banking practice.
Not all countries will have a validity period.
Min 1 – Max 1
10
Min 0 – Max 1
10
The Cheque Cancellation or Stop Report has several element to capture a Date related to the cheque.
Issue Date
Stale Date
```

## H0991

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=991|PDF 991]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Amount and Value Date**

```text
camt.109 Cheque Cancellation or Stop Report – Amount and Value Date
991
The Effective Date is an optional element, it is used to capture the original Value Date
(as provided in the camt.107), where different to the original Issue Date, i.e., represents a
date on the cheque in the future. The cheque Value Date describes the date in which the
cheque amount becomes available to be deposited on the payee account.
10
Min 0 – Max 1
Cheque
Value Date Date
Amount
A mandated currency Amount of the cheque to be paid to the payee.
Min 1 – Max 1
£ $
¥
```

## H0992

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=992|PDF 992]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Drawer Agent and Drawer Agent Account**

```text
camt.109 Cheque Cancellation or Stop Report – Drawer Agent and Drawer Agent Account
992
The Cheque Cancellation or Stop Request Drawer Agent optionally captures the Agent who the cheque
has been drawn on. This Agent is typically also the Agent from who the Cheque Presentment Notification
is sent to the Drawee Agent.
Cheque
Drawer Agent
Drawer Agent Account
Min 0 – Max 1
12,000
The Drawer Agent and Drawer Account elements where present should match that of the original
camt.107 Cheque Presentment Notification.
The Drawer Agent Account optionally captures the Drawer Agent’s Account with the Drawee Agent
and who would receive an order the pay the cheque upon presentment.
DRAWEE AGENT ID
DRAWER AGENT ACCOUNT 1234
```

## H0993

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=993|PDF 993]] · [[camt.109#Korelasi tiga pesan|Korelasi tiga pesan]]

**camt.109 Cheque Cancellation or Stop Report – Payee**

```text
camt.109 Cheque Cancellation or Stop Report – Payee
Cheque Payee
993
The Cheque Cancellation or Stop Request Payee captures the party
that should receive an amount of money as specified in the cheque.
The Payee sub-element describe the Payee in greater detail.
Min 0 – Max 1
Country of
Residence
Optional element to
capture the Payee’s ISO
country code of residence
Identification
Nested element capturing the
various types of identifiers for
the party e.g. BIC, LEI etc.
Postal
Address
Nested element capturing either
structured or hybrid Payee address
details
Name Mandatory Name
Payee
The Payee element where present should match that of the original camt.107
Cheque Presentment Notification.
U
```

## H0994

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=994|PDF 994]] · [[camt.109#Hasil|Hasil]]

**camt.109 Cheque Cancellation or Stop Report – Cheque Cancellation or Stop Reason**

```text
the Originator element helps identify the party who request the cheque cancellation or stop request.
Where used this party would typically be the Payer of the cheque.
the Status is mandatory and represented by an embedded status Code choice ( )
REJT (Rejected) or ACCP (Accepted)
the Additional Information element may also be included to provide further details on the
cancellation or stop reason.
camt.109 Cheque Cancellation or Stop Report – Cheque Cancellation or Stop Reason
The Cheque Cancellation or Stop Request Cheque Cancellation or Stop Reason nested element captures
information associated with the reason for the Cheque Cancellation or Stop request.
Additional Information
Min 1 – Max 1
994
Cheque Cheque Cancellation or Stop Reason
Min 0 – Max 2
Originator
Reason
!
Min 0 – Max 1
Min 1 – Max 1
Note where Status code REJT is used additional information must be
provided to describe the reason for the rejection.
```

## H0995

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=995|PDF 995]] · [[camt.109#Membandingkan hasil|Membandingkan hasil]]

**Index of camt.109 Use Cases**

```text
Index of camt.109 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution to Customer Credit Transfer
Use Case c.109.1 – High-Level Drawer Agent Cheque Cancellation or Stop request as a result of a lost cheque
Use Case c.109.2 – High-Level Drawer Agent Cheque Cancellation or Stop request upon request of the Payer customer.
995
```

## H0996

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=996|PDF 996]] · [[camt.109#Membandingkan hasil|Membandingkan hasil]]

**High-Level Drawer Agent Cheque Cancellation or Stop report as a result of a lost cheque.**

**Cara membaca kasus** · Bank tertarik menerima permintaan atas cek hilang dan mengonfirmasi tindakan kepada bank penarik. Catat hasil pada cek yang benar.

```text
High-Level Drawer Agent Cheque Cancellation or Stop report as a result of a
lost cheque.
Drawee Agent (B) reports to the
Drawer Agent (A) that the Cheque
Cancellation or Stop request has
been accepted.
A
B C
Use Case c.109.1.1
996
12,000
1
1
See use case c.108.1.1 for an example the Cheque
Cancellation or Stop Request
Drawer
Drawee
Payer Payee
```

## H0997

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=997|PDF 997]] · [[camt.109#Membandingkan hasil|Membandingkan hasil]]

**High-Level Drawer Agent Cheque Cancellation or Stop report upon request of the Payer customer.**

**Cara membaca kasus** · Bank tertarik menolak karena cek sudah diajukan dan dibayar. Simpan REJT dengan keterangan tambahan yang menjelaskan penyebabnya.

```text
High-Level Drawer Agent Cheque Cancellation or Stop report upon request of
the Payer customer.
Drawee Agent (B) reports to the
Drawer Agent (A) that the Cheque
Cancellation or Stop request has
been rejected. Additional Information
is provided to explain that the cheque
has already been presented and paid.
A
B C
Use Case c.109.1.2
997
12,000
1
12,000
1
See use case c.108.1.2 for an example the Cheque
Cancellation or Stop Request
Drawer
Drawee
Payer Payee
```
