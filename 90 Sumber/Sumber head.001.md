---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 27
halaman_akhir: 40
---

# Sumber head.001

Kembali ke [[head.001]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0027

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=27|PDF 27]] · [[head.001#BAH dan alfabet|BAH dan alfabet]]

**Business Application Header**

```text
Business Application Header
27
```

## H0028

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=28|PDF 28]] · [[head.001#BAH dan alfabet|BAH dan alfabet]]

**head.001 Business Application Header – Character Set**

```text
head.001 Business Application Header – Character Set
The head.001 Business Application Header Character Set element declares the character set, in addition to
Latin, that is contained in the Business Document e.g. the pacs.008.
Min 0 – Max 1
28
The Character Set element uses the UnicodeChartsCode string to declare an additional
character set, for example Cyrillic (Unicode range: 0400-04FF).
This allows the party for which the message is addressed To to know in advance the
additional character set contained within the Business Document. In this way the message
can be routed to a specific application to process the Character Set or handled as an
exception if the Character Set is not appropriate for that business transaction.
Character Set
Ж œ
‫ݒ‬ 图
Extending character sets is not intended in CBPR+ from the initial implementation of the service.
This element is intended for use once extended character sets are implemented, whereby the
string represented in this element can enable any necessary network validations, such as a closed
user group for that character set.
```

## H0029

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=29|PDF 29]] · [[head.001#From dan To|From dan To]]

**head.001 Business Application Header – From**

```text
head.001 Business Application Header – From
The head.001 Business Application Header From element identifies the BIC of the party who created the
Business Document (e.g. pacs.008). Additional optional information on this party may also be captured within
this nested element, where the BIC takes precedence should the information be inconsistent with the BIC.
Min 1 – Max 1
From
29
A choice must be made for the BIC depending on the party it represents.
Financial Institution Identification which identifies a Financial Institution, and may
be further complemented with
• Clearing System Member Identification
• LEI
as an additional identification.
Organisation Identifier
Financial Institution Identifier
```

## H0030

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=30|PDF 30]] · [[head.001#From dan To|From dan To]]

**head.001 Business Application Header – To**

```text
head.001 Business Application Header – To
The head.001 Business Application Header To element identifies the BIC of the party who will ultimately
process the Business Document (e.g. pacs.008) Additional optional information on this party may also be
captured within this nested element, where the BIC takes precedence should the information be inconsistent
with the BIC.
Min 1 – Max 1
To
30
A choice must be made for the BIC depending on the party it represents.
Financial Institution Identification which identifies a Financial Institution, and may
be further complemented with
• Clearing System Member Identification
• LEI
as an additional identification.
Organisation Identifier
Financial Institution Identifier
```

## H0031

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=31|PDF 31]] · [[head.001#Tiga pertanyaan tentang identitas|Tiga pertanyaan tentang identitas]]

**head.001 Business Application Header – Business Message Identifier**

```text
head.001 Business Application Header – Business Message Identifier
The head.001 Business Application Header Business Message Identifier element contains the Message
Identification captured within the Business Document’s Group Header. The content of this element should
match the Business Document to avoid incorrect routing by the recipient.
Min 1 – Max 1
Business Message Identifier
31
Business Message
Identifier
1A245878..
Business
Application
Header
Business
Document
Message
Identification
1A245878..
Group Header
```

## H0032

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=32|PDF 32]] · [[head.001#Tiga pertanyaan tentang identitas|Tiga pertanyaan tentang identitas]]

**head.001 Business Application Header – Message Definition Identifier**

```text
head.001 Business Application Header – Message Definition Identifier
The head.001 Business Application Header Message Definition Identifier element contains the name of the
Business Document. The content of this element should match the Business Document to avoid incorrect
routing by the recipient.
Min 1 – Max 1
Message Definition Identifier
32
Message Definition
Identifier
pacs.009.001.08
Business
Application
Header
Business
Document
Message
Identification <Document “pacs.009.001.08” >
Group Header
```

## H0033

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=33|PDF 33]] · [[head.001#Tiga pertanyaan tentang identitas|Tiga pertanyaan tentang identitas]]

**head.001 Business Application Header – Business Service**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
head.001 Business Application Header – Business Service
The head.001 Business Application Header Business Service element is used to identify administered
services on the SWIFT network. The data represented in this elements is referred to as a Usage Identifier.
For CBPR+ examples are provided below, these values may be used together with the Message Definition
Identifier to determine routing rules to specific applications without having to open the business document.
Min 1 – Max 1
Business Service
33
Message Definition Identifier Business Service Business Use Case
pacs.009.001.08 swift.cbprplus.cov.04 Financial Institution (Cover) Credit Transfer
pacs.009.001.08 swift.cbprplus.04 Serial Financial Institution Credit Transfer
pacs.008.001.08 swift.cbprplus.stp.04 STP Customer Credit Transfer
The Business Service is also intended to be incremented for the same message version, when an updated
Usage Guideline is released. For example a new restriction is applied to the pacs.009.001.08 Usage
Guideline, the Business Service swift.cbprplus.cov.05 and swift.cbprplus.05 will be used to reflect these
new Guidelines and allow network validation.
Note: when a new message (Message Definition Identifier) version is introduced, the numeric value for the
Business Service is reset.
Take me to Message Name Identification overview
U
```

## H0034

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=34|PDF 34]] · [[head.001#Tiga pertanyaan tentang identitas|Tiga pertanyaan tentang identitas]]

**head.001 Business Application Header – Business Service**

```text
34
head.001 Business Application Header – Business Service
Message Definition Identifier Business Service
pain.001.001.09 swift.cbprplus.04
pain.002.001.10 swift.cbprplus.04
pain.008.001.08 swift.cbprplus.03
pacs.002.001.10 swift.cbprplus.04
pacs.003.001.08 swift.cbprplus.03
pacs.004.001.09 swift.cbprplus.04
pacs.008.001.08 swift.cbprplus.04
pacs.008.001.08 (STP/STP EU) swift.cbprplus.stp.04
pacs.009.001.08 (advice) swift.cbprplus.adv.04
pacs.009.001.08 (core) swift.cbprplus.04
pacs.009.001.08 (cov) swift.cbprplus.cov.04
pacs.010.001.03 swift.cbprplus.04
camt.025.001.08 swift.cbprplus.02
camt.029.001.09 swift.cbprplus.04
camt.052.001.08 swift.cbprplus.04
camt.053.001.08 swift.cbprplus.04
camt.054.001.08 swift.cbprplus.04
camt.055.001.08 swift.cbprplus.03
camt.056.001.08 swift.cbprplus.04
camt.057.001.06 swift.cbprplus.04
The data represented in the Business Service, together with the Message
Definition Identifier has a number of roles, in addition to the routing rules
referred to on the previous page.
This data value:
▪ Identifiers explicitly the Usage Guideline within a library of guideline.
For example, an application may have various pacs.008 libraries within
a collection, for which only one of these is appropriate to be used to
identify data requirements or perform validation.
• is also populated in the Request Header of the InterAct message in the
Request Sub Type element which allow the service (FINplus for
CBPR+) to apply network validation rules.
Message Definition Identifier Business Service
camt.058.001.08 swift.cbprplus.03
camt.060.001.05 swift.cbprplus.04
camt.105.001.03 swift.cbprplus.01
camt.105.001.03 swift.cbprplus.mlp.01
camt.106.001.03 swift.cbprplus.01
camt.106.001.03 swift.cbprplus.mlp.01
camt.107.001.01 swift.cbprplus.03
camt.108.001.01 swift.cbprplus.03
camt.109.001.01 swift.cbprplus.04
admi.024.001.01 swift.cbprplus.02
U
```

## H0035

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=35|PDF 35]] · [[head.001#Praktik pasar dan waktu|Praktik pasar dan waktu]]

**head.001 Business Application Header – Market Practice**

```text
head.001 Business Application Header – Market Practice
The head.001 Business Application Header Market Practice element is used to identify administered
services on the SWIFT network.
This element is currently not foreseen to be used by CBPR+
Min 0 – Max 1
Market Practice
35
This element may be used by Swift on Swift-administered services. For a description of reserved
values, please refer to the Service Description for your service. Contact your Service Administrator for
further clarification, if necessary. A user-specific value may be used, but please contact your Service
Administrator before doing so to ensure alignment with general practice on your service.
U
```

## H0036

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=36|PDF 36]] · [[head.001#Praktik pasar dan waktu|Praktik pasar dan waktu]]

**head.001 Business Application Header – Creation Date**

```text
head.001 Business Application Header – Creation Date
The head.001 Business Application Header Creation Date captures the date and time which the Business
Application Header was created.
Min 1 – Max 1
Creation Date
36
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
```

## H0037

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=37|PDF 37]] · [[head.001#Tiga salinan dan satu kecurigaan|Tiga salinan dan satu kecurigaan]]

**head.001 Business Application Header – Copy Duplicate**

```text
head.001 Business Application Header – Copy Duplicate
The head.001 Business Application Header Copy Duplicate indicator is used as a choice to identify
scenarios where a message was previously sent.
Min 0 – Max 1
Copy Duplicate
37
COPY
DUPL
CODU
COPY is used to represent a copy of a message being sent to an additional party. This
scenario is only associated with camt reporting messages.
DUPL is used to represent a duplicate of a previously sent camt reporting message. To
receive a duplicate payment message, Interact message retrieval should be utilised.
CODU is used to represent a duplicate of a previously sent COPY message. This scenario
is only associated with camt reporting messages.
Where utilised in the BusinessApplication Header of a camt message the content
of this element should match the Copy Duplicate element within the camt message
to avoid incorrect routing by the recipient.
```

## H0038

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=38|PDF 38]] · [[head.001#Tiga salinan dan satu kecurigaan|Tiga salinan dan satu kecurigaan]]

**head.001 Business Application Header – Possible Duplicate**

```text
head.001 Business Application Header – Possible Duplicate
The head.001 Business Application Header Possible Duplicate element is used as a flag to indicate that if
the party who will ultimately process the Business Document (e.g. pacs.008) received the original, then it
should perform necessary actions to avoid processing this Business Message again.
Min 0 – Max 1
Possible Duplicate
38
This element is represented by a Yes/No Boolean, whereby true represent this is a
Possible Duplicate.
It is not necessary to represent false (No) the absence of this optional element itself
indicates that this is not considered a Possible Duplicate.
The FINplus Technical Header has an element PDIndicator (Possible Duplicate Indicator) which uses a
Yes/No Boolean. This may be populated by the network interface to identify a message it considers may be
a possible duplicate.
```

## H0039

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=39|PDF 39]] · [[head.001#Prioritas dan asal|Prioritas dan asal]]

**head.001 Business Application Header – Priority**

```text
head.001 Business Application Header – Priority
The head.001 Business Application Header Priority element allows a choice of Business Message Priority
Code to indicate the priority which may be applied to the business message.
Min 0 – Max 1
Priority
39
This element must represent the priority code of the business document (instance)
which is only applicable for pacs messages. The pacs message priority is captured
in the Payment Type Priority/Instruction Priority.
```

## H0040

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=40|PDF 40]] · [[head.001#Prioritas dan asal|Prioritas dan asal]]

**head.001 Business Application Header – Related**

```text
head.001 Business Application Header – Related
The head.001 Business Application Header Related nested element enables the capture of the Business
Application Header from a related Business Document. For example, in a pacs.004 Payment Return the
Related Business Application Header from the original message can be included. This could allow the
receiver to apply specific routing to the message, based on the related information i.e., return of a pacs.009
cov may be routed to different payment engine than a core pacs.009.
Min 0 – Max 1
Related
40
The following elements are nested within the Related element. Where used these
contain the original data from the related Business Application Header:
From
To
Business Message Identifier
Message Definition Identifier
Business Service
Creation Date
Copy Duplicate
Priority
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
Min 1 – Max 1
```
