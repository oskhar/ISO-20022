---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 937
halaman_akhir: 957
msg_def: "camt.107.001.01"
biz_svc: "swift.cbprplus.03"
---

# Sumber camt.107

Kembali ke [[camt.107]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0937

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=937|PDF 937]] · [[camt.107#Arah informasi|Arah informasi]]

**Cheque - Messages index**

```text
camt.107 – Cheque Presentment Notification
camt.108 - Cheque Cancellation or Stop Request
camt.109 – Cheque Cancellation or Stop Report
Cheque - Messages index
937
```

## H0938

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=938|PDF 938]] · [[camt.107#Arah informasi|Arah informasi]]

**camt.107**

```text
camt.107
Cheque Presentment Notification
938
```

## H0939

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=939|PDF 939]] · [[camt.107#Arah informasi|Arah informasi]]

**camt.107 Cheque Presentment Notification**

```text
camt.107 Cheque Presentment Notification
camt.107
Group Header
Cheque
The ChequePresentmentNotification message is sent
by a drawer bank, or a bank acting on behalf of the
drawer bank to the bank on which a cheque has been
drawn (the drawee bank).
It is used to advise the drawee bank, or confirm to an
enquiring bank, the details concerning the cheque
referred to in the message.
939
The Cheque Presentment Notification is restricted to a single cheque
per InterAct message.
```

## H0940

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=940|PDF 940]] · [[camt.107#Arah informasi|Arah informasi]]

**High-Level Flows of Cheque Presentment Notification (camt.107)**

```text
High-Level Flows of Cheque Presentment Notification (camt.107)
The Agent A (drawer agent) sends a ChequePresentmentNotification message to Agent B (the drawee agent).
The ChequePresentmentNotification message informs the drawee agent about the cheque submission.
The notification message facilitates the drawee agent to follow up the cheque submission and relevant business process.
A B
940 CBPR+ Workshop – June 21,22,23 2022
camt.107
Drawer Agent Drawee Agent
```

## H0941

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=941|PDF 941]] · [[camt.107#Satu cek|Satu cek]]

**Group Header**

```text
Group Header
941
```

## H0942

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=942|PDF 942]] · [[camt.107#Satu cek|Satu cek]]

**camt.107 Cheque Presentment Notification - Message Identification**

```text
camt.107 Cheque Presentment Notification - Message Identification
Each ISO 20022 cash management message has a Message Identification element, located in
the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Cash Management (camt) messages the Message Identification has no exact equivalent in
the legacy MT Advice of Cheque message. However, the Sender’s Reference (Field 20) could be
considered a similar comparison.
Group Header Message Identification
942
```

## H0943

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=943|PDF 943]] · [[camt.107#Satu cek|Satu cek]]

**camt.107 Cheque Presentment Notification – Creation DateTime**

```text
camt.107 Cheque Presentment Notification – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
943
```

## H0944

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=944|PDF 944]] · [[camt.107#Satu cek|Satu cek]]

**camt.107 Cheque Presentment Notification – Number Of Cheques**

```text
camt.107 Cheque Presentment Notification – Number Of Cheques
Group Header Number Of Cheques
944
The number of Cheques in CBPR+ cheque payment usage guidelines is fixed to 1.
12,000
```

## H0945

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=945|PDF 945]] · [[camt.107#Identitas dan masa berlaku|Identitas dan masa berlaku]]

**Cheque**

```text
Cheque
945
```

## H0946

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=946|PDF 946]] · [[camt.107#Identitas dan masa berlaku|Identitas dan masa berlaku]]

**camt.107 Cheque Presentment Notification – Cheque**

```text
camt.107 Cheque Presentment Notification – Cheque
Cheque
946
This Cheque element has been restricted to one cheque occurrence.
The Cheque Presentment Notification Cheque nested element specifies the details of the Cheque.
Min 1 – Max 1
12,000
```

## H0947

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=947|PDF 947]] · [[camt.107#Identitas dan masa berlaku|Identitas dan masa berlaku]]

**camt.107 Cheque Presentment Notification – Instruction Identification**

```text
camt.107 Cheque Presentment Notification – Instruction Identification
Cheque Instruction Identification
947
Point to point reference that can be used between the Agent instructing the
Cheque Presentment Notification and the Drawee Agent (Agent receiving this
message) to refer to the individual instruction.
The Cheque Presentment Notification Instruction Identification provides an optional element to identify
unambiguously the instruction
Min 1 – Max 1
```

## H0948

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=948|PDF 948]] · [[camt.107#Identitas dan masa berlaku|Identitas dan masa berlaku]]

**camt.107 Cheque Presentment Notification – Cheque Number**

```text
camt.107 Cheque Presentment Notification – Cheque Number
Cheque Cheque Number
948
Unique and unambiguous number for a cheque as assigned by the Drawee
Agent. This cheque number is often found as part of the Magnetic Ink Character
Recognition (MICR) encoding at the bottom of a cheque
The Cheque Number Notification Cheque Number provides a mandatory element to identify
unambiguously the Cheque.
Min 1 – Max 1
```

## H0949

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=949|PDF 949]] · [[camt.107#Identitas dan masa berlaku|Identitas dan masa berlaku]]

**camt.107 Cheque Presentment Notification – Issue Date and Stale Date**

```text
camt.107 Cheque Presentment Notification – Issue Date and Stale Date
Cheque
949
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
The Cheque Presentment Notification has several element to capture a Date related to the cheque.
Issue Date
Stale Date
```

## H0950

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=950|PDF 950]] · [[camt.107#Identitas dan masa berlaku|Identitas dan masa berlaku]]

**camt.107 Cheque Presentment Notification – Amount and Value Date**

```text
camt.107 Cheque Presentment Notification – Amount and Value Date
950
The Value Date is an optional element, it is used to capture the Date, where different to
the Issue Date, i.e., represents a date on the cheque in the future. The cheque Value
Date describes the date in which the cheque amount becomes available to be deposited
on the payee account.
10
Min 0 – Max 1
Cheque
Value Date Date
Amount
A mandated currency Amount of the cheque to be paid to the payee.
Min 1 – Max 1
£ $
¥
The Value Date captured in the camt.107 is referred to as Effective Date in the camt.108
Cheque Cancellation or Stop Request and camt.109 Cheque Cancellation or Stop Report
```

## H0951

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=951|PDF 951]] · [[camt.107#Siapa membayar|Siapa membayar]]

**camt.107 Cheque Presentment Notification – Payer**

```text
camt.107 Cheque Presentment Notification – Payer
Cheque Payer
951
The Cheque Presentment Notification Payer captures the party that
instructs the Drawer Agent to issues a cheque to pay a specific amount,
upon presentment, to the payee. The Payer sub-element describe the
Payer in greater detail.
Min 1 – Max 1
Country of
Residence
Optional element to
capture the Payer’s ISO
country code of residence
Identification
Nested element capturing the
various types of identifiers for
the party e.g. BIC, LEI etc.
Postal
Address
Nested element capturing either
structured or hybrid Payer address
details
Name Mandatory Name
Payer
U
```

## H0952

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=952|PDF 952]] · [[camt.107#Siapa membayar|Siapa membayar]]

**camt.107 Cheque Presentment Notification – Payer Account**

```text
camt.107 Cheque Presentment Notification – Payer Account
Cheque Payer Account
952
The Cheque Presentment Notification Payer Account is used to capture the account of the party that instructs
the Drawee Agent to issues a cheque to pay a specific amount, upon presentment, to the payee.
Min 0 – Max 1
The Payer Account uses a variety of nested elements to capture information related to
the account.
Min 0 – Max 1 Identification identifies the account maintained at the Drawer Agent (Account
Servicing Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Drawer Agent (Account
Servicing Institution)
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element
is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
```

## H0953

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=953|PDF 953]] · [[camt.107#Siapa membayar|Siapa membayar]]

**camt.107 Cheque Presentment Notification – Drawer Agent and Drawer Agent Account**

```text
camt.107 Cheque Presentment Notification – Drawer Agent and Drawer Agent Account
953
The Cheque Presentment Notification Drawer Agent optionally captures the Agent who the cheque has
been drawn on. This Agent is typically also the Agent from who the Cheque Presentment Notification is
sent to the Drawee Agent.
Cheque
Drawer Agent
Drawer Agent Account
Min 0 – Max 1
12,000
The Drawer Bank is typically identified on the cheque together with their Postal Address. The Drawer
Agent’s Account with the Drawee Agent is also often also identified on the cheque.
The Drawer Agent Account optionally captures the Drawer Agent’s Account with the Drawee Agent
and who would receive an order the pay the cheque upon presentment.
Min 0 – Max 1
DRAWEE AGENT ID
DRAWER AGENT ACCOUNT 1234
```

## H0954

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=954|PDF 954]] · [[camt.107#Siapa membayar|Siapa membayar]]

**camt.107 Cheque Presentment Notification – Payee**

```text
camt.107 Cheque Presentment Notification – Payee
Cheque Payee
954
The Cheque Presentment Notification Payee captures the party that
should receive an amount of money as specified in the cheque. The
Payee sub-element describe the Payee in greater detail.
Min 1 – Max 1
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
U
```

## H0955

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=955|PDF 955]] · [[camt.107#Cabang dan pusat|Cabang dan pusat]]

**Index of camt.107 Use Cases**

```text
Index of camt.107 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution to Customer Credit Transfer
Use Case c.107.1 – High-Level Drawer Agent Cheque issuance to Payee, on their account with the Drawer Agent
Use Case c.107.2 - High-Level Drawer Agent Cheque issuance to Payee, on their head office’s account with the Drawer Agent
955
```

## H0956

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=956|PDF 956]] · [[camt.107#Cabang dan pusat|Cabang dan pusat]]

**High-Level Drawer Agent Cheque issuance to Payee, on their account with the Drawee Agent**

**Cara membaca kasus** · Bank penarik menerbitkan cek atas rekeningnya dan memberi tahu bank tertarik. Bank tertarik menyimpan rincian untuk mencocokkan cek saat diajukan.

```text
Drawee Agent (B) receives the
cheque presentment via the cheque
clearing. They validate the
presented cheque details again the
information received on the Cheque
Presentment Notification to
conclude whether the cheque can
be settled.
Agent C receives the cheque
deposit and present it into the
domestic cheque clearing
The Drawee Agent (B) receives
the Cheque Presentment
Notification and store the
information in anticipation for
the cheque to be presented
High-Level Drawer Agent Cheque issuance to Payee, on their account with the
Drawee Agent
1
1
Payer instructs the Drawer
Agent to issue a cheque to the
Payee
Drawer Agent (A) issues a
cheque to the Payee drawn of
their account at the Drawee
Agent (B)
In parallel the Drawer Agent (A)
initiates a Cheque Presentment
Notification to the Drawee Agent
(B)
Payee received the cheque and
present it to their bank (Agent C)
5
A
B C
Use Case c.107.1.1
956
12,000
12,000
2a
2b
3
4
2a
2b
3
4
5
6
6
Drawer
Drawee
Payer Payee
```

## H0957

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=957|PDF 957]] · [[camt.107#Cabang dan pusat|Cabang dan pusat]]

**High-Level Drawer Agent Cheque issuance to Payee, on their head office’s account with the Drawee Agent**

**Cara membaca kasus** · Cek memakai rekening kantor pusat. Pastikan rekening pusat yang tepat dan kewenangan cabang, walaupun penerbit operasionalnya berbeda.

```text
HO
Drawee Agent (B) receives the
cheque presentment via the cheque
clearing. They validate the
presented cheque details again the
information received on the Cheque
Presentment Notification to
conclude whether the cheque can
be settled.
Agent C receives the cheque
deposit and present it into the
domestic cheque clearing
The Drawee Agent (B) receives
the Cheque Presentment
Notification and store the
information in anticipation for
the cheque to be presented
High-Level Drawer Agent Cheque issuance to Payee, on their head office’s
account with the Drawee Agent
1
1
Payer instructs their Bank
(Agent A) to issue a cheque to
the Payer
Agent (A) issues a cheque to the
Payee drawn of their head
office’s (HO) account at the
Drawer Agent (B)
In parallel the Agent (A) initiates
a Cheque Presentment
Notification to the Drawee Agent
(B)
Payee received the cheque and
present it to their bank (Agent C)
5
A
B C
Use Case c.107.1.2
957
12,000
12,000
2a
2b
3
4
2a
2b
3
4
5
6
6
Drawer
Drawee
Payer Payee
```
