---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 8
halaman_akhir: 26
---

# Sumber Fondasi

Kembali ke [[Fondasi]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0008

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=8|PDF 8]] · [[Fondasi#Model sebelum format|Model sebelum format]]

**Introduction to ISO 20022**

```text
Introduction to ISO 20022
8
```

## H0009

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=9|PDF 9]] · [[Fondasi#Model sebelum format|Model sebelum format]]

**Introduction to ISO 20022**

```text
ISO 20022 introduces a
fundamental change to the
traditional language used by the
payments industry for several
decades. It also describes
participants (i.e., parties) to a
business transaction differently
based upon the business domain
(area) being described, in a similar
way you may describe a person as a
colleague, parent or sibling
depending upon the context you
wish to describe them. This section
is designed to capture and explain
some of the differences.
Introduction to ISO 20022
9
```

## H0010

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=10|PDF 10]] · [[Fondasi#Membaca nama|Membaca nama]]

**Introduction to ISO 20022 – Business Domains Domains**

```text
Introduction to ISO 20022 – Business Domains
acmt Account Management
auth Authorities
camt Cash Management
pacs Payment Clearing and Settlement
pain Payment Initiation
remt Payment RemittanceAdvice
Message Definitions
ISO 20022 catalogue messages hierarchically beginning with a
Business Domain, contain a various sets of Message Definitions, which
in turn contain a variety of Message Sets.
for example:
➢ Payment and Cash Management
➢ Payments Clearing and Settlement
➢ FI to FI Customer Credit Transfer (pacs.008)
Domains
Payment and Cash Management
Securities
Trade Services
Foreign Exchange
Card Payment
camt.052 Bank to Customer Account Report
camt.053 Bank to Customer Statement
camt.054 Bank to Customer Debit Credit Notification
camt.056 FI to FI Payment Cancellation Request
camt.057 Notification to Receive
pacs.002 FI to FI Payment Status Report
pacs.004 Payment Return
pacs.008 FI to FI Customer Credit Transfer
pacs.009 Financial Institution Credit Transfer
pain.001 Customer Credit Transfer initiation
pain.002 Customer Payment Status Report
pain.012 Creditor Payment Activation Request
Message Sets
Message
Sets
Domain
Message
Definition
10
```

## H0011

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=11|PDF 11]] · [[Fondasi#Membaca nama|Membaca nama]]

**Introduction to ISO 20022 - Message Identifier**

```text
11
Introduction to ISO 20022 - Message Identifier
4!a . 3!c . 3!n . 2!n
Version
Variant
Message identifier/functionality
Business area
pacs.008.001.08
Version 8
Variant 1
FI To FI Customer
Credit Transfer
Payments Clearing and
Settlement
Example
```

## H0012

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=12|PDF 12]] · [[Fondasi#Dari MT ke MX|Dari MT ke MX]]

**What is changing? Party Identifiers**

```text
What is changing? Party Identifiers
:XX FIN MT format
equivalent
ISO 20022
Payment Initiation (pain) Payments Clearing & Settlement (pacs) Cash Management
(camt)
Ultimate
Debtor
Forwarding
Agent
Debtor Initiating
Party
:50a
Debtor
Agent
:52a
1 2 3 1 2 3 1 2 3
Ultimate
Creditor
Creditor
Previous Instructing
Agents
Instructing
Agent
Instructed
Agent
Creditor
Agent
Reimbursement
Agents
Intermediary
Agents
:59a :57a
:53a :54a :55a :56a :72:/INS/ :72:/INTA/
Sender Receiver
Legend:
New parties
introduced in
ISO 20022
12
```

## H0013

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=13|PDF 13]] · [[Fondasi#Dari MT ke MX|Dari MT ke MX]]

**SWIFT FINplus Message structure**

```text
13
SWIFT FINplus Message structure
<AppHdr>
…
</AppHdr>
<Document>
…
</Document>
ISO 20022
Business
Application Header
ISO 20022
Message
Business
Message
The diagram attempts to explain the
construct of an ISO 20022 message sent
across the SWIFT network using the
FINplus service (which is designated to
support various ISO 20022 business
domains on SWIFT Interact)
Within the CBPR+ User Handbook the
predominant focus is on the Request
Payload, as this is where the business
information is contained. However, it is
worth noting that a network provider will
have additional containers around the
Request Payload to perform functionality
on its network. This diagram presents the
additional containers on the SWIFT
network such as the Request Header
often referred to as the Technical Header
of the message.
```

## H0014

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=14|PDF 14]] · [[Fondasi#Pohon XML|Pohon XML]]

**XML Elements**

```text
XML Elements
XML Elements
An XML instance or document contains data in elements and nested elements (elements which contain other elements) corresponding to the hierarchy
imposed by the XML schema. In the CBPR+ Usage Guidelines we often refer to the element hierarchy by levels (to understand the nested
relationship) whereby a Level 2 element effectively is a sub-element or child of another element. For example in a pacs.008 Customer Credit Transfer
the Interbank Settlement Date is a sub-element (Level 2) of the Credit Transfer Transaction Information element (Level 1).
Naming conventions
An XML element is named according to the following rules:
• The name can contain letters, numbers, and other characters, but must not start with a number or punctuation mark.
• The name must not start with XML, xml, or Xml.
• The name must not contain any spaces.
MX naming conventions
There are some generic naming rules that apply to most items in the database.
• The names of all items in the database use the upper CamelCase convention, as follows:
• Each word starts with a capital letter.
• There are no white spaces between words.
• A name may be made up of multiple words, each consisting of alphanumeric characters.
• Words use British English vocabulary.
• All names must start with an alphabetic character.
• All characters that follow the first characters must be letters or numbers.
Example of a Street Name element: <StrtNm>Oxford Street</StrtNm>
MX message element multiplicity (occurrences)
An MX message element specifies its cardinality (number of elements in a set) using minimum (min) & maximum (max) to describe the occurrences.
Required element
Optional element
Unlimited element occurrences
Element Multiplicity
14
```

## H0015

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=15|PDF 15]] · [[Fondasi#Pohon XML|Pohon XML]]

**XML Elements (continued)**

```text
XML Elements (continued)
Empty XML Elements
An empty XML element is an element that contains no data content and therefore is described as empty. Although this makes little business sense,
this is a known feature of XML. It typically only occurs where a nested element beneath a parent element allows for various element options but does
not either enforce the use of an element with a minimum of 1 occurrence or does not have a rule defining the presence of at this one of the nested
element.
A common example of this is in payment message is Financial Institution.
Whereby technically it is possible to provide just Financial Institution without BICFI, or Name and Postal Address as an example i.e.,
<FinInstnId></FinInstnId>
In the FINplus service Message Validation (MVal) will validate the messages to ensure empty XML elements are not provided. i.e., ensure where
business data should be provided within a nested element, it is provided.
15
```

## H0016

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=16|PDF 16]] · [[Fondasi#Pohon XML|Pohon XML]]

**XML Elements within CBPR+ User Hand Book**

```text
XML Elements within CBPR+ User Hand Book
MyStandards describes the element’s context by its path whereby each element is divided by a forward slash (/) For example the pacs.008 Town
Name within the Debtor Postal Address is described as /Document/FIToFICstmrCdtTrf/CdtTrfTxInf/Dbtr/PstlAdr/TwnNm
Within the CBPR+ a similar Path principal is often used to visualize an element being explained, where the name is expanded rather than describing
the element in an XML naming convention.
For example to describe the pacs.008 Payment Identification, the following is displayed on the bottom right hand side of the page to explain Payment
Identification is an element below Credit Transfer Transaction Information.
Credit Transfer Transaction Info’ Payment Identification
In this way the CBPR+ User Hand Book uses three main icon to explain the relationships between element, by display the icon after the element
name.
To visualise an element which has nested elements beneath it
To visualise an element which has a choice associated with it i.e., a Code where a choice of which code can be determined
To visualise an element which is nested and has a choice associated with it. For example, an Identification where a choice must be
made between an Organisation Identification and a Private Identification element which is nested, but where both cannot be used
together.
16
```

## H0017

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=17|PDF 17]] · [[Fondasi#Menemukan aturan|Menemukan aturan]]

**The CBPR+ group has published all its usage guidelines in MyStandards**

```text
The CBPR+ group has published all its usage guidelines in MyStandards
https://www2.swift.com/mystandards/#/c/cbpr/landing
17
```

## H0018

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=18|PDF 18]] · [[Fondasi#Menemukan aturan|Menemukan aturan]]

**Message Usage Guideline – Additional Information and principals**

```text
18
Message Usage Guideline – Additional Information and principals
Many of the CBPRplus Usage
Guidelines have useful key principals
and additional information. These can
be expanded in MyStandards by clicking
on ‘show details’ in the middle of the
Usage Guideline description pane.
```

## H0019

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=19|PDF 19]] · [[Fondasi#Menemukan aturan|Menemukan aturan]]

**Rules**

```text
Traditionally in the Legacy FIN standard rules related to a message were described as either Network Validation Rules –
those validated by the network, or Usage rules – rules not validated by the network. FIN also has the concept of Usage
Guidelines – guideline to recommend a best practice.
In ISO 20022 there are similar rules (described in a different way) within a baseline message, and potentially within a dedicated
Usage Guideline (e.g. CBPR plus)
Within CBPR+ Usage Guideline specification the rules dedicate to CBPR+ are often described as:
Formal Rules which are validated on the network, these are identified by the word Rule appended to the rule
description. For example:
Textual Rules which are not validated on the network, these are identified by with the word TextualRule
appended to the rule description. For example:
Guideline Rules which provide recommended best practice, these are identified by the word Guideline
appended to the rule description. For example:
Rules inherited from the baseline message and validated on the SWIFT network are referred to in the Usage Guidelines as a
CrossElementSimpleRule and a CrossElementComplexRule
Rules
19
Rule “CBPR_Party_Name_Any_BIC_FormalRule”
Rule “CBPR_Agent_Option_1_TextualRule”
Rule “CBPR_Purpose_Guideline”
```

## H0020

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=20|PDF 20]] · [[Fondasi#Versi yang bergerak sendiri|Versi yang bergerak sendiri]]

**Usage Identifier – Format**

```text
20
Usage Identifier – Format
• Type: String
• Max allowed size: 35 characters
• Structure:
o Must contain minimum A & B, optionally followed by 1 or more additional business context elements (C, D, …).
o Always ends with version element E (format “nn”, e.g., “01”)
o Each element is separated by a period “.”
o Length of each text element can vary up to max 10 characters. Total length, including periods, cannot exceed 35 chars.
o Consistency enforced by lightweight SWIFT review/registration: E.g., “ecb” to represent the ECB, not “eucb”
o Lowercase alphanumerical characters only
“<Short issuer organisation>.<Business context>{.<Business context>} n times.<version>
C, D,…
1-10 chars
1 char 1 char B
1-10 chars
E
2 chars
A
1-10 chars
1 char
Total max 35 char
In CBPR+ the Usage Identifier is captured within the Business Application Header, Business
Service element. More detail can be found in the dedicated Business Application Header chapter
of this document.
```

## H0021

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=21|PDF 21]] · [[Fondasi#Versi yang bergerak sendiri|Versi yang bergerak sendiri]]

**ISO 20022 External Code Lists**

```text
ISO 20022 External Code Lists
Many ISO 20022 message use data elements represented by codes. Such codes are often
externalised from the message itself, enabling maintenance of the code list on a quarterly basis
without requiring a new message version.
Some data element may also be embedded in the message.
example of Charge Bearer in pacs.008 v8
which uses embedded codes
example of Return Reason Information in
pacs.004 v9 which uses externalised codes
Proprietary Codes may also be available for certain data elements.
These are typically inherited from legacy formats and require
definitions in user documentation as these are not captured in the
baseline ISO 20022 standards
• https://www.iso20022.org/catalogue-messages/additional-content-messages/external-code-sets
• Starting with SR2025, Swift FINplus services will implement validation for elements that utilize External
Codesets published by ISO 20022. This validation will apply to all CBPR+ messages, ensuring that
values in elements with External Codesets are compliant with the corresponding Codeset.
21
XLSX format is readable in MS Excel
```

## H0022

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=22|PDF 22]] · [[Fondasi#Karakter dan jangkauan data|Karakter dan jangkauan data]]

**Character Set**

```text
Special characters are
additionally allowed in:
• All party (agents and
non-agents) Name and
Address elements.
• The Related Remittance
Information element
• The Remittance
Information (structured &
unstructured) element
• The Email Address
where included as part of
a Proxy elements
• City of Birth and Province
of Birth elements nested
in Private Identification
List of special characters:
!#&%*=^_`{|}~";@[\] $ > <
Currencies in the payments
should be expressed in ISO
Currency Codes only (3-
Characters, e.g. EUR)
Character Set
Translation of any special
character:
!#&%*=^_`{|}~";@[\]$ ><
into MT messages will be
represented by a . (Full
Stop)
All SWIFT ISO MX
message elements (fields)
which are defined (by data
Type) as text are restricted
to FIN X Characters:
a-z A-Z 0-9 / - ? : ( ) . , ' + .
$
<
>
!
#
&
%
*
= [
\
]
Note: While ISO 20022 base standards support non-Latin characters, CBPR+ will
only support Latin characters in the initial service implementation.
22
```

## H0023

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=23|PDF 23]] · [[Fondasi#Karakter dan jangkauan data|Karakter dan jangkauan data]]

**Point-to-point versus End-to-end**

```text
Point-to-point versus End-to-end
Point-to-point refers to data passed within a message from one party to the next. This
data will not necessarily be passed in subsequent messages.
➢ For example: the Instruction Identification element contains a reference
meaningful to the party sending a message, subsequent messages in a payment
transaction chain can expect the Instruction Identification to be replaced by a
reference meaningful to the party sending that message leg.
End-to-end refers to data passed throughout the transaction life cycle i.e. within a
message from one party to the next and continued in subsequent messages.
➢ For example: the UETR element contains a Unique End-to-end Transaction
Reference in accordance with the UUID version 4 standards. This same reference
is used in all messages related to the payment transaction.
23
```

## H0024

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=24|PDF 24]] · [[Fondasi#Mengenali bank|Mengenali bank]]

**Agent Identification**

```text
Agent Identification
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
ISO 20022 messages have a number of elements associated with Agents which allow for these
Agents to be referenced by a variety of Financial Institution identifiers.
More commonly the ISO 9362 Financial Institution BIC (BICFI) is considered the best practice de
facto standard for ‘many to many’ / correspondent banking payments. However other options
include:
Clearing System Member Identifiers when accompanied with the Clearing System Identification.
LEI (Legal Entity Identifier)
Name and either structured or hybrid Postal Address.
24
Back to previous page
U
```

## H0025

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=25|PDF 25]] · [[Fondasi#Jam dan kalender|Jam dan kalender]]

**Date and DateTime**

```text
Date and DateTime
Two common elements to ISO 20022 messages are Date and DateTime.
25
CBPR+ usage guidelines DateTime elements mandate the time zone that the time
represents as an offset against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
note - milliseconds are optional.
10
The ISO 20022 Date elements allow the date to include an offset. As a data model, shared
by other business domains, an offset date can provide great business clarify, such as
something expiring at the end of a business date. However, in payments such a date offset
provides little business value, whereby should an offset be included with the date, this
offset should be ignored.
U
```

## H0026

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=26|PDF 26]] · [[Fondasi#Pemetaan kliring|Pemetaan kliring]]

**Clearing System Identification comparison to National Clearing System Code**

```text
Clearing System Identification comparison to National Clearing System Code
26
Country Code Name MT Clearing
System code
ISO 20022 Clearing
System Identification
Australia Australian Bank State Branch Code (BSB) AU AUBSB
Austria Austrian Bankleitzahl AT ATBLZ
Canada Canadian Payments Association Payment
Routing Number
CC CACPA
China Bank Branch code used in China CN CNAPS
Germany German Bankleitzahl BL DEBLZ
Greece Helenic Bank Identification Code GR GRBIC
Hong Kong Hong Kong Bank Code HK HKNCC
India Indian Financial System Code IN INFSC
Ireland Irish National Clearing Code IE IENCC
Italy Italian Domestic Identification Code IT ITNCC
Japan Japan Zengin Clearing Code JP JPZGN
New Zealand New Zealand National Clearing Code NZ NZNCC
Poland Polish National Clearing Code PL PLKNR
Portugal Portuguese National Clearing Code PT PTNCC
Russia Russian Central Bank Identification Code RU RUCBC
South Africa South African National Clearing Code ZA ZANCC
Spain Spanish Domestic Interbanking Code ES ESNCC
Switzerland Swiss Clearing Code (BC Code) SW CHBCC
Switzerland Swiss Clearing Code (SIC Code) SW CHSIC
Taiwan Financial Institution Code TW TWNCC
UK UK Domestic Sort Code SC GBDSC
US CHIPS Participant Identifier CP USPID
United States Routing Number FW USABA
For translation rules and comparison
purposes this table provides a list of
published MT National Clearing
System codes again their equivalent
ISO 20022 Clearing System
Identification in the external code list.
```
