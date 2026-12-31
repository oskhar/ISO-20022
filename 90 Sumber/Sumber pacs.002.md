---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 373
halaman_akhir: 405
msg_def: "pacs.002.001.10"
biz_svc: "swift.cbprplus.04"
---

# Sumber pacs.002

Kembali ke [[pacs.002]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0373

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=373|PDF 373]] · [[pacs.002#Respons per ruas|Respons per ruas]]

**pacs.002**

```text
pacs.002
FI to FI Payment
Status Report
373
```

## H0374

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=374|PDF 374]] · [[pacs.002#Respons per ruas|Respons per ruas]]

**pacs.002 FI to FI Payment Status Report**

```text
pacs.002 FI to FI Payment Status Report
pacs.002
Group Header
Transaction Information
And Status
The Financial Institution To Financial
Institution Payment Status Report
message is sent by an instructed agent
to the previous party in the payment
chain. It is used to inform this party
about the positive or negative status of
an instruction. It is also used to report
on a pending instruction
374
```

## H0375

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=375|PDF 375]] · [[pacs.002#Respons per ruas|Respons per ruas]]

**High-Level message flow example resulting from a FI to FI Customer Payment (pacs.008)**

```text
High-Level message flow example resulting from a FI to FI
Customer Payment (pacs.008)
The FIToFIPaymentStatusReport
message is sent by an instructed agent
to the previous party in the payment
chain. It is used to inform this party about
the positive or negative status of an
instruction. It is also used to report on a
pending instruction.
pain.001
pain.002
pacs.008
pacs.002
pacs.008
pacs.002
pacs.004
pacs.002
Reject &
Reason
The code list representing the
Payment Transaction Status is part
of the ISO 20022 external code list
B C A
Return &
Reason
CBPR+ restricted
the pacs.002 to a
single transaction
pacs.002
375
```

## H0376

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=376|PDF 376]] · [[pacs.002#Respons per ruas|Respons per ruas]]

**High-Level serial message flow**

```text
High-Level serial message flow
pacs.002
A B
pacs.002
Debtor
*Noting in CGI-MP pain.008 may also be sent by the Initiating Party/Creditor directly to the Creditor Agent which is outside of the scope of CBPR+.
Creditor Creditor Agent
*Initiating Party may alternative represent an authorised party such as a head office
**or other proprietary method for instructing a direct debit initiation request.
pain.002
camt.053
pacs.003
Debtor Agent
pain.008**
Initiating Party*
The FIToFIPaymentStatusReport message is sent by an instructed agent to the previous party in the payment
chain. It is used to inform this party about the positive or negative status of an instruction. It is also used to
report on a pending instruction.
376
```

## H0377

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=377|PDF 377]] · [[pacs.002#Identitas dan korelasi|Identitas dan korelasi]]

**Group Header**

```text
Group Header
377
```

## H0378

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=378|PDF 378]] · [[pacs.002#Identitas dan korelasi|Identitas dan korelasi]]

**pacs.002 FI to FI Payment Status Report - Message Identification**

```text
pacs.002 FI to FI Payment Status Report - Message Identification
Group Header Message Identification
378
Each ISO 20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For Payment Clearing and Settlement (pacs) messages the Message Identification has no exact
equivalent in the legacy MT payment message. However, the Sender’s Reference (Field 20)
could be considered a similar comparison where a pacs message contains a single Transaction.
Min 1 – Max 1
```

## H0379

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=379|PDF 379]] · [[pacs.002#Identitas dan korelasi|Identitas dan korelasi]]

**pacs.002 FI to FI Payment Status Report - DateTime**

```text
pacs.002 FI to FI Payment Status Report - DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Date Time
379
The pacs.002 message Creation Date captures the date and time which the message was created.
Min 1 – Max 1
```

## H0380

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=380|PDF 380]] · [[pacs.002#Identitas dan korelasi|Identitas dan korelasi]]

**Transaction Information and Status**

```text
Transaction Information and Status
380
```

## H0381

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=381|PDF 381]] · [[pacs.002#Identitas dan korelasi|Identitas dan korelasi]]

**pacs.002 FI to FI Payment Status Report – Original Group Information**

```text
pacs.002 FI to FI Payment Status Report – Original Group Information
Transaction Information and Status
Original Group Information
The pacs.002 FI to FI Payment Status Report uses elements in the Original Group Information to capture
the message identifier and message name of the underlying payment the Payment Status Report relates to.
The mandatory Original Message Identification contains the point-to-point reference, and the mandatory
Original Message Name Identification contains the message name of the underlying payment being
reported upon. Optionally the Original Creation Date Time can also be captured.
Note: the xx in the CBPR+ Usage Guideline
represents the message version of the message
received for example pacs.008.001.08
pacs.002
B A For example:
Original Message Name Identification “pacs.008.001.08” confirms the
Status Report is of a pacs.008 Financial Institution to Financial
Institution Customer Credit Transfer. Where as “pacs.009.001.08”
confirms the Status Report is of a pacs.009 Financial Institution Credit
Transfer.
Message
Identification
abcd1234
pacs.008.001.08
Original Message
Name Identification
Original Message
Identification
abcd1234
Message
Identification
xyz9875
Min 1 – Max 1
Original Group
Information
Group Header
pacs.008
381
```

## H0382

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=382|PDF 382]] · [[pacs.002#Identitas dan korelasi|Identitas dan korelasi]]

**pacs.002 FI to FI Payment Status Report – Original elements**

```text
pacs.002 FI to FI Payment Status Report – Original elements
The pacs.002 FI to FI Payment Status Report also uses a number of other Original elements in the
Transaction Information And Status to capture information from the underlying payment that the Payment
Status Report relates to.
Original
UETR
Original
Transaction
Identification
Original
End to End
Identification
Original
Instruction
Identification
Transaction Information and Status
Original Instruction Identification
Original End to End Identification
Original UETR
Original Transaction
Mandatory element (in addition to Original Message identification
and Original Message Name Identification described on the previous
page) include:
Original End to End Identification
Original UETR
Optionally Original Transaction Identification and Original
Instruction Identification may also be used.
These Original elements enables the Instructed Agent in the
pacs.002 Payment Status Report to associate the Payment Status
with the payment they originally sent.
Min 1 – Max 1
Min 1 – Max 1
Min 0 – Max 1 Min 0 – Max 1
382
```

## H0383

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=383|PDF 383]] · [[pacs.002#Status dan alasan|Status dan alasan]]

**pacs.002 FI to FI Payment Status Report – Transaction Status and Status Reason Information**

```text
pacs.002 FI to FI Payment Status Report – Transaction Status and Status Reason Information
The pacs.002 FI to FI Payment Status Report Transaction Status utilizes the externalized ISO Payment
Transaction Status code list to provide a status update on a pacs message previously received. The
Transaction Status element is arguable the most significant/core parts of the pacs.002 and optionally may
further be complimented with Status Reason Information.
Min 1 – Max 1
The nested Status Reason Information enable the optional inclusion of:
Originator – the party that issues the status. Typically, the pacs.002 InstructingAgent and
therefore Originator is not necessary.
Reason – which utilizes either an ISO external Status Reason code or a proprietary
reason. For example, AC04 ‘Closed Account Number’ would compliment a RJCT (Reject)
Transaction Status.
Additional Information – a text element to provide further status reason information,
necessary where the Reason code is NARR
The next two slides take a look at:
• The code relevant to CBPR+ Payment Statuses, the codes description and the High-Level Use Case.
• Logical order in which these codes may be used in one or multiple Payment Status Report updates.
Min 0 – Max 1
Original Group Information
Transaction Status
Transaction Information and Status
Note: A Reason code must be provided where the Transaction Status RJCT (Reject) code is used.
383
```

## H0384

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=384|PDF 384]] · [[pacs.002#Status dan alasan|Status dan alasan]]

**pacs.002 FI to FI Payment Status Report - Payment Transaction Status Code**

> [!warning] Periksa [[Versi dan perubahan]] serta gambar asli sebelum menyimpulkan aturan.

```text
pacs.002 FI to FI Payment Status Report - Payment Transaction Status Code
384
Code Name ISO Definition High-Level Use Case
ACCC AcceptedSettlementCompleted Settlement on the creditor's account has been completed. Sent by Creditor Agent to confirm the settlement on the creditor’s account
ACCP AcceptedCustomerProfile Preceding check of technical validation was successful. Customer
profile check was also successful.
Sent by any Agent in the payment chain to confirm acceptance prior to
technical validation.
ACFC AcceptedFundsChecked Preceding check of technical validation and customer profile was
successful and an automatic funds check was positive.
Sent by any Agent in the payment chain to confirm the technical validation/
profile was positive and automatic funds check was positive.
ACIS AcceptedandChequeIssued Payment instruction to issue a cheque has been accepted, and the
cheque has been issued but not yet been deposited or cleared.
Sent by any Agent in the payment chain to confirm a cheque has been issued
as requested.
ACSC AcceptedSettlementCompleted Settlement has been completed. Sent by the Any Agent to confirm settlement of a payment message leg.
ACSP AcceptedSettlementInProcess All preceding checks such as technical validation and customer
profile were successful and therefore the payment initiation has been
accepted for execution.
Sent by any Agent to the to confirm the payment is accepted following
technical validations being successfully completed.
ACTC AcceptedTechnicalValidation Authentication and syntactical and semantical validation are
successful
Sent by any Agent in the payment chain to the previous Agent to confirm the
payment is accepted following technical validations being successfully
completed.
ACWC AcceptedWithChange Instruction is accepted but a change will be made, such as date or
remittance not sent.
Sent by any Agent in the payment chain to the previous Agent to confirm the
payment is accepted following amendments being made.
ACWP AcceptedWithoutPosting Payment instruction included in the credit transfer is accepted
without being posted to the creditor customer’s account.
Sent by Creditor Agent to the previous Agent to confirm the acceptance of
payment without settlement on the creditor’s account,
CPUC CashPickedUpByCreditor Cash has been picked up by the Creditor. Sent by Creditor Agent to the previous Agent to confirm that the cash
collection has been picked up by the Creditor,
PDNG Pending Payment initiation or individual transaction included in the payment
initiation is pending. Further checks and status update will be
performed.
Sent by any Agent in the payment chain to the previous Agent as an interim
status whilst other validations are performed.
RCVD Received Payment initiation has been received by the receiving agent. Sent by Any Agent to the previous Agent as confirmation that their Customer
Credit Transfer initiation request has been received by the payment engine.
RJCT Rejected Payment initiation or individual transaction included in the payment
initiation has been rejected.
Sent by Any Agent to inform the previous Agent that their Customer Credit
Transfer has been rejected.
Definitions and High-Level Use Cases
```

## H0385

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=385|PDF 385]] · [[pacs.002#Status dan alasan|Status dan alasan]]

**Payment Transaction Status – High-Level logical process flow**

```text
Payment Transaction Status – High-Level logical process flow
The pacs.002 Payment Transaction
Status element facilitates updates to
the previous Agent on changes to
the status of the payment. Such
Status Information messages
(pacs.002), with the exception of
reject code RJCT which is
mandatory in CBPR+, are bilateral
agreed, where upon a variety of
these Transaction Statuses may be
used by the InstructedAgent at
different stages of the payment
processing.
This diagram illustrates the logical order in which these codes may be used
during the processing of the Payment Clearing And Settlement message
(pacs) and the role of the Agent in providing these status.
pacs.002
Transaction Information and Status Transaction Status
385
PDNG
ACWP
ACFC
ACCP
ACWC
ACSC
ACTC
ACCC
Creditor
Agent
RCVD Any
Agent
RJCT
ACIS
CPUC
ACSP
```

## H0386

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=386|PDF 386]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report - Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report - Reject Reason Codes
386 386
Code Name ISO Definition High-Level Use Case
AC01
IncorrectAccountNumber
Format of the account number specified is not correct or Account
number is missing
Sent by Instructed Agent when a settlement account number is incorrect
AC02
InvalidDebtorAccountNumber Debtor account number invalid or missing
Sent by Instructed Agent when Debtor account number is incomplete
AC04
ClosedAccountNumber
Account number specified has been closed on the bank of
account's books
Sent by Creditor Agent when the Creditor account number is closed
AC06
BlockedAccount
Account specified is blocked, prohibiting posting of transactions
against it.
Sent by Creditor Agent when Creditor account is blocked from posting
credit entries.
Sent by Instructed Agent when a settlement account is blocked
AC07
ClosedCreditorAccountNumber Creditor account number closed
Sent by Creditor Agent when account number is closed.
CBPRplus recommend using AC04, but support AC07 to remain
interoperable with other clearing systems.
AC13
InvalidDebtorAccountType Debtor account type is missing or invalid
Sent by Instructed Agent when Debtor account type element is incorrect
AGNT
IncorrectAgent Agent in the payment workflow is incorrect
Sent by Instructed Agent when an agent in the payment transaction has
an incorrect identification element
AG01
TransactionForbidden
Transaction forbidden on this type of account (formerly
NoAgreement)
Sent by Instructed Agent when the type of payment transaction is not
allowed for the specified account
AG07
UnsuccesfulDirectDebit
Debtor account cannot be debited for a generic reason.
Code value may be used in general purposes and as a
replacement for AM04 if debtor bank does not reveal its
customer's insufficient funds for privacy reasons
Sent by Debtor Agent of a Direct Debit message, when debtor account
can not be debited
AM02
NotAllowedAmount
Specific transaction/message amount is greater than allowed
maximum
Sent by Instructed Agent when payment amount is above an allowed
amount. For example the clearing system with a upper amount threshold
Definitions and High-Level Use Cases
```

## H0387

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=387|PDF 387]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report - Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report - Reject Reason Codes
387 387
Code Name ISO Definition High-Level Use Case
AM03 NotAllowedCurrency
Specified message amount is a non processable currency
outside of existing agreement
Sent by Instructed Agent when the currency of the payment is not allowed
within the existing business agreement
AM04 InsufficientFunds
Amount of funds available to cover specified message
amount is insufficient.
Sent by Instructed Agent when there is not sufficient funds to settle the
payment transaction.
AM05 Duplication Payment is a duplicate of another payment
Sent by Instructed Agent when the payment is a duplicate. CBPRplus
recommend using DUPL, but support AM05 to remain interoperable with other
clearing systems.
AM06 TooLowAmount
Specified transaction amount is less than agreed
minimum.
Sent by Instructed Agent when the payment amount is below a minimum
amount.
AM07 BlockedAmount
Amount specified in message has been blocked by
regulatory authorities
Sent by Instructed Agent when the payment amount is blocked by regulators
AM09 WrongAmount Amount received is not the amount agreed or expected Sent by Instructed Agent when the payment amount is incorrect
BE01 InconsistenWithEndCustomer
Identification of end customer is not consistent with
associated account number (formerly
CreditorConsistency).
Sent by Creditor Agent when there is an inconsistency between the Creditor’s
identification and the account number
BE04 MissingCreditorAddress
Specification of creditor's address, which is required for
payment, is missing/not correct (formerly
IncorrectCreditorAddress).
Sent by Instructed Agent when the Creditor’s address is missing
Sent by Creditor Agent when the Creditor’s address is incorrect
BE05 UnrecognisedInitiatingParty
Party who initiated the message is not recognised by the
end customer
Sent by Creditor Agent when the initiating party is unknown to the beneficiary
BE07 MissingDebtorAddress
Specification of debtor's address, which is required for
payment, is missing/not correct.
Sent by Instructed Agent when the address of the Debtor is missing or
incorrect
Definitions and High-Level Use Cases
```

## H0388

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=388|PDF 388]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report - Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report - Reject Reason Codes
388 388
Code Name ISO Definition High-Level Use Case
BE10 InvalidDebtorCountry Debtor country code is missing or invalid
Sent by Instructed Agent when the country code of the Debtor is missing or
incorrect
BE11 InvalidCreditorCountry Creditor country code is missing or invalid
Sent by Instructed Agent when the country code of the Creditor is missing or
incorrect
BE16 InvalidDebtorIdentificationCode
Debtor or Ultimate Debtor identification code missing or
invalid
Sent by Instructed Agent when the identification of the Debtor or Ultimate
Debtor is missing or incorrect
BE17 InvalidCreditorIdentificationCode
Creditor or Ultimate Creditor identification code missing
or invalid
Sent by the Instructed Agent when the identification of the Creditor or
Ultimate Creditor is missing or incorrect
CN01 AuthorisationCancelled Authorisation is cancelled.
Sent by Instructed Agent when a third party debit authorisation has been
cancelled or is not in place.
CNOR Creditor bank is not registered
Creditor bank is not registered under this BIC in the
Clearing Settlement Mechanism (CSM)
Sent by Instructed Agent when the Creditor Agent is not reachable in the
Market Infrastructure (CSM) and an appropriate correspondent can not be
determined.
CURR IncorrectCurrency Currency of the payment is incorrect
Sent by the Creditor Agent when the Interbank Settlement Amount
Currency is not the same as the Creditor account currency and a currency
conversion is not accepted on the Creditor’s account.
CUST RequestedByCustomer Cancellation requested by the Debtor
Sent by Instructed Agent upon request by Debtor. CBPRplus recommend
using FOCR, but support CUST to remain interoperable with other clearing
systems.
DT01 InvalidDate Invalid date (eg, wrong or missing settlement date)
Sent by Instructed Agent when the settlement date is in the past and an
agreement is in place to reject rather than apply the next possible value date.
DT04 FutureDateNotSupported Future date not supported
Sent by Instructed Agent when a future settlement date is not supported or
appear to be an error e.g. is the wrong year.
Definitions and High-Level Use Cases
```

## H0389

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=389|PDF 389]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report - Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report - Reject Reason Codes
389 389
Code Name ISO Definition High-Level Use Case
DUPL DuplicatePayment Payment is a duplicate of another payment Sent by Instructed Agent when the payment is a duplicate
ERIN ERIOptionNotSupported
The Extended Remittance Information (ERI) option is not
supported.
Sent by Instructed Agent when extended Remittance information (Related
Remittance Information) is not supported or bilaterally/multilaterally agreed
ED05 SettlementFailed Settlement of the transaction has failed.
Sent by Instructed Agent when the settlement of payment has failed or been
unsuccessful.
FF03 InvalidPaymentTypeInformation
Payment Type Information is missing or invalid.
Generic usage if cannot specify Service Level or Local
Instrument code
Sent by Instructed Agent when the Payment Type Information (Instruction
Priority, Clearing Channel) provided for the payment is incorrect or not
supported.
FF04 InvalidServiceLevelCode Service Level code is missing or invalid
Sent by Instructed Agent when the Payment Type Information Service Level
provided for the payment is incorrect or not supported
FF05 InvalidLocalInstrumentCode Local Instrument code is missing or invalid
Sent by Instructed Agent when the Payment Type Information Local
Instrument provided for the payment is incorrect or not supported
FF06 InvalidCategoryPurposeCode Category Purpose code is missing or invalid
Sent by Instructed Agent when the Payment Type Information Category
Purpose provided for the payment is incorrect or not supported
FF07 InvalidPurpose Purpose is missing or invalid
Sent by Instructed Agent when the Purpose provided for the payment is
either missing or incorrect
FOCR FollowingCancellationRequest Return following a cancellation request
Sent by Instructed Agent that has accepted a payment cancellation request
(camt.056) and subsequently is rejecting the unsettled payment instruction.
FR01 Fraud Returned as a result of fraud. Sent by Instructed Agent when the payment is identified as fraudulent.
MD01 NoMandate No Mandate
Sent by Instructed Agent when a Direct Debit message has no mandate in
place.
Definitions and High-Level Use Cases
```

## H0390

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=390|PDF 390]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report – Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report – Reject Reason Codes
390 390
Code Name ISO Definition High-Level Use Case
MD02
MissingMandatoryInformationIn
Mandate
Mandate related information data required by the
scheme is missing.
Sent by Instructed Agent when information required by the clearing scheme
is missing.
MD05 CollectionNotDue
Creditor or creditor's agent should not have collected the
direct debit
Sent by Instructed Agent when a Direct Debit collection was not due
MD07 EndCustomerDeceased End customer is deceased. Sent by Creditor Agent when the Creditor or Ultimate Creditor is deceased
MS02
NotSpecifiedReasonCustomer
Generated
Reason has not been specified by end customer
Sent by Creditor Agent where instructed to reject by the Creditor, but no
reason was specified
MS03
NotSpecifiedReasonAgent
Generated
Reason has not been specified by agent. Sent by Instructed Agent but no reason is specified
NARR Narrative
Reason is provided as narrative information in the
additional reason information.
Sent by Instructed Agent the reason is provided as narrative information.
Only to be used where no other code is appropriate! (i.e. exceptional
circumstances)
NOAS NoAnswerFromCustomer No response from Beneficiary
Sent by Instructed Agent when the Creditor did not respond to query for
additional information in order that the payment could be credited e.g. currency
control documentation.
NOCM Not compliant (more generic)
Customer account is not compliant with regulatory
requirements, for example FICA (in South Africa) or any
other regulatory requirements which render an account
inactive for certain processing.
Sent by Instructed Agent when the Creditor account is not compliant with
certain regulatory requirements.
RC01 BankIdentifierIncorrect
Bank Identifier code specified in the message has an
incorrect format (formerly
IncorrectFormatForRoutingCode).
Sent by Instructed Agent when an incorrect BIC has been used in the
payment
RC03 InvalidDebtorBankIdentifier Debtor bank identifier is invalid or missing
Sent by Instructed Agent when the Debtor Agent identification is incorrect or
missing
Definitions and High-Level Use Cases
```

## H0391

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=391|PDF 391]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report - Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report - Reject Reason Codes
391 391
Code Name ISO Definition High-Level Use Case
RC04 InvalidCreditorBankIdentifier Creditor bank identifier is invalid or missing
Sent by Instructed Agent when the Creditor Agent identification is incorrect or
missing
RC08
InvalidClearingSystemMemberIden
tifier
ClearingSystemMemberidentifier is invalid or missing.
Generic usage if cannot specify between debit or credit
account
Sent by Instructed Agent when the clearing system member identification for
an Agent is incorrect
RC11 InvalidIntermediaryAgent Intermediary Agent is invalid or missing
Sent by Instructed Agent when the intermediary agent identification is
incorrect
RF01 NotUniqueTransactionReference
Transaction reference is not unique within the
message.
Sent by Instructed Agent when the transaction reference (UETR and
Instruction Identification) are not unique
RR01
Missing Debtor Account or
Identification
Specification of the debtor’s account or unique
identification needed for reasons of regulatory
requirements is insufficient or missing
Sent by Instructed Agent when the Debtor identification or debtor account is
missing, or the information provided are not sufficient
RR02 Missing Debtor Name or Address
Specification of the debtor’s name and/or address needed for
regulatory requirements is insufficient or missing.
Sent by Instructed Agent since the Debtor name or Address is missing, or
information provided is not sufficient
RR03 Missing Creditor Name or Address
Specification of the creditor’s name and/or address needed
for regulatory requirements is insufficient or missing.
Sent by Instructed Agent since the Creditor name or Address is missing, or
information provided is not sufficient
RR04 Regulatory Reason Regulatory Reason Sent by Instructed Agent due to any unspecified regulatory reason
RR05 RegulatoryInformationInvalid
Regulatory or Central Bank Reporting information missing,
incomplete or invalid.
Sent by Instructed Agent when the reporting information required by the
central bank or reporting authority is missing or not complete
RR06 TaxInformationInvalid Tax information missing, incomplete or invalid.
Sent by Instructed Agent where required tax information is missing, not valid
or not complete
Definitions and High-Level Use Cases
```

## H0392

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=392|PDF 392]] · [[pacs.002#Menyelidiki penolakan|Menyelidiki penolakan]]

**pacs.002 FI to FI Payment Status Report - Reject Reason Codes**

```text
pacs.002 FI to FI Payment Status Report - Reject Reason Codes
392 392
Code Name ISO Definition High-Level Use Case
RR07 RemittanceInformationInvalid
Remittance information structure does not comply with rules
for payment type.
Sent by Instructed Agent since the remittance information is incorrect
RR08 RemittanceInformationTruncated
Remittance information truncated to comply with rules for
payment type.
Sent by Instructed Agent where the Structured Remittance Information
has not been bilaterally or multilaterally agreed, which or has resulted in
truncation
RR09 InvalidStructuredCreditorReference Structured creditor reference invalid or missing.
Sent by Instructed Agent when the structure of the creditor reference in
the remittance information is invalid or missing
RR11 InvalidDebtorAgentServiceID Invalid or missing identification of a bank proprietary service.
Sent by Instructed Agent where the proprietary identification for the Debtor
is invalid or not understood
RR12 InvalidPartyID
Invalid or missing identification required within a particular
country or payment type.
Sent by Instructed Agent where a proprietary party identification is
considered invalid or not understood
RUTA ReturnUponUnableToApply
Return following investigation request and no remediation
possible.
Sent by Instructed Agent that is unsatisfied with the outcome of the unable
to apply request and is subsequently rejecting the payment instruction.
Alternatively it can be used by the original Creditor Agent when the creditor
is unable to apply the transaction
TM01 Invalid Cut off time
Associated message, payment information block, or
transaction was received after agreed processing cut-off
time.
Sent by Instructed Agent when the message was received after the
agreed processing cut off time and an agreement is in place to reject rather
than apply the next possible value date.
UPAY UnduePayment Payment is not justified. Sent by Instructed Agent the payment is undue
Definitions and High-Level Use Cases
```

## H0393

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=393|PDF 393]] · [[pacs.002#Menunggu|Menunggu]]

**pacs.002 FI to FI Payment Status Report – Pending Reason Codes**

```text
pacs.002 FI to FI Payment Status Report – Pending Reason Codes
393 393
Code Name ISO Definition High-Level Use Case
G004 CreditPendingFunds
In a FIToFI Customer Credit Transfer: Credit to the
creditor’s account is pending, status Originator is waiting
for funds provided via a cover. Update will follow from the
Status Originator.
Optionally sent by the Creditor Agent went the cover has not been settled at
the creditor agent account at the reimbursement agent
Definitions and High-Level Use Cases
```

## H0394

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=394|PDF 394]] · [[pacs.002#Menunggu|Menunggu]]

**pacs.002 FI to FI Payment Status Report – Effective Interbank Settlement Date**

```text
pacs.002 FI to FI Payment Status Report – Effective Interbank Settlement Date
Transaction Information and Status
Effective Interbank Settlement Date
The pacs.002 FI to FI Payment Status Report optional Effective Interbank Settlement Date allows a choice
of Date or Date Time to confirm when a point-to-point transaction is completed/effected.
Min 0 – Max 1
When Date Time is chosen CBPR+ usage guidelines mandate the time zone that the time
represents as an offset against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
394
```

## H0395

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=395|PDF 395]] · [[pacs.002#Menunggu|Menunggu]]

**pacs.002 FI to FI Payment Status Report - Instructed and Instructing Agents**

```text
pacs.002 FI to FI Payment Status Report - Instructed and Instructing Agents
pacs.008
pacs.008
Instructed
Agent: Agent A
Instructing
Agent: Agent B
Instructing
Agent: Agent A
Instructed
Agent: Agent B
Instructing Agent and Instructed Agent
represent the Agents involved in the pacs
point-to-point message exchange. These
roles therefore change on each payment
leg.
A B C D
Instructing Agent and Instructed Agent elements are required in all pacs messages
Credit Transfer Transaction Information
Instructing Agent
Instructed Agent
pacs.004
Instructing
Agent: Agent B
Instructed
Agent: Agent C
pacs.002
Instructed
Agent: Agent B
Instructing
Agent: Agent C
395
```

## H0396

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=396|PDF 396]] · [[pacs.002#Pembaruan dan penolakan|Pembaruan dan penolakan]]

**Index of pacs.002 Use Cases**

```text
Index of pacs.002 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Financial Institution to Financial Institution to Customer Credit Transfer
Use Case p.2.1.1 – High-Level Payment Status Information (pacs.002) of multiple Payment Transaction Status updates
Use Case p.2.1.2 – High-Level Rejection of an incomplete Customer Credit Transfer (pacs.008)
Serial Financial Institution Credit Transfer
Use Case p.2.2.1 – High-Level Rejection of an incomplete Financial Institution Credit Transfer (pacs.009)
Cover Method Financial Institution to Financial Institution to Customer Credit Transfer
Use Case p.2.3.1.a – High-Level Rejection of an incomplete payment using the cover method
Use Case p.2.3.1.b – High-Level Rejection of an incomplete payment using the cover method
Financial Institution Direct Debit
Use Case p.2.4.1 – High-Level Status Information of a Financial Institution Direct Debit
Use Case p.2.4.2 – High-Level Rejection of a Financial Institution Direct Debit
Financial Institution to Financial Institution Customer Direct Debit
Use Case p.2.5.1 – High-Level FI to FI Customer Direct Debit (pacs.003) successful settlement
Use Case p.2.5.2 – High-Level FI to FI Customer Direct Debit (pacs.003) unsuccessful settlement
396
```

## H0397

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=397|PDF 397]] · [[pacs.002#Pembaruan dan penolakan|Pembaruan dan penolakan]]

**High-Level Payment Status Information (pacs.002) of multiple Payment Transaction Status updates**

**Cara membaca kasus** · Pembaruan setelah validasi lalu pelaksanaan dapat muncul atas instruksi sama. Gunakan tahap dan waktu bisnis ketika notifikasi datang terbalik.

```text
Agent B processes the payment
on Agent C
High-Level Payment Status Information (pacs.002) of multiple Payment
Transaction Status updates
pacs.008
pacs.002
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
5
4
3
Agent B provides a status update
ACTC (accepted technical
validations are successful) to
Agent A, based upon a bilateral
agreement.
4
3
pacs.008 pacs.008
2
5
pacs.002
Agent B provides a further status
update ACSP (accepted
settlement in progress) to Agent
A, based upon a bilateral
agreement.
An agent may provide multiple Payment Status Information updates (with different Transaction Status codes)
where bilaterally agreed, throughout the payment processing lifecycle i.e. from receipt through to onward
processing.
B C A D
Where a payment is rejected, the use of the pacs.002
with the RJCT (Reject) status code is mandatory.
Use Case p.2.1.1
397
```

## H0398

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=398|PDF 398]] · [[pacs.002#Pembaruan dan penolakan|Pembaruan dan penolakan]]

**High-Level Rejection of an incomplete Customer Credit Transfer (pacs.008)**

**Cara membaca kasus** · Cari ruas transfer nasabah yang belum selesai ketika ditolak. Tentukan pihak sebelumnya yang membutuhkan alasan untuk tindak lanjut.

```text
Having received the payment Agent
D recognises the payment can not
be completed as requested e.g. the
Creditor’s account is closed. Agent
D rejects the payment to Agent C
using a Status information message
(pacs.002) also including the return
reason code.
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
High-Level Rejection of an incomplete Customer Credit Transfer (pacs.008)
pacs.008
pacs.004 pacs.004
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (D) using
Agents B & C as intermediaries
3
4
5
5
Agent C return funds to Agent B,
together with the reason code for
return.
Agent B return funds to Agent A,
together with the reason code for
return.
6
6
pacs.008 pacs.008
+ Return
Reason
+ Return
Reason
2
3 4
pacs.002
+ Reject
Reason
A B C D
Use Case p.2.1.2
398
```

## H0399

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=399|PDF 399]] · [[pacs.002#Pembaruan dan penolakan|Pembaruan dan penolakan]]

**High-Level Rejection of an incomplete Financial Institution Credit Transfer (pacs.009)**

**Cara membaca kasus** · Penolakan di transfer lembaga merujuk pacs.009 terkait. Jangan terburu-buru mencari faktur nasabah pada pesan core.

```text
Having received the payment Agent
D recognises the payment can not
be completed as requested e.g. the
Creditor’s account is closed. Agent
D rejects the payment to Agent C
using a Status Information message
(pacs.002) also including the reject
code.
High-Level Rejection of an incomplete Financial Institution Credit Transfer
(pacs.009)
pacs.004
1
1
Agent A as the Debtor initiates
a payment instruction to the
Debtor Agent (Agent B)
2
Agent C processes the
payment onto Agent D
4
4 Agent C return funds to Agent B,
together with the reason code for
return.
Agent B advises Agent A of the return
of payment together with the reason
using the camt.053 and may optionally
provide a notification e.g. credit
notification.
pacs.009
+ Return
Reason
2
5
pacs.009
pacs.002
3
Debtor Agent (B) debits the
account of Agent A and
initiates a serial payment
towards the Creditor (Agent E)
using Agents C as an
intermediary.
2
+ Reject
Reason
A B D E C
5
Use Case p.2.2.1
399
```

## H0400

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=400|PDF 400]] · [[pacs.002#Kegagalan cover|Kegagalan cover]]

**High-Level Rejection of an incomplete payment using the cover method**

**Cara membaca kasus** · D menolak instruksi sebelum pendanaan. Bila rekening D kemudian dikredit di C, D perlu meminta dana itu kembali melalui rantai pendanaan.

```text
Agent D requests the return of covering
funds, together with the reason for
return, having already rejected the
pacs.008
Agent C produces an end of day account statement report.
An optional real time notifications e.g. credit notification
(camt.054) may have also been created at the time of the
credit posting
Agent C receives the payment
and credits the account of
Agent D
Agent B processes the
payment on Agent C
High-Level Rejection of an incomplete payment using the cover method
pacs.008
pacs.004
pacs.009 cov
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
In parallel the Debtor Agent (A) initiates a covering
payment to credit the account of Agent (D) with their
correspondent (Agent C)
4 3
5
5
7
Agent C return of covering funds to
Agent B, together with the reason code
for return.
Agent B return of covering funds to
Agent A, together with the reason code
for return.
8
6b
+ Return
Reason
+ Return
Reason
3 4
A
B C
D
Having received the payment with settlement method
COVE Agent D recognises (prior to the settlement via
pacs.009 COV) the payment can not be completed as
requested e.g. the Creditor’s account is closed. Agent
D rejects the pacs.008 and will arrange the return of
covering funds, when they arrive.
Use Case p.2.3.1.a
6b
7
8
+ Return
Reason
post-settlement returns see
pacs.004 use case p.4.3.1.a
and p.4.3.1.b
400
pacs.002
+ Reject
Reason
```

## H0401

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=401|PDF 401]] · [[pacs.002#Kegagalan cover|Kegagalan cover]]

**High-Level Rejection of an incomplete payment using the cover method**

**Cara membaca kasus** · Pada variasi INDA, D belum menyelesaikan cover. D bisa menolak instruksi yang belum selesai, sementara ruas sebelumnya dapat memerlukan return.

```text
Having not settled the pacs.009 cov
Agent D rejects the covering funds,
together with the reason for rejection.
Agent C receives the payment and credits their internal account with Agent D.
Agent C forwards a pacs.009 cov with Settlement Method INDA (indicating
Agent D is responsible for the settlement of this leg of the payment transaction.
Agent B processes the payment
on to Agent C
High-Level Rejection of an incomplete payment using the cover method
pacs.008
pacs.004
pacs.009 cov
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
initiates a covering payment to
Agent (D) as the Creditor of the
pacs.009 cov
3
4
6
Agent C returns the settled covering
funds to Agent B, together with the
reason code for return.
Agent C returns the settled covering
funds to Agent B, together with the
reason code for return.
7
7
5
+ Return
Reason
+ Return
Reason
3 4
5
A
B C
D
6
Having received the payment Agent D recognises the payment can not be
completed as requested e.g. the Creditor’s account is closed. Having not
settled the pacs.009 cov (or completed any accounting to the Creditor),
Agent D rejected the pacs.008 providing the reject reason code.
Use Case p.2.3.1.b
401
+ Reject
Reason
pacs.002
post-settlement return see
pacs.004 use case p.4.3.1.a
```

## H0402

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=402|PDF 402]] · [[pacs.002#Debit langsung|Debit langsung]]

**High-Level Status Information of a Financial Institution Direct Debit (pacs.010)**

**Cara membaca kasus** · Untuk tagihan lembaga yang berjalan, pisahkan laporan atas instruksi penagihan dan informasi transfer kas setelah debit.

```text
Agent C processes the payment
on Agent D
High-Level Status Information of a Financial Institution Direct Debit
(pacs.010)
pacs.009
pacs.010
Agent E initiates a Direct Debit
instruction to debit Agent A’s
account
2
Debtor Agent (B) initiates a
serial payment towards the
Creditor Agent (D) using Agent
B as an intermediary.
3
1
pacs.009 camt.053
2
3
A
C D
E
Use Case p.2.4.1
402
1
B
Agent D credits the account of the
Creditor (Agent E), and may
optionally provide a notification
e.g. credit notification in addition to
an account statement (camt.053)
4
4
pacs.002 1a
Agent B provides a positive
status update to Agent E
1a
```

## H0403

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=403|PDF 403]] · [[pacs.002#Debit langsung|Debit langsung]]

**High-Level Rejection of a Financial Institution Direct Debit (pacs.010)**

**Cara membaca kasus** · Bila debit lembaga gagal, identifikasi alasan RJCT serta tagihan yang gagal. Pembayaran lanjutan tidak boleh dianggap sudah terjadi.

```text
High-Level Rejection of a Financial Institution Direct Debit (pacs.010)
pacs.010
Agent D initiates a Direct Debit
instruction to debit Agent A’s
account
Debtor Agent (B) rejects the
instruction, using a pacs.002,
as no mandate agreement is in
place.
1
A
C D
E
Use Case p.2.4.2
403
1
B
pacs.002
```

## H0404

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=404|PDF 404]] · [[pacs.002#Debit langsung|Debit langsung]]

**High-Level FI to FI Customer Direct Debit (pacs.003) successful settlement**

**Cara membaca kasus** · Keberhasilan debit nasabah dilaporkan ke bank penagih. Telusuri apakah ada kesepakatan meneruskan hasil ke inisiasi.

```text
camt.053
1
1
Creditor initiates a direct debit
instruction to the Creditor Agent
Creditor Agent (A) initiates a
direct debit collection by
sending a pacs.003 message to
the Debtor Agent with the
settlement method “INDA”
3
The Debtor Agent debits the account
of the Debtor, and may optionally
provide a notification e.g. debit
notification in addition to an account
statement (camt.053). The Debtor
Agent also provides a status update
ACSC (accepted settlement
completed) to the Creditor Agent.
pacs.003 pain.008
pain.002
3
Settlement
Complete
Creditor Agent (A) relays the status
ACSC (accepted settlement
completed) to the Initiating Party,
based upon a bilateral agreement
A
Use Case p.2.5.1
404
pacs.002
4
4
High-Level FI to FI Customer Direct Debit (pacs.003) successful settlement
B
2
2
```

## H0405

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=405|PDF 405]] · [[pacs.002#Debit langsung|Debit langsung]]

**High-Level FI to FI Customer Direct Debit (pacs.003) unsuccessful settlement**

**Cara membaca kasus** · Kegagalan debit menghasilkan laporan negatif. Periksa siapa meneruskan alasan ke penagih dan simpan referensi mandat untuk investigasi.

```text
1
1
Creditor initiates a direct debit
instruction to the Creditor Agent
Creditor Agent (A) initiates a
direct debit collection by
sending a pacs.003 message to
the Debtor Agent with the
settlement method “INDA”
3
The Debtor Agent fails to debit the
account of the Debtor (e.g., account
is closed). The Debtor Agent
provides a status update RJCT
(Rejected) with the rejection reason
information.
pacs.003 pain.008
pain.002
3
Creditor Agent (A) relays the status
RJCT (Rejected) to the Initiating
Party with the rejection reason
information
A
Use Case p.2.5.2
405
pacs.002
4
4
High-Level FI to FI Customer Direct Debit (pacs.003) unsuccessful settlement
B
Reject
Reason
2
2
```
