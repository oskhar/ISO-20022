---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 550
halaman_akhir: 596
msg_def: "camt.052.001.08"
biz_svc: "swift.cbprplus.04"
---

# Sumber camt.052

Kembali ke [[camt.052]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0550

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=550|PDF 550]] · [[camt.052#Laporan sementara|Laporan sementara]]

**camt.052**

```text
camt.052
Bank to Customer
Account Report
550
```

## H0551

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=551|PDF 551]] · [[camt.052#Laporan sementara|Laporan sementara]]

**camt.052 Bank to Customer Account Report**

```text
camt.052 Bank to Customer Account Report
camt.052
Group Header
Report
The Bank To Customer Account Report
message is sent by the account servicer to
an account owner or to a party authorised by
the account owner to receive the message.
It can be used to inform the account owner,
or authorised party, of:
• entries reported to the account (Intraday
Statement)
• account balance information (Account
Balance Report)
• or both.
for a given point in time.
The Bank to CustomerAccount Report is restricted to a single account
statements per InterAct message (100,000 bytes)
This message must be bilaterally agreed between the Account Servicing
Institution and the Account owner, and is establish by an RMA business profile.
551
```

## H0552

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=552|PDF 552]] · [[camt.052#Laporan sementara|Laporan sementara]]

**High-Level Bank to Customer Account Report (camt.052)**

```text
High-Level Bank to Customer Account Report (camt.052)
Role of the CreditorAgent and Creditor in the payment changes by description in the Bank to CustomerAccount Report
message to Account Servicer and Account Owner. Whereby the report is send by the Account Servicer to the Account
Owner and or authorised party. This message is used to inform the account owner, or authorised party, of the entries
reported to the account, and/or to provide the owner with balance information on the account at a given point in time.
pacs.008
pacs.002
pacs.008
camt.052
camt.052
camt.052
camt.052
A B C
camt.052
552
```

## H0553

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=553|PDF 553]] · [[camt.052#Alamat laporan|Alamat laporan]]

**Group Header**

```text
Group Header
553
```

## H0554

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=554|PDF 554]] · [[camt.052#Alamat laporan|Alamat laporan]]

**camt.052 Bank to Customer Account Report - Message Identification**

```text
camt.052 Bank to Customer Account Report - Message Identification
Each ISO 20022 cash management reporting message has a Message Identification element,
located in the Group Header. This 35 character identifier is a point-to-point reference used to
unambiguously identify the message.
For Cash Management (camt) messages the Message Identification has no exact equivalent in
the legacy MT Customer Statement message. However, the Transaction Reference Number
(Field 20) could be considered a similar comparison.
Group Header Message Identification
554
```

## H0555

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=555|PDF 555]] · [[camt.052#Alamat laporan|Alamat laporan]]

**camt.052 Bank to Customer Account Report – Creation DateTime**

```text
camt.052 Bank to Customer Account Report – Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
555
```

## H0556

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=556|PDF 556]] · [[camt.052#Alamat laporan|Alamat laporan]]

**camt.052 Bank to Customer Account Report – Message Recipient**

```text
camt.052 Bank to Customer Account Report – Message Recipient
The Bank to Customer Account Report Message Recipient nested element provides details of the party
authorised by the Account Owner to receive the Account Report.
This element should only be used to identify the Message Recipient when different from the account
owner, which is implied by the usage of COPY in the Copy Duplicate Indicator within the nested
Statement element.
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
may be used to capture information related to this party.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
556
```

## H0557

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=557|PDF 557]] · [[camt.052#Alamat laporan|Alamat laporan]]

**camt.052 Bank to Customer Account Report – Original Business Query**

```text
camt.052 Bank to Customer Account Report – Original Business Query
The Bank to Customer Account Report Original Business Query element identifies a query to generate
a report, for example a camt.060 Account Reporting Request.
Where Original Business Query is used the original Message identification (i.e.,
the message identification of the camt.060 message) is required.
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
557
```

## H0558

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=558|PDF 558]] · [[camt.052#Alamat laporan|Alamat laporan]]

**camt.052 Bank to Customer Account Report – Additional Information**

```text
camt.052 Bank to Customer Account Report – Additional Information
The Bank to Customer Account Report Additional Information element represents further details
related to the account statement.
In accordance to the usage in the camt.053 this element could be used to
describe additional information to distinguish the different camt.052 usage i.e.,
where the report is only reporting an intraday balance, intraday entries or both.
Unlike the camt.053 there is no recommended identification string to represent
usage.
Group Header Additional Information
Min 0 – Max 1
Additional Information is a textual element restricted in CBPR+ to 500
characters.
558
```

## H0559

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=559|PDF 559]] · [[camt.052#Laporan berhalaman|Laporan berhalaman]]

**Report**

```text
Report
559
```

## H0560

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=560|PDF 560]] · [[camt.052#Laporan berhalaman|Laporan berhalaman]]

**camt.052 Bank to Customer Account Report - Report**

```text
camt.052 Bank to Customer Account Report - Report
The Bank to Customer Account Report Report element provides information related to an account, most
typically associated with intraday account entries and or accounting balances (where entries have been
processed on the account). The report element can be used to advise entries reported to the account
(Intraday Statement), account balance information (Account Balance Report) or both.
Report
Min 1 – Max 1
The Report element has been restricted to one account report. To report additional accounts to
the Account Owner this would need to occur via a separate message in a similar way to the
legacy MT 942.
It should also be noted the Account Report message is modelled identically to the
Account Statement (camt.053) therefore where used as an intraday transaction report
the content can be capture identically to the statement at the close of the business day,
in the Account Statement (camt.053)
560
```

## H0561

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=561|PDF 561]] · [[camt.052#Laporan berhalaman|Laporan berhalaman]]

**camt.052 Bank to Customer Account Report – Report sent over multiple messages**

```text
camt.052 Bank to Customer Account Report – Report sent over multiple messages
Similar to the legacy MT Intraday Reporting message (i.e., 942) the camt.052
Bank to Customer Account Report is constrained in CBPR+ by the FINplus
service’s message size. Consideration therefore need to be given (when
reporting transactional information) to identifying; the report order, the report
correlation and the last report page.
D
camt.052 1
camt.052 2
camt.052 3
When reporting the Balance together with Transaction entries, it is recommended to include the balance detail/s on the last report.
Of course, where reporting only balance/s i.e. only a balance report (no entries) the data content will be contain in a single message.
Report Pagination Legal Sequence Number
Electronic Sequence Number
Account (Identifier and Currency)
Report Pagination, Last Page Indicator
Balance Type ITAV (where balance
information is also reported)
1 Report Pagination
Page 1
Last Page No
Electronic Sequence Number 16
Legal Sequence Number 3
Account
Id 12345
Currency EUR
Entry
…..
2 Report Pagination
Page 2
Last Page No
Electronic Sequence Number 16
Legal Sequence Number 3
Account
Id 12345
Currency EUR
Entry
….
3 Report Pagination
Page 3
Last Page Yes
Electronic Sequence Number 16
Legal Sequence Number 3
Account
Id 12345
Currency EUR
Balance
ITAV Interim Available
Entry
……
Report Order: identifying the order in which
statements should be processed or
reconstituted. Options:
Report Correlation: identifying statement
which relate to each other for a given statement
period. Options:
Last Report: identifying when no further
statements for a given period are expected i.e.
period statement in finalised. Options:
561
```

## H0562

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=562|PDF 562]] · [[camt.052#Laporan berhalaman|Laporan berhalaman]]

**camt.052 Bank to Customer Account Report - Identification**

```text
camt.052 Bank to Customer Account Report - Identification
The Bank to Customer Account Report message Identification provides a mandatory element to identify the
statement
Unique reference assigned by the account servicer to
unambiguously identify the account report. Directly
comparable with the Transaction Reference Number
(Field 20) of the legacy MT statement message.
Min 1 – Max 1
Report Identifier
562
```

## H0563

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=563|PDF 563]] · [[camt.052#Laporan berhalaman|Laporan berhalaman]]

**camt.052 Bank to Customer Account Report – Report Pagination**

```text
camt.052 Bank to Customer Account Report – Report Pagination
The Bank to Customer Account Report message Report Pagination element provides the page number of
the report.
Min 1 – Max 1
Report Report Pagination
Page Number
Last Page indicator
Report Pagination includes the Page Number and Last Page indicator elements.
For example, a Page Number of 2 represents the current account report, being the
second page of the and implying a previous account report page had been sent. The
Last Page indicator further implies whether more pages are expected
Min 1 – Max 1 Min 1 – Max 1
563
Noted: as Report Pagination is required, even if there is only one page to the report
being sent. Both the Page Number and Last Page indicator will need to be provided
i.e., 1 and Yes.
```

## H0564

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=564|PDF 564]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report - Electronic Sequence Number**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
camt.052 Bank to Customer Account Report - Electronic Sequence Number
The mandatory element Electronic Sequence Number in the Bank to Customer Account Report message
allows the Account Servicer to assign a number to each Report which should increment by 1 for each
electronic statement report sent.
This element allows easy recognition of the Report order, equivalent to the legacy Field
28C Statement Number. The sequence should increment for each camt.052 message sent
to the Account Owner or Authorised Party this number must be the same value where the
statement continues over multiple pages (Report Pagination) of the report for a give
account.
Should this sequence number be reset by the Account Servicer, this should not occur
more frequently than once a day. Likewise, this 18 digit counter could be incremented to
its maximum value before it’s reset.
1
2
3
45
Min 1 – Max 1
The use of Electronic Sequence Number and the sequence reset logic should be
bilaterally agreed been the Account Servicer and the Account Owner.
Report Electronic Sequence Number
564
U
```

## H0565

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=565|PDF 565]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report - Reporting Sequence**

```text
camt.052 Bank to Customer Account Report - Reporting Sequence
The Bank to Customer Account Report message Reporting Sequence specifies the choice of identification
sequences. This can be used as an alterative to the Report Pagination or Electronic Sequence Number as a
way to identify the report order, which is not confined to numeric values.
Min 0 – Max 1
Report Report Sequence
565
camt.060
camt report
The Reporting Sequence may be provided in the camt.060
Account Reporting request to specify, for example, a range
of Statements to be sent. Alternatively, Account Reports
can often be produced on a bilaterally agreed period basis.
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
```

## H0566

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=566|PDF 566]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report - Legal Sequence Number**

```text
camt.052 Bank to Customer Account Report - Legal Sequence Number
The Bank to Customer Account Report message Legal Sequence Number allows the Account Servicer to
assign a number to each report which should increment by 1 for each Report sent.
Min 0 – Max 1
Where the Intraday Account Report uses multiple camt.052 messages for a given report
period the Legal Sequence Number must be the same number in each report message
during that reporting period. This element can be considered an equivalent to the legacy
Field 28C Statement Number
Report Legal Sequence Number
566
U
```

## H0567

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=567|PDF 567]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report - Creation Date Time**

```text
camt.052 Bank to Customer Account Report - Creation Date Time
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Report Creation Date Time
567
```

## H0568

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=568|PDF 568]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report – From To Date**

```text
camt.052 Bank to Customer Account Report – From To Date
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
The Bank to Customer Account Report message From to Date allows the Account Servicer to specify the
start date time and end date time applicable to the intraday account entries and or accounting balances
being reported.
For intraday account reports this is an important attribute that allows the account owner to understand the
period for which the report applies. The element is not mandatory as the report may only contain the
balance, whereby the report Creation DateTime may be used to identify the date and time associated to the
balance.
Where From to Date is used the From Date Time and To Date Time become mandatory elements.
Min 0 – Max 1
10
Min 1 – Max 1 Min 1 – Max 1
Report
From to Date
To Date Time
568
```

## H0569

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=569|PDF 569]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report – Copy Duplicate Indicator**

```text
camt.052 Bank to Customer Account Report – Copy Duplicate Indicator
The Bank to Customer Account Report message Copy Duplicate Indicator is used as a choice to identify
additional reports from the original sent to the Account Owner.
COPY
DUPL
CODU
Min 0 – Max 1
COPY is used when a copy of the report is sent to an Authorised Third Party, such as a
company head office, parent entity, or an institution providing additional service.
DUPL is used when a duplicate of the report is sent to the Account Owner, this
resubmission may have been requested using the camt.060 or an alternative channel
such as via internet banking or customer service request.
CODU is used when a duplicate of a report copy is sent to an Authorised Third Party, this
resubmission may have been requested using the camt.060 or an alternative channel
such as via internet banking or customer service request. It may also be requested by the
Account Owner on behalf of the Authorised Third Party, depending on the arrangement in
place with the Account Servicer.
Report Copy Duplicate Indicator
569
```

## H0570

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=570|PDF 570]] · [[camt.052#Urutan dan periode|Urutan dan periode]]

**camt.052 Bank to Customer Account Report – Reporting Source**

```text
camt.052 Bank to Customer Account Report – Reporting Source
The Bank to Customer Account Report message Reporting Source allows the Account Servicer to define
the source of the intraday account entry and or account balance report, typically associated with an
application.
Min 0 – Max 1
Reporting Source utilises the external Reporting Source code list. For example ACCT
represents a statement or report based on accounting data, whereas DEPT represents a
cash or deposit system.
Where the source of the statement is functionally required by the consumer of the
statement i.e., the Account Owner or authorised Third Party, the codes used should be
bilaterally agreed.
Report Reporting Source
570
```

## H0571

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=571|PDF 571]] · [[camt.052#Lingkup saldo|Lingkup saldo]]

**camt.052 Bank to Customer Account Report - Account**

```text
camt.052 Bank to Customer Account Report - Account
Account
The Bank to Customer Account Report message Account provides nested elements to identify the account
for which debit and credit entries have been made. The following two mandatory elements are nested
beneath Account.
Min 1 – Max 1
Report Account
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
571
```

## H0572

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=572|PDF 572]] · [[camt.052#Lingkup saldo|Lingkup saldo]]

**camt.052 Bank to Customer Account Report - Account (continued)**

```text
camt.052 Bank to Customer Account Report - Account (continued)
Account
The Bank to Customer Account Report message mandatory Account also provides a number of optional
nested element to identify the account for which debit and credit entries have been made.
Name
The Name of the Account, as Assigned by the servicing
institution.
Min 1 – Max 1 Min 0 – Max 1
Report Account
An element which may either use an external ISO Cash Account Type code or
a proprietary code. It is used to identifier a particular type of account. Type
A nested element which contains a Proxy Identifier
together with the Proxy Type represented by either use an
external ISO Proxy Account Type code or a proprietary
code.
Proxy
A nest element that contains the Party that legally owns the
account.
Owner
A nested element which identifies the Financial Institution who manages the
account, booking entries, balances etc.
Servicer
572
```

## H0573

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=573|PDF 573]] · [[camt.052#Lingkup saldo|Lingkup saldo]]

**camt.052 Bank to Customer Account Report – Related Account**

```text
camt.052 Bank to Customer Account Report – Related Account
The Bank to Customer Account Report message Related Account allows the identification of a related parent
account for the account report. For example sweeping, pooling or virtual account for which the report is
produced can identify the parent account they hierarchically relate to.
Min 0 – Max 1
Report Related Account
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
573
```

## H0574

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=574|PDF 574]] · [[camt.052#Lingkup saldo|Lingkup saldo]]

**camt.052 Bank to Customer Account Report – Interest**

```text
camt.052 Bank to Customer Account Report – Interest
The Bank to Customer Account Report message Interest provides interest information that applies to the
account.
Min 0 – Max *
Report Interest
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
574
```

## H0575

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=575|PDF 575]] · [[camt.052#Saldo mana|Saldo mana]]

**camt.052 Bank to Customer Account Report - Balance**

```text
Balance
camt.052 Bank to Customer Account Report - Balance
Balance amount.
Embedded code CRDT (Credit balance) DBIT (Debit balance)
The Bank to Customer Account Report message optional Balance is a nested element to define the account
balance at a specific point in time. The following four elements nested beneath Balance are mandatory
A nested element which may either use an external ISO Balance Type
code or a proprietary code. For example, OPAV – Opening Available.
Additionally, a Sub Type represented by either use an external ISO
Balance Sub Type code or a proprietary code, may be used.
The Balance element is unlimited (Max *) whereby more than one Type of
balance may be reported
A nested element representing the Date and the DateTime (with UTC
offset) of the balance
Min 0 – Max *
Min 1 – Max 1
Report Balance
Type
Amount
Credit
Debit
Indicator
Date
575
```

## H0576

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=576|PDF 576]] · [[camt.052#Saldo mana|Saldo mana]]

**camt.052 Bank to Customer Account Report – Balance Type code**

```text
camt.052 Bank to Customer Account Report – Balance Type code
Code Name Definition
MT 941
Comparison
CLAV ClosingAvailable Closing balance of amount of money that is at the disposal of the account owner on the date specified. Field 64
CLBD ClosingBooked
Balance of the account at the end of the pre-agreed account reporting period. It is the sum of the opening
booked balance at the beginning of the period and all entries booked to the account during the pre-agreed
account reporting period.
Field 62F
FWAV ForwardAvailable Forward available balance of money that is at the disposal of the account owner on the date specified. Field 65
INFO Information Balance for informational purposes. No equivalent
ITAV InterimAvailable
Available balance calculated in the course of the account servicer's business day, at the time specified, and
subject to further changes during the business day. The interim balance is calculated on the basis of booked
credit and debit items during the calculation time/period specified.
Field 64
ITBD InterimBooked
Balance calculated in the course of the account servicer's business day, at the time specified, and subject to
further changes during the business day. The interim balance is calculated on the basis of booked credit and
debit items during the calculation time/period specified.
Field 62F
OPAV OpeningAvailable Opening balance of amount of money that is at the disposal of the account owner on the date specified. No equivalent
OPBD OpeningBooked
Book balance of the account at the beginning of the account reporting period. It always equals the closing
book balance from the previous report.
Field 60F
PRCD PreviouslyClosedBooked
Balance of the account at the previously closed account reporting period. The opening booked balance for the
new period has to be equal to this balance.
Usage: the previously booked closing balance should equal (inclusive date) the booked closing balance of the
date it references and equal the actual booked opening balance of the current date.
No equivalent
XPCD Expected
Balance, composed of booked entries and pending items known at the time of calculation, which projects the
end of day balance if everything is booked on the account and no other entry is posted.
No equivalent
Balance Type code are used within the nested Balance element to represent the type/s of balance being
reported. In comparison the legacy MT 941 utilizes different Fields and Tag options to represent a number of
these Balance Types. The below extract from the externalised ISO Balance Type code list compares the code
with the population of the equivalent information in the Legacy MT 941 Balance Report.
Report Balance Type
Take me to an implementation example involving Balance Type codes
576
```

## H0577

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=577|PDF 577]] · [[camt.052#Saldo mana|Saldo mana]]

**camt.052 Bank to Customer Account Report – Balance (continued)**

```text
camt.052 Bank to Customer Account Report – Balance (continued)
The Bank to Customer Account Report message mandatory Balance also provides the optional set of nested
element to define a Credit Line
The true/false Boolean of Included to clearly determine whether the Credit Line Amount is
included in the balance is mandatory in the set of Credit Line element.
Additionally, the following optional nested element may be used to identify:
• The Type of Credit Line, which may either use an external ISO Credit Line Type
code or a proprietary code.
• A set of elements to provide Credit Line details
• The Amount (Currency and Amount) of the Credit Line
• The Date (nested as Date, DateTime) of the Credit Line, provided to distinguish
where multiple Credit Line exist.
The Credit Line element is unlimited (Max *) whereby more that one Credit Line
may be reported, the Date becomes an important element to distinguish between
different Credit Lines.
Min 1 – Max *
Report Balance
The final optional nested element within Balance is the Availability of the booked amount i.e., when it is available to be
accessed.
Credit Line
Type
Amount
Credit Debit Indicator
Date
Availability
Min 0 – Max *
577
```

## H0578

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=578|PDF 578]] · [[camt.052#Saldo mana|Saldo mana]]

**camt.052 Bank to Customer Account Report – Transaction Summary**

```text
camt.052 Bank to Customer Account Report – Transaction Summary
The Bank to Customer Account Report message optional Transaction Summary provides a set of nested
element to summarize entry information. Where the intraday account entries and or accounting balances are
reported using multiple camt.052 messages for a given reporting period the Transaction Summary should only
be included on the first Report message (Balance Type OPBD with no Balance Sub Type) summarizing the whole
Statement Report (entire statement period) This aligns with the Common Global Implementation (CGI) where a Transaction
Summary, if provided, would appear before the first Entry elements.
The Total Entries Per Bank Transaction Code element is unlimited (Max *)
whereby more that one Bank Transaction Code may be summarised.
Min 0 – Max 1
Report Transaction Summary
Total Credit Entries
Total Entries
Total Debit Entries
Total Entries per Bank
Transaction Code
Each of the following element allow an optional total of entries either as a Number of
Entries and or as a Sum.
➢ Total Entries
➢ Total Credit Entries
➢ Total Debit Entries
➢ Total Entries Per Bank Transaction Code
In addition to the Number of Entries and Sum, the Total Entries Per Bank Transaction
Code requires the Bank Transaction Code element and optionally allows a variety of
other optional elements.
Min 0 – Max *
Min 1 – Max 1
578
```

## H0579

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=579|PDF 579]] · [[camt.052#Entri|Entri]]

**camt.052 Bank to Customer Account Report – Entry**

```text
camt.052 Bank to Customer Account Report – Entry
The Bank to Customer Account Report message optional Entry provides a significant variety of nested
elements to represent the details associated with each Entry. For active accounts which have intraday entries
posted across them, this set of nested elements is arguably the most relevant for the account owner and in
many way is comparable with the MT 942 Field 61 Statement Line.
Min 0 – Max *
Unlike the legacy MT Interim
Transaction Report message, the
camt.052 has a number of
dedicated elements to capture a
variety of entry level data.
It also has a number of
enhancements on the legacy MT
Interim Transaction Report
message where parties in the
payment and customer remittance
information, as examples, can
provided to the Account Owner.
Report Entry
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
Min 1 – Max 1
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
579
```

## H0580

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=580|PDF 580]] · [[camt.052#Entri|Entri]]

**camt.052 Bank to Customer Account Report – Entry (continued)**

```text
camt.052 Bank to Customer Account Report – Entry (continued)
Report Entry
Entry
Reference
Unique reference for the booking entry, created by the Account Servicing Institution as a reference they
assign to identify the entry posted to the account.
Min 0 – Max 1
Amount
Mandatory element representing the currency and amount of the entry. This can be compared
to Field 61 subfield 4 and 5 of the legacy MT 942.
Min 1 – Max 1
Credit
Debit
Indicator
Mandatory element indicating whether the Amount entry is a DBIT (Debit) or CRDT (Credit) to
the account. This can be compared to Field 61 subfield 3 of the legacy MT 942.
Min 1 – Max 1
Reversal
Indicator
Indicates whether the entry is a result of a reversal. for example, an entry related to a pacs.004
Payment Return or reverses an error such as an incorrect value date applied to the entry.
Where the Reversal Indicator is Yes, the Credit Debit Indicator should be the opposite of the
original entry, for example original Credit Debit Indicator of CRDT would expect a reversal entry
Credit Debit Indicator of DBIT. This can be compared to Field 61 subfield 3 of the legacy MT 942
where a reversal code may be used.
Min 0 – Max 1
580
```

## H0581

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=581|PDF 581]] · [[camt.052#Entri|Entri]]

**camt.052 Bank to Customer Account Report – Entry (continued)**

```text
camt.052 Bank to Customer Account Report – Entry (continued)
Report Entry
Noting CBPR+ usage guidelines
mandate the time zone that the
Date Time represents as an
offset against Universal Time
Coordinated (UTC)
Mandatory element representing the status using an external ISO Entry Status code for example BOOK is
used to confirm the entry is booked.
Status BOOK is the only status that can be reversed using the Reverse Indicator
Status
Min 1 – Max 1
Mandatory choice of Date or Date Time the entry was posted to the Account. This can be
compared to Field 61 subfield 2 of the legacy MT 942.
Booking
Date
Min 0 – Max 1
Mandatory choice of Date or Date Time the entry
become available. This can be compared to Field 61
subfield 1 of the legacy MT 942.
Value
Date
Min 1 – Max 1
Additional optional Reference typically assigned by the Account Servicer’s payment engine or
accounting platform. This reference would be used to query an entry. This can be compared to
Field 61 subfield 8 of the legacy MT 942.
Account
Servicer
Reference
Min 0 – Max 1
Indicates when the booked amount is available i.e., when it is available to be accessed. Availability
Min 0 – Max *
581
```

## H0582

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=582|PDF 582]] · [[camt.052#Entri|Entri]]

**camt.052 Bank to Customer Account Report – Entry (continued)**

```text
camt.052 Bank to Customer Account Report – Entry (continued)
Report Entry Bank Transaction Code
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
582
```

## H0583

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=583|PDF 583]] · [[camt.052#Kategori|Kategori]]

**camt.052 Bank to Customer Account Report – Bank Transaction Code descriptions**

```text
camt.052 Bank to Customer Account Report – Bank Transaction Code descriptions
The description of Bank Transaction Codes are
available to download from the ISO20022.org external
code list page. These include the descriptions for
Payments Domain Families and sub-families for both
Received and Issued Credit Transfers.
https://www.iso20022.org/external_code_list.page
Min 1 – Max 1
583
```

## H0584

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=584|PDF 584]] · [[camt.052#Kategori|Kategori]]

**camt.052 Bank to Customer Account Report – Bank Transaction Code combinations**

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
camt.052 Bank to Customer Account Report – Bank Transaction Code combinations
Bank Transaction Codes are an external code set defined in the Bank Transaction Code combinations external
code sets.
As an example a debit statement transaction which relates to a cross-border payment initiated from an account
would be represented by:
Domain Family Sub-Family
PMNT (Payment) ICDT (Issued Credit Transfer) XBCT (Cross-Border Credit Transfer
584
```

## H0585

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=585|PDF 585]] · [[camt.052#Kategori|Kategori]]

**camt.052 Bank to Customer Account Report – Entry (continued)**

```text
camt.052 Bank to Customer Account Report – Entry (continued)
Report Entry
Commission
Waiver
Indicator
Optional element indicating, as a Boolean, whether the entry is exempt from commission. This element is
not typically associated with Correspondent Banking payments
Min 0 – Max 1
Optional element indicating whether the underlying transaction details are provided through a
separate message. Where the Message Name Identification represents the message used to
provide the additional information and Message Identification specifies the reference of the
message that provides the additional information.
Additional
Information
Indicator
Min 0 – Max 1
Optional nested element which provides various elements to represent an aggregated
(consolidated) original amount. Where individual transaction amounts can be represented, if
required, within the Entry Detail set of elements.
This element is useful to capture original amount details where they are different to the Entry,
Amount, for example the Instructed Amount of the payment can be included, together with a
potential Currency Exchange rate, where necessary.
Amount
Details
Min 0 – Max 1
Optional nested element to provide information on charges either pre-advised or taken from the
entry.
Charges
Min 0 – Max 1
585
```

## H0586

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=586|PDF 586]] · [[camt.052#Kategori|Kategori]]

**camt.052 Bank to Customer Account Report – Entry (continued)**

```text
camt.052 Bank to Customer Account Report – Entry (continued)
Report Entry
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
586
```

## H0587

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=587|PDF 587]] · [[camt.052#Menelusuri rincian|Menelusuri rincian]]

**camt.052 Bank to Customer Account Report – Entry Details**

```text
camt.052 Bank to Customer Account Report – Entry Details
The Bank to Customer Account Report message optional Entry Details provides a variety of nested elements
to represent the details associated with each Entry.
Min 0 – Max *
Report Entry Entry Details
Transaction Details
Batch
587
Batch provides details on batched transactions such as the total Number of Transactions
the batched entry (sometimes referred to as a consolidated entry) represents.
Transaction Details is a significant nested element which represents information on the
underlying transaction.
```

## H0588

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=588|PDF 588]] · [[camt.052#Menelusuri rincian|Menelusuri rincian]]

**camt.052 Bank to Customer Account Report – Transaction Details**

```text
camt.052 Bank to Customer Account Report – Transaction Details
When the Bank to Customer Account Report message optional Entry Details is utilized the nested Transaction
Details element is mandatory.
Transaction Details has a variety of nested elements closely associated with Entry level
elements. The References element however is nested to include a variety of references
related to the entry including for example the UETR
Min 0 – Max *
Report Entry Entry Details Transaction Details
$
Min 1 – Max 1
Additionally, Transaction Details also has a variety of elements capturing details from the underlying
transaction, which amongst other business transactions includes payment transaction data. For example,
Remittance Information and Related Parties
References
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
588
```

## H0589

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=589|PDF 589]] · [[camt.052#Menelusuri rincian|Menelusuri rincian]]

**camt.052 Bank to Customer Account Report – Related Parties & Related Agents**

```text
camt.052 Bank to Customer Account Report – Related Parties & Related Agents
The Bank to Customer Account Report message Related Parties and Related Agents represents a set of
optional nested elements related to the underlying transaction. Where the Entry Details (the set of elements
Related Parties/Agents belongs to) relate to a Payment, Clearing and Settlement (pacs) message, parties in
the pacs messages can be transferred into the Cash Management (camt) message.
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
associated with a payment, as a Customer receiving an Account Report related to other Business Domains e.g. a Security
Settlement, it could be conceivable that these optional CBPR+ element may be populated
Report Entry Entry Details Transaction Details
Related Agents
Related Parties
Min 0 – Max 1 Min 0 – Max 1
589
```

## H0590

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=590|PDF 590]] · [[camt.052#Menelusuri rincian|Menelusuri rincian]]

**camt.052 Bank to Customer Account Report – other underlying data**

```text
camt.052 Bank to Customer Account Report – other underlying data
The Bank to Customer Account Report message Entry Details have a number of additional elements beyond
Related Parties and Related Agents to capture information from the underlying payment.
Report Entry Entry Details Transaction Details
These are:
• Local Instrument
• Purpose
• Related Remittance Information
• Remittance Information
• Related Dates such as the Interbank Settlement Date
• Tax
Remittance Information as an end-to-end element should be passed unaltered from Payment Initiation
(pain) into the Payment, Clearing and Settlement (pacs) message and onto the Bank to CustomerAccount
Statement/Account Report (camt) The Remittance Information element is common to these message sets.
For Payment Return (pacs.004) it is also possible to capture Return Information which
includes:
• The Original Bank Transaction Code of the original Entry
• The Originator of the return from the pacs.004
• And the Reason code.
590
```

## H0591

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=591|PDF 591]] · [[camt.052#Menelusuri rincian|Menelusuri rincian]]

**camt.052 Bank to Customer Account Report – other underlying data (continued)**

```text
camt.052 Bank to Customer Account Report – other underlying data (continued)
It should also be mentioned that the Bank to Customer Account Report message Entry Details have a
number of additional elements which capture information from transactions in other business domains beyond
payments, as well as have an element to capture Additional Transaction Information.
Report Entry Entry Details Transaction Details
These are:
• Related Quantity
• Financial Instrument Identification
• Corporate Action
• Safekeeping Account
• Cash Deposit
• Card Transactions
591
```

## H0592

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=592|PDF 592]] · [[camt.052#Empat pola|Empat pola]]

**Index of camt.052 Use Cases**

```text
Index of camt.052 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced
Bank to Customer Reports
Use Case c.52.1.a – Bank to CustomerAccount Balance Report produced by the Creditor Agent
Use Case c.52.1.b – Bank to CustomerAccount Intraday Transaction Report produced by the Creditor Agent
Use Case c.52.1.b.1 – Bank to CustomerAccount Intraday Transaction Report/s and Account Statement produced by the Creditor Agent
Use Case c.52.1.c – Bank to CustomerAccount Intraday Transaction and Balance Report produced by the Creditor Agent
Use Case camt.060 for requesting
a Bank to Customer report
592
Use Case for copy or duplicate
reports refer to camt.053 use cases
```

## H0593

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=593|PDF 593]] · [[camt.052#Empat pola|Empat pola]]

**Bank to Customer Account Balance Report produced by the Creditor Agent**

**Cara membaca kasus** · Setelah kredit di bank penerima, pengelola mengirim laporan saldo kepada pemilik atau wakilnya. Saldo agregat tidak mengidentifikasi sendiri faktur yang dibayar.

```text
Bank to Customer Account Balance Report produced by the Creditor Agent
pacs.008
1 2
pacs.008 pacs.008
3 4
camt.052
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
1
Debtor initiates a payment
instruction to the Debtor Agent
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
3
4 2
Creditor Agent credits the
account of the Creditor
5
5
Creditor Agent as the Account
Servicer produces and sends a
balance report to either the
Account Owner, or an
authorised third party.
6
6
A B C
D
Use Case c.52.1.a
593
```

## H0594

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=594|PDF 594]] · [[camt.052#Empat pola|Empat pola]]

**Bank to Customer Account Intraday Transaction Report produced by the Creditor Agent**

**Cara membaca kasus** · Laporan intrahari memuat aktivitas yang dapat dicocokkan sebelum akhir hari. Simpan waktu cakupan agar laporan berikut tidak menggandakan transaksi.

```text
Bank to Customer Account Intraday Transaction Report produced by the
Creditor Agent
pacs.008
1 2
pacs.008 pacs.008
3 4
camt.052
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
1
Debtor initiates a payment
instruction to the Debtor Agent
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
3
4 2
Creditor Agent credits the
account of the Creditor
5
5
Creditor Agent as the Account
Servicer produces and sends a
balance report to either the
Account Owner, or an
authorised third party.
6
6
A B C
D
Use Case c.52.1.b
594
```

## H0595

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=595|PDF 595]] · [[camt.052#Empat pola|Empat pola]]

**Bank to Customer Account Intraday Transaction/s Report/s and Account Statement produced by the Creditor Agent**

**Cara membaca kasus** · Beberapa camt.052 mendahului camt.053. Satu kredit dapat muncul di keduanya. Cocokkan referensi mutasi sebelum menghitung arus kas.

```text
Bank to Customer Account Intraday Transaction/s Report/s and Account
Statement produced by the Creditor Agent
pacs.008
1 2
pacs.008 pacs.008
3 4
camt.052
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
1
Debtor initiates a payment
instruction to the Debtor Agent
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
3
4 2
Creditor Agent credits the
account of the Creditor
5
5
Creditor Agent as the Account
Servicer produces and sends
several intraday transaction
reports throughout the business
day to either the Account
Owner, or an authorised third
party.
6
6
A B C
D
Use Case c.52.1.b.1
595
camt.053
Creditor Agent C as the
Account Servicer produces an
Account Statement at the close
of the business day reflecting all
the transaction entries, include
those provide in the Intraday
Transaction Report
7
7
```

## H0596

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=596|PDF 596]] · [[camt.052#Empat pola|Empat pola]]

**Bank to Customer Account Intraday Transaction and Balance Report produced by the Creditor Agent**

**Cara membaca kasus** · Entri dan saldo disampaikan bersamaan. Gunakan saldo untuk memeriksa hasil perhitungan entri dan cek jenis saldo yang dibandingkan.

```text
Bank to Customer Account Intraday Transaction and Balance Report produced
by the Creditor Agent
pacs.008
1 2
pacs.008 pacs.008
3 4
camt.052
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
1
Debtor initiates a payment
instruction to the Debtor Agent
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
3
4 2
Creditor Agent credits the
account of the Creditor
5
5
Creditor Agent as the Account
Servicer produces and sends a
intraday transaction and
balance report to either the
Account Owner, or an
authorised third party.
6
6
A B C
D
Use Case c.52.1.c
596
```
