---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 958
halaman_akhir: 977
msg_def: "camt.108.001.01"
biz_svc: "swift.cbprplus.03"
---

# Sumber camt.108

Kembali ke [[camt.108]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0958

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=958|PDF 958]] · [[camt.108#Permintaan|Permintaan]]

**camt.108**

```text
camt.108
Cheque Cancellation or Stop Request
958
```

## H0959

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=959|PDF 959]] · [[camt.108#Permintaan|Permintaan]]

**camt.108 Cheque Cancellation or Stop Request**

```text
camt.108 Cheque Cancellation or Stop Request
camt.108
Group Header
Cheque
The Cheque Cancellation Or Stop Request message
is sent by a drawer bank, or a bank acting on behalf of
the drawer bank, to the agent on which a cheque has
been drawn (the drawee bank) to request for the
cancellation of the presentment and/or stop the
payment of the cheque referred to in the message.
959
The Cheque Cancelation or Stop Report is restricted to a single
cheque per InterAct message.
```

## H0960

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=960|PDF 960]] · [[camt.108#Permintaan|Permintaan]]

**High-Level Flows of Cheque Cancellation or Stop Request (camt.108)**

```text
High-Level Flows of Cheque Cancellation or Stop Request (camt.108)
The Agent A (Drawer Agent) sends a ChequeCancelationOrStopRequest message to Agent B (the Drawee Agent).
The ChequeCancelationOrStopReques message requests the drawee agent to place a stop (refusal to settle) upon
presentment of the cheque, effectively canceling the issued cheque.
A B
960 CBPR+ Workshop – June 21,22,23 2022
camt.107
Drawer Agent Drawee Agent
camt.108
camt.109
```

## H0961

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=961|PDF 961]] · [[camt.108#Identifikasi awal|Identifikasi awal]]

**Group Header**

```text
Group Header
961
```

## H0962

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=962|PDF 962]] · [[camt.108#Identifikasi awal|Identifikasi awal]]

**camt.108 Cheque Cancellation or Stop Request - Message Identification**

```text
camt.108 Cheque Cancellation or Stop Request - Message Identification
Each ISO 20022 cash management message has a Message Identification element, located in
the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Cash Management (camt) messages the Message Identification has no exact equivalent in
the legacy MT Advice of Cheque message. However, the Sender’s Reference (Field 20) could be
considered a similar comparison.
Group Header Message Identification
962
```

## H0963

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=963|PDF 963]] · [[camt.108#Identifikasi awal|Identifikasi awal]]

**camt.108 Cheque Cancellation or Stop Request – Creation DateTime**

```text
camt.108 Cheque Cancellation or Stop Request – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
963
```

## H0964

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=964|PDF 964]] · [[camt.108#Identifikasi awal|Identifikasi awal]]

**camt.108 Cheque Cancellation or Stop Request – Number Of Cheques**

```text
camt.108 Cheque Cancellation or Stop Request – Number Of Cheques
Group Header Number Of Cheques
964
The number of Cheques in CBPR+ cheque payment usage guidelines is fixed to 1.
12,000
```

## H0965

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=965|PDF 965]] · [[camt.108#Identifikasi awal|Identifikasi awal]]

**Cheque**

```text
Cheque
965
```

## H0966

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=966|PDF 966]] · [[camt.108#Identifikasi awal|Identifikasi awal]]

**camt.108 Cheque Cancellation or Stop Request – Cheque**

```text
camt.108 Cheque Cancellation or Stop Request – Cheque
Cheque
966
This Cheque element has been restricted to one cheque occurrence.
The Cheque Cancellation or Stop Request Cheque nested element specifies the details of the Cheque.
Min 1 – Max 1
12,000
```

## H0967

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=967|PDF 967]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request – Instruction Identification**

```text
camt.108 Cheque Cancellation or Stop Request – Instruction Identification
Cheque Instruction Identification
967
Point to point reference that can be used between the Agent instructing the
Cheque Cancellation or Stop Request and the Drawee Agent (Agent receiving
this message) to refer to the individual instruction.
The Cheque Cancellation or Stop Request Instruction Identification provides an optional element to
identify unambiguously the instruction
Min 0 – Max 1
```

## H0968

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=968|PDF 968]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request – Original Instruction Identification**

```text
camt.108 Cheque Cancellation or Stop Request – Original Instruction Identification
Cheque Original Instruction Identification
968
Point to point reference that can be used to identify the original Cheque
Presentment Notification between the Agent instructing the Cheque Presentment
Notification and the Drawee Agent (Agent receiving this message) to refer to the
individual instruction.
The Cheque Cancellation or Stop Request Original Instruction Identification provides an optional
element to identify unambiguously the original instruction
Min 1 – Max 1
```

## H0969

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=969|PDF 969]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request – Cheque Number**

```text
camt.108 Cheque Cancellation or Stop Request – Cheque Number
Cheque Cheque Number
969
Unique and unambiguous number for the cheque as assigned by the Drawee
Agent. This cheque number is often found as part of the Magnetic Ink Character
Recognition (MICR) encoding at the bottom of a cheque
The Cheque Cancellation or Stop Request Cheque Number provides a mandatory element to identify
unambiguously the Cheque.
Min 1 – Max 1
```

## H0970

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=970|PDF 970]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request – Issue Date and Stale Date**

```text
camt.108 Cheque Cancellation or Stop Request – Issue Date and Stale Date
Cheque
970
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
The Cheque Cancellation or Stop Request has several element to capture a Date related to the cheque.
Issue Date
Stale Date
```

## H0971

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=971|PDF 971]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request – Amount and Value Date**

```text
camt.108 Cheque Cancellation or Stop Request – Amount and Value Date
971
10
Min 0 – Max 1
Cheque
Value Date Date
Amount
A mandated currency Amount of the cheque to be paid to the payee.
Min 1 – Max 1
£ $
¥
The Effective Date is an optional element, it is used to capture the original Value Date
(as provided in the camt.107), where different to the original Issue Date, i.e., represents a
date on the cheque in the future. The cheque Value Date describes the date in which the
cheque amount becomes available to be deposited on the payee account.
```

## H0972

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=972|PDF 972]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request– Drawer Agent and Drawer Agent Account**

```text
camt.108 Cheque Cancellation or Stop Request– Drawer Agent and Drawer Agent Account
972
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

## H0973

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=973|PDF 973]] · [[camt.108#Menghindari salah sasaran|Menghindari salah sasaran]]

**camt.108 Cheque Cancellation or Stop Request – Payee**

```text
camt.108 Cheque Cancellation or Stop Request – Payee
Cheque Payee
973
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

## H0974

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=974|PDF 974]] · [[camt.108#Siapa meminta|Siapa meminta]]

**camt.108 Cheque Cancellation or Stop Request – Cheque Cancellation or Stop**

```text
the Originator element is a embedded code choice that helps identify the party who request the
cheque cancellation or stop request. Where used this party would typically be the Payer (code PAYR)
of the cheque.
the Status is mandatory and represented by an embedded CBPR+ Cancellation Code choice ( )
the Additional Information element may also be included to provide further details on the
cancellation or stop reason.
camt.108 Cheque Cancellation or Stop Request – Cheque Cancellation or Stop
The Cheque Cancellation or Stop Request Cheque Cancellation or Stop Reason nested element captures
information associated with the reason for the Cheque Cancellation or Stop request.
Additional Information
Min 1 – Max 1
974
Cheque Cheque Cancellation or Stop Reason
Min 0 – Max 2
Originator
Status
?
Min 0 – Max 1
Note where Reason code NARR is used additional information must be
provided to describe the reason for the Cheque Cancellation or Stop
request.
Min 1 – Max 1
```

## H0975

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=975|PDF 975]] · [[camt.108#Hilang atau diminta pemilik|Hilang atau diminta pemilik]]

**Index of camt.108 Use Cases**

```text
Index of camt.108 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution to Customer Credit Transfer
Use Case c.108.1 – High-Level Drawer Agent Cheque Cancellation or Stop request as a result of a lost cheque
Use Case c.108.2 – High-Level Drawer Agent Cheque Cancellation or Stop request upon request of the Payer customer.
975
```

## H0976

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=976|PDF 976]] · [[camt.108#Hilang atau diminta pemilik|Hilang atau diminta pemilik]]

**High-Level Drawer Agent Cheque Cancellation or Stop request as a result of a lost cheque.**

**Cara membaca kasus** · Cek hilang. Bank penarik meminta penghentian di bank tertarik. Catat waktu permintaan dan nomor instrumen untuk mencocokkan jawaban h.996.

```text
High-Level Drawer Agent Cheque Cancellation or Stop request as a result of a
lost cheque.
1
1
Payer instructs the Drawer
Agent they wish to cancel or
stop a previously issued
cheque, as the Payee informs
them the cheque has been lost.
Drawee Agent (B) match the request
to the previous Cheque Presentment
Notification (camt.107). As the
cheque has not been presented the
status record is identified as not to be
paid if presented, as a result of a
cancellation/stop request. This is
reported back to the Drawer Agent
(A) as accepted.
A
B C
Use Case c.108.1.1
976
12,000
2
Drawer Agent (A) issues a
cheque cancellation or stop
request to the Drawee Agent (B)
with reason code LOST
2
3
3
See use case c.109.1.1 for an example the Cheque
Cancellation or Stop Report
Drawer
Drawee
Payer Payee
```

## H0977

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=977|PDF 977]] · [[camt.108#Hilang atau diminta pemilik|Hilang atau diminta pemilik]]

**High-Level Drawer Agent Cheque Cancellation or Stop request upon request of the Payer customer.**

**Cara membaca kasus** · Pembayar sendiri meminta penghentian. Permintaan harus ditelusuri ke cek asli dan dibandingkan dengan waktu cek dibayar, lihat h.997.

```text
High-Level Drawer Agent Cheque Cancellation or Stop request upon request
of the Payer customer.
1
1
Payer instructs the Drawer
Agent they wish to cancel or
stop a previously issued
cheque, as the Payer informs
them they no longer wish to
honour the cheque.
Drawee Agent (B) match the request
to the previous Cheque Presentment
Notification (camt.107). As the
cheque has already been presented
and paid the cancellation/stop
request can not be executed. This is
reported back to the Drawer Agent
(A) as rejected with additional
information to explain the cheque has
already been paid.
A
B C
Use Case c.108.1.2
977
12,000
2
Drawer Agent (A) issues a
cheque cancellation or stop
request to the Drawee Agent (B)
with reason code CUST
2
3
3
12,000
See use case c.109.1.2 for an example the
Cheque Cancellation or Stop Report
Drawer
Drawee
Payer Payee
```
