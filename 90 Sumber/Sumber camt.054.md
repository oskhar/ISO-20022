---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 649
halaman_akhir: 691
msg_def: "camt.054.001.08"
biz_svc: "swift.cbprplus.04"
---

# Sumber camt.054

Kembali ke [[camt.054]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0649

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=649|PDF 649]] · [[camt.054#Fokus pada mutasi|Fokus pada mutasi]]

**camt.054**

```text
camt.054
Bank to Customer Debit
Credit Notification
649
```

## H0650

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=650|PDF 650]] · [[camt.054#Fokus pada mutasi|Fokus pada mutasi]]

**camt.054 Bank to Customer Debit Credit Notification**

```text
camt.054 Bank to Customer Debit Credit Notification
camt.054
Group Header
Notification
The Bank To Customer Debit Credit
Notification message is sent by the
account servicer to an account owner
or to a party authorised by the account
owner to receive the message. It can
be used to inform the account owner,
or authorised party, of single or multiple
debit and/or credit entries reported to
the account
650
The Bank to Customer Debit Credit Notification allows multiple
Notifications per InterAct message (100,000 bytes) It is however
recommended to report single notifications per transaction.
This message must be bilaterally agreed between the Account
Servicing Institution and the Account owner, and is establish by an
RMA business profile.
```

## H0651

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=651|PDF 651]] · [[camt.054#Fokus pada mutasi|Fokus pada mutasi]]

**High-Level Bank to Customer Debit Credit Notification (camt.054)**

```text
High-Level Bank to Customer Debit Credit Notification (camt.054)
Role of the Agent/s, Debtor and Creditor in the payment changes by description in the Bank to Customer Debit Credit
Notification message to Account Servicer and Account Owner. Whereby the notification is sent by the Account Servicer to
the Account Owner and or authorised party.
pacs.008
pacs.002
pacs.008
camt.054
camt.054
camt.054
camt.054
A B C
camt.054
651
```

## H0652

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=652|PDF 652]] · [[camt.054#Fokus pada mutasi|Fokus pada mutasi]]

**High-Level Bank to Customer Debit/Credit Notification (camt.054)**

```text
High-Level Bank to Customer Debit/Credit Notification (camt.054)
The Customer Debit Credit Notification
are optionally provided between the
account servicing institution and the
account owner, or authorised (third)
party.
These messages:
• are used to inform on debit and/or
credit entries reported to an
account.
• and may also be complemented
by:
• a Status Information
message:
• pacs.002 in Payment
Clearing and
Settlement, or
pain.002 in Payment
Initiation.
• or by a bank statement such
as the camt.053 Bank to
Customer Statement Report
camt.054
pain.002
pain.001
camt.053
camt.054
camt.053
camt.054
camt.053
pacs.002
pacs.008/pacs.009
camt.054
camt.053
652
```

## H0653

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=653|PDF 653]] · [[camt.054#Penerima data|Penerima data]]

**Group Header**

```text
Group Header
653
```

## H0654

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=654|PDF 654]] · [[camt.054#Penerima data|Penerima data]]

**camt.054 Bank to Customer Account Debit Credit Notification - Message Identification**

```text
camt.054 Bank to Customer Account Debit Credit Notification - Message Identification
Each ISO 20022 cash management reporting message has a Message Identification element,
located in the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Cash Management (camt) messages the Message Identification has no exact equivalent in
the legacy MT Customer Statement message. However the Transaction Reference Number
(Field 20) could be considered a similar comparison.
Group Header Message Identification
654
```

## H0655

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=655|PDF 655]] · [[camt.054#Penerima data|Penerima data]]

**camt.054 Bank to Customer Debit Credit Notification – Creation DateTime**

```text
camt.054 Bank to Customer Debit Credit Notification – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
655
```

## H0656

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=656|PDF 656]] · [[camt.054#Penerima data|Penerima data]]

**camt.054 Bank to Customer Debit Credit Notification – Message Recipient**

```text
camt.054 Bank to Customer Debit Credit Notification – Message Recipient
The Bank to Customer Debit Credit Notification Message Recipient nested element provides details of
the party authorised by the Account Owner to receive the Debit Credit Notification.
This element should only be used to identify the Message Recipient when different from the account
owner, which is implied by the usage of COPY in the Copy Duplicate Indicator within the nested
Notification element.
Group Header Message Recipient
Name
Postal Address
Identification
Contact Details
Min 0 – Max 1
Where Message Recipient is used the nested:
• Name
• Postal Address
• Identification
• Contact Details
May be used to capture information related to this party.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
656
```

## H0657

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=657|PDF 657]] · [[camt.054#Penerima data|Penerima data]]

**camt.054 Bank to Customer Debit Credit Notification – Original Business Query**

```text
camt.054 Bank to Customer Debit Credit Notification – Original Business Query
The Bank to Customer Debit Credit Notification Original Business Query element identifies a query to
generate a report, for example a camt.060 Account Reporting Request.
Where Original Business Query is used the original Message identification (i.e. the
message identification of the camt.060 message) is required.
Original Message Name identification and Original Creation Date Time may also be
provided.
Min 1 – Max 1
Min 0 – Max 1
Group Header Original Business Query
Message Identification
Min 0 – Max 1
?
Message Name Identification
Creation Date Time
Min 0 – Max 1
657
```

## H0658

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=658|PDF 658]] · [[camt.054#Penerima data|Penerima data]]

**camt.054 Bank to Customer Debit Credit Notification – Additional Information**

```text
camt.054 Bank to Customer Debit Credit Notification – Additional Information
The Bank to Customer Debit Credit Notification Additional Information element represents further
details related to the account statement.
Group Header Additional Information
Min 0 – Max 1
Additional Information is a textual element restricted in CBPR+ to 500
characters.
The camt.054 may be used to indicate a particular type of notification, recognizing
all transactions within the notification belong to the type indicated below:
/LBOX/ Lock Box
/BULK/ Bulk reporting (batch transaction with underlying transaction)
/RTRN/ Return report
/CRED/ Notification with Credit entries ONLY
658
```

## H0659

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=659|PDF 659]] · [[camt.054#Unit notifikasi|Unit notifikasi]]

**Notification**

```text
Notification
659
```

## H0660

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=660|PDF 660]] · [[camt.054#Unit notifikasi|Unit notifikasi]]

**camt.054 Bank to Customer Debit Credit Notification – Notification**

```text
camt.054 Bank to Customer Debit Credit Notification – Notification
The Bank to Customer Debit Credit Notification Notification nested element captures debit and credit
entry information for an account.
Notification
Min 0 – Max *
1
The Notification element has a couple of options to notify on multiple Debits and or
Credits. This can be achieved at either the Notification element itself which could
principally report on more than one account held by the account owner with the
Account Servicer or can be achieved at an Entry level.
Notification of multiple Debits and or Credits is perhaps more associated with a
timed or batch creation of the camt.054 Bank to Customer Debit Credit
Notification. Whereas the more common example of a real-time notification
produced at the point of an account posting would typically notify on a single
Entry.
660
```

## H0661

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=661|PDF 661]] · [[camt.054#Unit notifikasi|Unit notifikasi]]

**camt.054 Bank to Customer Debit Credit Notification - Identification**

```text
camt.054 Bank to Customer Debit Credit Notification - Identification
The Bank to Customer Debit Credit Notification message Identification provides a mandatory element to
identify the notification
Unique reference assigned by the account servicer to
unambiguously identify the account statement. Directly
comparable with the Transaction Reference Number
(Field 20) of the legacy MT statement message.
Min 1 – Max 1
Statement Identification
661
```

## H0662

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=662|PDF 662]] · [[camt.054#Unit notifikasi|Unit notifikasi]]

**camt.054 Bank to Customer Debit Credit Notification – Notification Pagination**

```text
camt.054 Bank to Customer Debit Credit Notification – Notification Pagination
The Bank to Customer Debit Credit Notification message Notification Pagination element provides the
page number of the notification.
Where Notification Pagination is used the Page Number and Last Page indicator
elements are both mandatory.
For example, a Page Number of 2 represents the current account statement, being
the second page of the and implying a previous account statement page had been
sent. The Last Page indicator further implies whether more pages are expected
Min 0 – Max 1
Min 1 – Max 1
Notification Notification Pagination
Page Number
Last Page indicator
Either Message Pagination (Group Header) or Notification Pagination
(Notification) may used but not both
Min 1 – Max 1
662
```

## H0663

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=663|PDF 663]] · [[camt.054#Unit notifikasi|Unit notifikasi]]

**camt.054 Bank to Customer Debit Credit Notification - Electronic Sequence Number**

```text
camt.054 Bank to Customer Debit Credit Notification - Electronic Sequence Number
The Bank to Customer Debit Credit Notification message Electronic Sequence Number allows the Account
Servicer to assign a number to each notification which should increment by 1 for each electronic notification
report sent.
As a good practice this element allows easy recognition of the notification order, if not
recognisable by other data within the notification, such as the Notification >
Identification element.
Should this sequence number be reset by the Account Servicer, this should not occur
more frequently than once a year. Likewise, this 18 digit counter could be incremented to
its maximum value before it’s reset.
1
2
3
45
Min 0 – Max 1
The use of Electronic Sequence Number and the sequence reset logic should be
bilaterally agreed been the Account Servicer and the Account Owner
Notification Electronic Sequence Number
663
```

## H0664

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=664|PDF 664]] · [[camt.054#Urutan lain|Urutan lain]]

**camt.054 Bank to Customer Debit Credit Notification - Reporting Sequence**

```text
camt.054 Bank to Customer Debit Credit Notification - Reporting Sequence
The Bank to Customer Debit Credit Notification message Reporting Sequence specifies the choice of
identification sequences. This can be used as an alterative to the Statement Pagination or Electronic
Sequence Number as a way to identify the statement order, which is not confined to numeric values.
Min 0 – Max 1
Notification Report Sequence
664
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
Although the Reporting Sequence may be provided in a camt.060 Account Reporting Request, the
use of this message to request a Bank to Customer Debit Credit Notification is less compelling,
whereby such notifications are typically triggered as the result of an account posting, rather than being
requested.
```

## H0665

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=665|PDF 665]] · [[camt.054#Urutan lain|Urutan lain]]

**camt.054 Bank to Customer Debit Credit Notification - Legal Sequence Number**

```text
camt.054 Bank to Customer Debit Credit Notification - Legal Sequence Number
The Bank to Customer Debit Credit Notification message Legal Sequence Number allows the Account
Servicer to assign a number to each notification which should increment by 1 for each notification report
sent.
Min 0 – Max 1
In the case of a real-time notification the Legal Sequence Number element has little
value, unlike its use in a statement message.
Notification Legal Sequence Number
665
```

## H0666

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=666|PDF 666]] · [[camt.054#Urutan lain|Urutan lain]]

**camt.054 Bank to Customer Debit Credit Notification - Creation Date Time**

```text
camt.054 Bank to Customer Debit Credit Notification - Creation Date Time
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Notification Creation Date Time
666
```

## H0667

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=667|PDF 667]] · [[camt.054#Urutan lain|Urutan lain]]

**camt.054 Bank to Customer Debit Credit Notification – From To Date**

```text
camt.054 Bank to Customer Debit Credit Notification – From To Date
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
The Bank to Customer Debit Credit Notification message From to Date allows the Account Servicer to
specify the start date time and end date time applicable to the notification.
Where From to Date is used the From Date Time and To Date Time become mandatory elements.
Min 0 – Max 1
10
Min 1 – Max 1 Min 1 – Max 1
Notification
From to Date
To Date Time
667
```

## H0668

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=668|PDF 668]] · [[camt.054#Urutan lain|Urutan lain]]

**camt.054 Bank to Customer Debit Credit Notification – Copy Duplicate Indicator**

```text
camt.054 Bank to Customer Debit Credit Notification – Copy Duplicate Indicator
The Bank to Customer Debit Credit Notification message Copy Duplicate Indicator is used as a choice to
identify additional notification from the original sent to the Account Owner.
COPY
DUPL
CODU
Min 0 – Max 1
COPY is used when a copy of the notification is sent to an Authorised Third Party, such as
a company head office, parent entity, or an institution providing additional service such as
liquidity sweeping or statement consolidation.
DUPL is used when a duplicate of the notification is sent to the Account Owner, this
resubmission may have been requested using the camt.060 or an alternative channel
such as via internet banking or customer service request.
CODU is used when a duplicate of a notification copy is sent to an Authorised Third Party,
this resubmission may have been requested using the camt.060 or an alternative channel
such as via internet banking or customer service request. It may also be requested by the
Account Owner on behalf of the Authorised Third Party, depending on the arrangement in
place with the Account Servicer.
Notification Copy Duplicate Indicator
668
```

## H0669

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=669|PDF 669]] · [[camt.054#Urutan lain|Urutan lain]]

**camt.054 Bank to Customer Debit Credit Notification – Reporting Source**

```text
camt.054 Bank to Customer Debit Credit Notification – Reporting Source
The Bank to Customer Debit Credit Notification message Reporting Source allows the Account Servicer to
define the source of the notification, typically associated with an application.
Min 0 – Max 1
Reporting Source utilizes the external Reporting Source code list. For example, ACCT
represents a notification based on accounting data, whereas DEPT represents a cash or
deposit system.
Where the source of the notification is functionally required by the consumer of the
notification i.e., the Account Owner or authorised Third Party, the codes used should be
bilaterally agreed.
Notification Reporting Source
669
```

## H0670

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=670|PDF 670]] · [[camt.054#Rekening dan ringkasan|Rekening dan ringkasan]]

**camt.054 Bank to Customer Debit Credit Notification - Account**

```text
camt.054 Bank to Customer Debit Credit Notification - Account
Account
The Bank to Customer Debit Credit Notification message Account provides nested elements to identify the
account for which debit and credit entries have been made. The following two mandatory elements are
nested beneath Account.
Min 1 – Max 1
Notification Account
a unique Identification for the account, between the
Account Servicer and Account Owner. The element is
further nested by choice of IBAN or Other to capture the
account.
Min 1 – Max 1
Identification
Currency
The Currency for which the account is held. This is
identified using the three characters ISO currency
code.
Min 1 – Max 1
670
```

## H0671

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=671|PDF 671]] · [[camt.054#Rekening dan ringkasan|Rekening dan ringkasan]]

**camt.054 Bank to Customer Debit Credit Notification - Account (continued)**

```text
camt.054 Bank to Customer Debit Credit Notification - Account (continued)
An element which may either use an external ISO Cash Account Type code or
a proprietary code. It is used to identifier a particular type of account.
A nest element that contains the Party that legally owns the
account.
Account
The Bank to Customer Debit Credit Notification message mandatory Account also provides a number of
optional nested element to identify the account for which debit and credit entries have been made.
Name
The Name of the Account, as Assigned by the servicing
institution.
A nested element which contains a Proxy Identifier
together with the Proxy Type represented by either use an
external ISO Proxy Account Type code or a proprietary
code.
A nested element which identifies the Financial Institution who manages
the account, booking entries, balances etc.
Min 1 – Max 1
Min 0 – Max 1
Notification Account
Type
Proxy
Owner
Servicer
671
```

## H0672

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=672|PDF 672]] · [[camt.054#Rekening dan ringkasan|Rekening dan ringkasan]]

**camt.054 Bank to Customer Debit Credit Notification – Related Account**

```text
camt.054 Bank to Customer Debit Credit Notification – Related Account
The Bank to Customer Debit Credit Notification message Related Account allows the identification of a
related parent account for the account notification. For example sweeping, pooling or virtual account for which
the notification is produced can identify the parent account they hierarchically relate to.
Min 0 – Max 1
Notification Related Account
When Related Account is utilized, like Account, the Identification and Currency
element become mandatory.
Additionally, the nested Type element, Name and nested Proxy element are optionally
available.
Min 1 – Max 1 Min 1 – Max 1
Min 0 – Max 1 Min 0 – Max 1 Min 0 – Max 1
Type
Identification
Currency
Name
Proxy
Related Account uses a variety of common elements described in more detail
within the Account section.
672
```

## H0673

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=673|PDF 673]] · [[camt.054#Rekening dan ringkasan|Rekening dan ringkasan]]

**camt.054 Bank to Customer Debit Credit Notification – Interest**

```text
camt.054 Bank to Customer Debit Credit Notification – Interest
The Bank to Customer Debit Credit Notification message Interest provides interest information that applies to
the account. Inclusion of such interest information is perhaps more common to the camt.053 Statement than a
Debit Credit Notification.
Min 0 – Max *
Notification Interest
Interest
Reason
An element which may either use an embedded ISO Interest Type code; INDY
(Intraday) OVRN (Over Night) or a proprietary code. It is used to identifier a
particular interest type.
The optional Reason for which interest is applied.
The type of interest Rate defined as a Percentage and in an
Other form. Validity Range optionally defines an Amount, Credit
Debit Indicator and Currency.
The date range for which interest has been calculated.
From Date Time and To Date Time must be representing
when using this element.
Provides details on any tax applied to the Interest. Where optional
Identification describes the tax levied, additionally with a Rate and or
Amount as necessary.
+
-
Type
Rate
From
To
Date
Tax
673
```

## H0674

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=674|PDF 674]] · [[camt.054#Rekening dan ringkasan|Rekening dan ringkasan]]

**camt.054 Bank to Customer Debit Credit Notification – Transaction Summary**

```text
camt.054 Bank to Customer Debit Credit Notification – Transaction Summary
The Bank to Customer Debit Credit Notification message optional Transaction Summary provides a set of
nested element to summarize entry information. More commonly the Bank to Customer Debit Credit
Notification is reporting a single Debit or Credit transaction, where understandably the use of Transaction
Summary provides little value.
Each of the following element allow an optional total of entries either as a Number of
Entries and or as a Sum.
➢ Total Entries
➢ Total Credit Entries
➢ Total Debit Entries
➢ Total Entries Per Bank Transaction Code
In addition to the Number of Entries and Sum, the Total Entries Per Bank Transaction
Code requires the Bank Transaction Code element and optionally allows a variety of
other optional elements.
The Total Entries Per Bank Transaction Code element is unlimited (Max *)
whereby more that one Bank Transaction Code may be summarised.
Min 0 – Max 1
Notification Transaction Summary
Total Credit Entries
Total Entries
Total Debit Entries
Total Entries per Bank
Transaction Code
Min 0 – Max *
Min 1 – Max 1
674
```

## H0675

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=675|PDF 675]] · [[camt.054#Arti satu entri|Arti satu entri]]

**camt.054 Bank to Customer Debit Credit Notification – Entry**

```text
camt.054 Bank to Customer Debit Credit Notification – Entry
The Bank to Customer Debit Credit Notification message optional Entry provides a significant variety of
nested elements to represent the details associated with each Debit or Credit Entry.
Min 0 – Max *
Unlike the legacy MT 900 MT 910
confirmation messages, the
camt.054 has a number of
dedicated elements to capture a
variety of entry level data.
It also has an number of
enhancements on the legacy MT
confirmation message where
parties in the payment and
customer remittance information,
as examples, can provided to the
Account Owner.
Notification Entry
Entry
Reference
Min 0 – Max 1
Amount
Min 1 – Max 1
Credit
Debit
Indicator
Min 1 – Max 1
Reversal
Indicator
Min 0 – Max 1
Status
Min 1 – Max 1
Booking
Date
Min 0 – Max 1
Value
Date
Min 0 – Max 1
Account
Servicer
Reference
Min 0 – Max 1
Availability
Min 0 – Max *
Bank
Transaction
Code
Min 1 – Max 1
Commission
Waiver
Indicator
Min 0 – Max 1
Additional
Information
Indicator
Min 0 – Max 1
Amount
Details
Min 0 – Max 1
Charges
Min 0 – Max 1
Technical
Input
Channel
Min 0 – Max 1
Interest
Min 0 – Max 1
Card
Transactions
Min 0 – Max 1
Entry
Details
Min 0 – Max *
Additional
Statement
Information
Min 0 – Max 1
675
```

## H0676

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=676|PDF 676]] · [[camt.054#Arti satu entri|Arti satu entri]]

**camt.054 Bank to Customer Debit Credit Notification – Entry (continued)**

```text
camt.054 Bank to Customer Debit Credit Notification – Entry (continued)
Notification Entry
Entry
Reference
Min 0 – Max 1
Mandatory element representing the currency and amount of the entry. This can be compared
to Field 32A of the legacy MT 900 and MT 910.
Amount
Min 1 – Max 1
Mandatory element indicating whether the Amount entry is a DBIT (Debit) or CRDT (Credit) to
the account.
Credit
Debit
Indicator
Min 1 – Max 1
Indicates whether the entry is a result of a reversal. for example, an entry related to a pacs.004
Payment Return or reverses an error such as an incorrect value date applied to the entry.
Where the Reversal Indicator is Yes, the Credit Debit Indicator should be the opposite of the
original entry, for example original Credit Debit Indicator of CRDT would expect a reversal entry
Credit Debit Indicator of DBIT
Reversal
Indicator
Min 0 – Max 1
676
Entry
Reference
Unique reference for the booking entry, created by the Account Servicing Institution as a reference they
assign to identify the entry posted to the account.
```

## H0677

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=677|PDF 677]] · [[camt.054#Arti satu entri|Arti satu entri]]

**camt.054 Bank to Customer Debit Credit Notification – Entry (continued)**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
camt.054 Bank to Customer Debit Credit Notification – Entry (continued)
Notification Entry
Status BOOK is the only status that can be reversed using the Reverse Indicator
Noting CBPR+ usage guidelines
mandate the time zone that the
Date Time represents as an
offset against Universal Time
Coordinated (UTC)
Mandatory element representing the status using an external ISO Entry Status code for example BOOK is
used to confirm the entry is booked. Status
Min 1 – Max 1
Mandatory choice of Date or Date Time the entry was posted to the Account. Booking
Date
Min 0 – Max 1
Mandatory choice of Date or Date Time the entry
become available. This can be compared to Field 32A of
the legacy MT 900 and MT 910.
Value
Date
Min 0 – Max 1
Additional optional Reference typically assigned by the Account Servicer’s payment engine or
accounting platform. This reference would be used to query an entry.
Account
Servicer
Reference
Min 0 – Max 1
Indicates when the booked amount is available i.e., when it is available to be accessed. Availability
Min 0 – Max *
677
```

## H0678

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=678|PDF 678]] · [[camt.054#Mengelompokkan entri|Mengelompokkan entri]]

**camt.054 Bank to Customer Debit Credit Notification – Entry (continued)**

```text
camt.054 Bank to Customer Debit Credit Notification – Entry (continued)
Notification Entry Bank Transaction Code
Bank
Transaction
Code
The Bank Transaction Code
is designed to deliver a
harmonized set of codes,
which should be applied in
bank-to-customer cash account
reporting information. The bank
transaction code information
allows the account servicer to
correctly report a transaction,
which in its turn will help
account owners to perform
their cash management and
reconciliation operations. Domain
Family
Sub-Family
The structure of the Bank
Transaction Code has three levels:
Domain: Highest definition
level to identify the sub-
ledger. The domain defines
the business area of the
underlying transaction e.g.,
payment, securities etc.)
Family: Medium definition
level e.g. type of payment;
credit transfer, direct debit etc.
Sub-family: Lowest definition
level e.g. type of cheques;
draft etc.
Bank Transaction Codes are an
external code set defined in the Bank
Transaction Code combinations
external code sets.
Family
Domain
Sub Family
Min 1 – Max 1
678
```

## H0679

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=679|PDF 679]] · [[camt.054#Mengelompokkan entri|Mengelompokkan entri]]

**camt.054 Bank to Customer Debit Credit Notification – Bank Transaction Code descriptions**

```text
camt.054 Bank to Customer Debit Credit Notification – Bank Transaction Code
descriptions
The description of Bank Transaction Codes are
available to download from the ISO20022.org external
code list page. These include the descriptions for
Payments Domain Families and sub-families for both
Received and Issued Credit Transfers.
https://www.iso20022.org/external_code_list.page
Min 1 – Max 1
679
```

## H0680

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=680|PDF 680]] · [[camt.054#Mengelompokkan entri|Mengelompokkan entri]]

**camt.054 Bank to Customer Debit Credit Notification – Bank Transaction Code combinations**

```text
Bank Transaction Code - all permitted combinations of the BTC code sets
All codes in light grey are defined as the generic codes available for all Domains and Families
Domain Family SubFamily
D o m
a i n
C
o d e
E x t e r n a l B
a n k T r a n s a c t i o n D o m
a i n 1 C o d e
F a m
i l y C o d e
E x t e r n a l B
a n k T r a n s a c t i o n F a m
i l y 1 C
o d e
S u b F a m
i l y C
o d e
E x t e r n a l B
a n k T r a n s a c t i o n S u b F a m
i l y 1 C o d e
S t a t u s
S t a t u s D
a t e
Payments Issued Credit Transfers Cross-Border Credit Transfer PMNT ICDT XBCT New 27/4/2009
Payments Received Credit
Transfers
Cross-Border Credit Transfer PMNT RCDT XBCT New 27/4/2009
camt.054 Bank to Customer Debit Credit Notification – Bank Transaction Code
combinations
Bank Transaction Codes are an external code set defined in the Bank Transaction Code combinations external
code sets.
As an example a debit notification which relates to a cross-border payment initiated from an account would be
represented by:
Domain Family Sub-Family
PMNT (Payment) ICDT (Issued Credit Transfer) XBCT (Cross-Border Credit Transfer
680
```

## H0681

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=681|PDF 681]] · [[camt.054#Mengelompokkan entri|Mengelompokkan entri]]

**camt.054 Bank to Customer Debit Credit Notification – Entry (continued)**

```text
camt.054 Bank to Customer Debit Credit Notification – Entry (continued)
Notification Entry
Optional element indicating, as a Boolean, whether the entry is exempt from commission. This element is
not typically associated with Correspondent Banking payments
Optional element indicating whether the underlying transaction details are provided through a
separate message. Where the Message Name Identification represents the message used to
provide the additional information and Message Identification specifies the reference of the
message that provides the additional information.
Optional nested element which provides various elements to represent an aggregated
(consolidated) original amount. Where individual transaction amounts can be represented, if
required, within the Entry Detail set of elements.
This element is useful to capture original amount details where they are different to the Entry,
Amount, for example the Instructed Amount of the payment can be included, together with a
potential Currency Exchange rate, where necessary.
Optional nested element to provide information on charges either pre-advised or taken from the
entry.
Commission
Waiver
Indicator
Min 0 – Max 1
Additional
Information
Indicator
Min 0 – Max 1
Amount
Details
Min 0 – Max 1
Charges
Min 0 – Max 1
681
```

## H0682

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=682|PDF 682]] · [[camt.054#Mengelompokkan entri|Mengelompokkan entri]]

**camt.054 Bank to Customer Debit Credit Notification – Entry (continued)**

```text
camt.054 Bank to Customer Debit Credit Notification – Entry (continued)
Notification Entry
Optional element which may either use an external ISO Technical Input Channel code or a proprietary code
used to represent the technical channel used to input the entry. Technical
Input
Channel
Min 0 – Max 1
Optional nested element detailing any interest accrued as part of an aggregated (consolidated) entry
amount.
Interest
Min 0 – Max 1
Optional nested element which provides details associated with a card transaction such as the
card number, card brand etc.
Card
Transactions
Min 0 – Max 1
Additional optional nested element containing details on the entry. See dedicated section on
Entry Details.
Entry
Details
Min 0 – Max *
Additional
Statement
Information
Additional optional element to represent further information related to the account
statement.
Min 0 – Max 1
682
```

## H0683

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=683|PDF 683]] · [[camt.054#Dari notifikasi ke transaksi|Dari notifikasi ke transaksi]]

**camt.054 Bank to Customer Debit Credit Notification – Entry Details**

```text
camt.054 Bank to Customer Debit Credit Notification – Entry Details
The Bank to Customer Debit Credit Notification message optional Entry Details provides a variety of nested
elements to represent the details associated with each Entry.
Min 0 – Max *
Notification Entry Entry Details
Transaction Details
Batch
683
Batch provides details on batched transactions such as the total Number of Transactions
the batched entry (sometimes referred to as a consolidated entry) represents.
Transaction Details is a significant nested element which represents information on the
underlying transaction.
```

## H0684

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=684|PDF 684]] · [[camt.054#Dari notifikasi ke transaksi|Dari notifikasi ke transaksi]]

**camt.054 Bank to Customer Debit Credit Notification – Transaction Details**

```text
camt.054 Bank to Customer Debit Credit Notification – Transaction Details
When the Bank to Customer Debit Credit Notification message optional Entry Details is utilized the nested
Transaction Details element is mandatory.
Transaction Details has a variety of nested elements closely associated with Entry level
elements. The References element however is nested to include a variety of references
related to the entry including for example the UETR
Min 0 – Max *
Notification Entry Entry Details Transaction Details
$
Min 1 – Max 1
Additionally Transaction Details also has a variety of elements capturing details from the underlying
transaction, which amongst other business transactions includes payment transaction data. For example
Remittance Information and Related Parties
Reference
Min 1 – Max 1
Amount
Min 1 – Max 1
Credit
Debit
Indicator
Min 1 – Max 1
Amount
Details
Min 0 – Max 1
Availability
Min 0 – Max*
Bank
Transaction
Code
Min 0 – Max 1
Charges
Min 0 – Max 1
Interest
Min 0 – Max 1
684
```

## H0685

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=685|PDF 685]] · [[camt.054#Dari notifikasi ke transaksi|Dari notifikasi ke transaksi]]

**camt.054 Bank to Customer Debit Credit Notification – Related Parties & Related Agents**

```text
camt.054 Bank to Customer Debit Credit Notification – Related Parties & Related
Agents
The Bank to Customer Debit Credit Notification message Related Parties and Related Agents represents a
set of optional nested elements related to the underlying transaction. Where the Entry Details (the set of
elements Related Parties/Agents belongs to) relate to a Payment, Clearing and Settlement (pacs) message,
parties in the pacs messages can be transferred into the Cash Management (camt) message.
These Related Parties include :
• Instructing Party
• Debtor
• Debtor Account
• Ultimate Debtor
• Creditor
• Creditor Account
• Ultimate Creditor
These Related Agents include :
• Instructing Agent
• Instructed Agent
• Debtor Agent
• Creditor Agent
• Intermediary Agent 1
• Intermediary Agent 2
• Intermediary Agent 3
Trading Party is also present in the Related Parties elements, and the following are present in the Related Agents elements:
Receiving Agents, Delivering Agent, Issuing Agent and Settlement Place. Although these elements are not directly
associated with a payment, as a Customer receiving a Statement related to other Business Domains e.g. a Security
Settlement, it could be conceivable that these optional CBPR+ element may be populated
Notification Entry Entry Details Transaction Details
Related Agents
Related Parties
Min 0 – Max 1 Min 0 – Max 1
685
```

## H0686

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=686|PDF 686]] · [[camt.054#Dari notifikasi ke transaksi|Dari notifikasi ke transaksi]]

**camt.054 Bank to Customer Debit Credit Notification – other underlying data**

```text
camt.054 Bank to Customer Debit Credit Notification – other underlying data
The Bank to Customer Debit Credit Notification message Entry Details have a number of additional elements
beyond Related Parties and Related Agents to capture information from the underlying payment.
Notification Entry Entry Details Transaction Details
These are:
• Local Instrument
• Purpose
• Related Remittance Information
• Remittance Information
• Related Dates such as the Interbank Settlement Date
• Tax
Remittance Information as an end-to-end element should be passed unaltered from Payment Initiation
(pain) into the Payment, Clearing and Settlement (pacs) message and onto the Bank to CustomerAccount
Statement (camt) The Bank to Customer Debit Credit Notification may also capture this information. The
Remittance Information element is common to these message sets.
For Payment Return (pacs.004) it is also possible to capture Return Information which
includes:
• The Original Bank Transaction Code of the original Entry
• The Originator of the return from the pacs.004
• And the Reason code.
686
```

## H0687

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=687|PDF 687]] · [[camt.054#Dari notifikasi ke transaksi|Dari notifikasi ke transaksi]]

**camt.054 Bank to Customer Debit Credit Notification – other underlying data (continued)**

```text
camt.054 Bank to Customer Debit Credit Notification – other underlying data (continued)
It should also be mentioned that the Bank to Customer Credit Debit Notification message Entry Details have
a number of additional elements which capture information from transactions in other business domains
beyond payments, as well as have an element to capture Additional Transaction Information.
Notification Entry Entry Details Transaction Details
These are:
• Related Quantity
• Financial Instrument Identification
• Corporate Action
• Safekeeping Account
• Cash Deposit
• Card Transactions
687
```

## H0688

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=688|PDF 688]] · [[camt.054#Tiga latihan utama|Tiga latihan utama]]

**Index of camt.054 Use Cases**

```text
Index of camt.054 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Debit/Credit Notification related to a Serial Customer Payments
Use Case c.54.1.1 – Customer Debit/Credit Notification (camt.054) of a Customer Credit Transfer (pacs.008)
Debit/Credit Notification related to a Serial Financial Institution Payments
Use Case c.54.2.1 – Customer Debit/Credit Notification (camt.054) of a FI to FI Credit Transfer (pacs.009)
Debit/Credit Notification related to a Cover Method Payments
Use Case c.54.3.1 – Customer Debit/Credit Notification (camt.054) of a payment using the cover method
688
```

## H0689

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=689|PDF 689]] · [[camt.054#Tiga latihan utama|Tiga latihan utama]]

**Customer Debit/Credit Notification (camt.054) of a Customer Credit Transfer (pacs.008)**

**Cara membaca kasus** · Bandingkan notifikasi pada rekening sumber dan tujuan transfer nasabah. Cocokkan arah setiap entri terhadap rekening yang bersangkutan.

```text
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
Customer Debit/Credit Notification (camt.054) of a Customer Credit Transfer
(pacs.008)
pacs.008
camt.054
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
3
4
2b
pacs.008 pacs.008
2 Agent D credits the account of
the Creditor, providing a credit
notification using the camt.054
camt.054
3 4 5
2b
Agent A provides a debit
notification to the debtor using the
camt.054 to confirm their account
has been debited for the payment
initiation request. This notification
may compliment additional status
information or statement report
messages
5
A D B C
Use Case c.54.1.1
689
```

## H0690

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=690|PDF 690]] · [[camt.054#Tiga latihan utama|Tiga latihan utama]]

**Customer Debit/Credit Notification (camt.054) of a FI to FI Credit Transfer (pacs.009)**

**Cara membaca kasus** · Pemberitahuan tentang transfer lembaga ditujukan kepada pemilik rekening bank. Cari identitas lembaga yang rekeningnya berubah.

```text
Customer Debit/Credit Notification (camt.054) of a FI to FI Credit Transfer
(pacs.009)
1
1
Agent A as the Debtor initiates
a payment instruction to the
Debtor Agent (Agent B)
2a
Debtor Agent (B) debits the
account of Agent A and
initiates a serial payment
towards the Creditor (Agent D)
using Agents C as an
intermediary.
2b
pacs.009
2
camt.053
Creditor Agent (C) credits the
account of Agent D and
provides a credit notification
(camt.054) in addition to an
account statement (camt.053)
camt.054
camt.054
3
3
Debtor Agent (Agent B)
provides a debit notification to
the debtor using the camt.054
to confirm their account has
been debited for the payment
initiation request. This
notification may be
complimented by an additional
status information message.
But typically will be compliment
by an end of business day
statement report messages
2b
B C
Use Case c.54.2.1
690
A D
```

## H0691

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=691|PDF 691]] · [[camt.054#Tiga latihan utama|Tiga latihan utama]]

**Customer Debit/Credit Notification (camt.054) of a payment using the cover method**

**Cara membaca kasus** · Dana cover tiba di C untuk D. D dapat menerima notifikasi lalu mengkredit pelanggan dan mengirim notifikasi lain. Dua entri ini bukan duplikat.

```text
Upon receipt of the credit notification
(camt.054) confirming settlement of the
covering payment, Agent D may chose
to process the pacs.008 (if not already
done so) and apply a credit to the
Creditor.
Agent D may also provide a credit
notification (camt.054) to the Creditor.
Agent C produces an end of day
account statement report. An optional
real time notifications e.g. advice of
credit may have also been created at
the time of the credit posting
Agent C receives the payment and
credits the account of Agent D and
provides a credit notification (camt.054)
Agent B processes the payment
on Agent C
Customer Debit/Credit Notification (camt.054) of a payment using the cover
method
pacs.008
pacs.002
pacs.009.cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2a
Debtor Agent (A) initiates a
payment using the cover method
to the Creditor Agent (D)
2a
2b
2b
In parallel the Debtor Agent (A)
initiates a coving payment to
credit the account of Agent (D)
with their correspondent (Agent
C)
3a
6
6
4 3b
3a
5
camt.054
Agent B provides a debit notification
to Agent A using the camt.054 to
confirm their account has been
debited for the payment initiation
request. This notification may be
complimented by an additional status
information message or statement
report messages
3b
4
5
A D
B C
Use Case c.54.3.1
Intraday Credit Notification is
required when using the cover
method unless an alternative
mechanism of confirming the
credit to the pacs.009 cov
Creditor is agreed e.g. gpi
Tracker update.
691
```
