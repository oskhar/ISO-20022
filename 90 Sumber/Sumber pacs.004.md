---
tags:
  - cbpr/arsip
edisi: "SR 2026"
halaman_awal: 406
halaman_akhir: 451
msg_def: "pacs.004.001.09"
biz_svc: "swift.cbprplus.04"
---

# Sumber pacs.004

Kembali ke [[pacs.004]] · [[Peta materi]] · [[Versi dan perubahan]]

> [!warning] Cara membaca ekstrak
> Teks Inggris untuk pencarian, diambil otomatis dari PDF pengguna. Urutan kotak, kolom, warna, gambar, tanda hapus, panah dan batas Min/Max dapat hilang atau bergeser. Klik tautan PDF di tiap bagian untuk memeriksa diagram dan redaksi asli. Gunakan profil resmi sebelum mengubah validator.

## H0406

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=406|PDF 406]] · [[pacs.004#Gerakan dana balik|Gerakan dana balik]]

**pacs.004**

```text
pacs.004
Payment Return
406
```

## H0407

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=407|PDF 407]] · [[pacs.004#Gerakan dana balik|Gerakan dana balik]]

**pacs.004 Payment Return**

```text
pacs.004 Payment Return
pacs.008
Group
Header
Credit
Transfer
Transaction
Information
pacs.009 cov
Group
Header
Credit
Transfer
Transaction
Information
Underlying
Customer
Credit
pacs.004
Group
Header
Transaction
Information
Original
Group
Information
Return
Chain
Original
Transaction
Reference
In a similar structure to the pacs.009 (cov)
underlying Customer Credit Transfer, the
pacs.004 Payment Return message has amongst
other elements Original Group Information which
captures original information such as the Original
UETR and Original Interbank SettlementAmount
etc. and an Original Transaction Reference which
contain the key elements of the original payment
e.g. Debtor, Creditor etc. It also contains a Return
Chain which outlines how the return should be
processed.
407
```

## H0408

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=408|PDF 408]] · [[pacs.004#Gerakan dana balik|Gerakan dana balik]]

**High-Level message flow example resulting from a FI to FI Customer Payment (pacs.008)**

```text
High-Level message flow example resulting from a FI to
FI Customer Payment (pacs.008)
pacs.008
pacs.002
pacs.008
pacs.004
pacs.002 Return &
Reason
pacs.002
Reject &
Reason
B C A
pacs.004
The PaymentReturn
message is sent by
an agent to the
previous agent in the
payment chain to
undo a payment
previously settled.
408
In the unlikely event that a pacs.004 is instructed by mistake, the best practice is to allow the Payment Return
to complete and request (using Exceptions and Investigations) the instruction to be re-initiated. The Payment
Return of a Payment Return should be avoided, as should the Rejection Status Notification of Payment Return.
```

## H0409

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=409|PDF 409]] · [[pacs.004#Kepala pengembalian|Kepala pengembalian]]

**Group Header**

```text
Group Header
409
```

## H0410

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=410|PDF 410]] · [[pacs.004#Kepala pengembalian|Kepala pengembalian]]

**pacs.004 Payment Return - Message Identification**

```text
pacs.004 Payment Return - Message Identification
Each ISO 20022 payment message has a Message Identification element, located in the
Group Header. This 35 character identifier is a point-to-point reference used to unambiguously
identify the message.
For Payment Clearing and Settlement (pacs) messages the Message Identification has no exact
equivalent in the legacy MT payment message. However, the MT 202 Sender’s Reference (Field
20) could be considered a similar comparison where a pacs message contains a single
Transaction.
Each transaction’s Credit Transfer Transaction Information contains a variety of nested
Payment Identification elements to capture reference related to the individual transaction such
as a UETR (Unique End-to-end Transaction Reference)
Group Header Message Identification
410
Min 1 – Max 1
```

## H0411

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=411|PDF 411]] · [[pacs.004#Kepala pengembalian|Kepala pengembalian]]

**pacs.004 Payment Return– Creation DateTime**

```text
pacs.004 Payment Return– Creation DateTime
CBPR+ usage guidelines mandate the time zone that the time represents as an offset
against Universal Time Coordinated (UTC):
Local time with UTC offset YYYY-MM-DDThh:mm:ss.sss+/-hh:mm
➢ For example: 2002-10-10T12:00:00-05:00 (noon/midday on 10 October 2002,
Central Daylight Savings Time as well as Eastern Standard Time in the U.S.)
10
All CBPR+ time elements need offset against UTC. Milliseconds are
optional.
Group Header Creation Date Time
411
The pacs.004 message Creation Date captures the date and time which the message was created.
Min 1 – Max 1
```

## H0412

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=412|PDF 412]] · [[pacs.004#Kepala pengembalian|Kepala pengembalian]]

**pacs.004 Payment Return - Number of Transactions**

```text
pacs.004 Payment Return - Number of Transactions
The number of transactions in CBPR+ payment usage guidelines is fixed to 1.
Group Header Number of Transactions
412
The pacs.004 message Number of Transactions captures the number of individual transaction contained
within the message.
Min 1 – Max 1
Single transactions in the CBPR+ payment usage guidelines enable a transaction to be
managed and unlocks highly automated, frictionless, instant payments, supporting the next
generation of innovation.
```

## H0413

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=413|PDF 413]] · [[pacs.004#Kepala pengembalian|Kepala pengembalian]]

**pacs.004 Payment Return – Settlement Information**

```text
Group Header Settlement Information Settlement Method
pacs.004 Payment Return – Settlement Information
D
2 7
The pacs.004 Settlement Method element within the Group Header Settlement Information, includes one of
the embedded codes to indicate how the payment message will be settled.
413
The Settlement Method element in the pacs.004 allows a choice of an embedded code.
INDA indicate this Customer Credit Transfer will be settlement by the InstructedAgent (as the Account
Servicing Institution) The account held at the InstructedAgent may captured in the dedicated Settlement
Account element.
INGA indicate this Customer Credit Transfer has already been settlement by the InstructingAgent, who
has credited the Account they service for the InstructedAgent (as an Account Owner). The account held
by the InstructedAgent with the InstructingAgent may captured in the dedicated Settlement Account
element.
$
Settlement Method code CLRG is not part of CBPR+ specifications but instead used in
Market Infrastructure specification (HVPS+)
Min 1 – Max 1
```

## H0414

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=414|PDF 414]] · [[pacs.004#Kepala pengembalian|Kepala pengembalian]]

**pacs.004 Payment Return– Settlement Account**

```text
pacs.004 Payment Return– Settlement Account
The pacs.004 message Settlement Account is a nested element as part of Settlement Information, this
element identifies information related to an account used to settle the payment instruction.
Group Header Settlement Information
414
The Settlement Account identifies the account details maintained at the account
servicing institution (Agent responsible for the settlement of the instruction as
indicated in the Settlement Method)
Min 0 – Max 1
Min 1 – Max 1 Identification identifies the account maintained at the Debtor Agent (Account Servicing
Institution)
Type uses the external Cash Account Type code list to identify the type of account
Currency identifies the currency of the account
Name identifies the name of the account as assigned by the Account Servicing
Institution
Proxy captures an alternative identification of the account number such as an email
address. This element has further nested Type which is a choice of external code list or
proprietary code and Identification which are both mandatory where the Proxy element
is used.
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
Min 0 – Max 1
```

## H0415

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=415|PDF 415]] · [[pacs.004#Identitas lama dan baru|Identitas lama dan baru]]

**Transaction Information**

```text
Transaction Information
415
```

## H0416

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=416|PDF 416]] · [[pacs.004#Identitas lama dan baru|Identitas lama dan baru]]

**pacs.004 Payment Return - Return Identification**

```text
pacs.004 Payment Return - Return Identification
The 35 character return identifier could be considered similar to the legacy Sender’s
Reference (Field 20) of an MT return payment message.
416
Min 0 – Max 1
The pacs.004 message Return Identification captures a point-to-point reference used to unambiguously
identify the Payment Return message, created by the Instructing Agent in the Return Chain.
Transaction Information Return Identification
```

## H0417

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=417|PDF 417]] · [[pacs.004#Identitas lama dan baru|Identitas lama dan baru]]

**pacs.004 Payment Return – Original Group Information**

```text
pacs.004 Payment Return – Original Group Information
The pacs.004 Payment Return uses elements in the Original Group Information to capture the message
identifier and message name of the underlying payment the Payment Return relates to. The mandatory
Original Message Identification contains the point-to-point reference, and the mandatory Original
Message Name Identification contains the message name of the underlying payment being returned.
Optionally the Original Creation Date Time can also be captured.
pacs.004
B A For example:
Original Message Name Identification “pacs.008.001.xx” confirms the
return is of a pacs.008 Financial Institution to Financial Institution
Customer Credit Transfer. Where as “pacs.009.001.xx” confirms the
return is of a pacs.009 Financial Institution Credit Transfer.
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
Min 0 – Max 1
Original Group
Information
Group Header
Transaction Information Original Group Information
pacs.008
417
Note: the xx in the CBPR+ Usage Guideline
represents the message version of the message
received for example pacs.008.001.08
```

## H0418

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=418|PDF 418]] · [[pacs.004#Identitas lama dan baru|Identitas lama dan baru]]

**pacs.004 Payment Return – Original elements**

```text
pacs.004 Payment Return – Original elements
The pacs.004 Payment Return also uses a number of other Original elements in the Transaction
Information to capture information from the underlying payment that the Payment Return relates to.
Mandatory element examples of this (in addition to Original Message identification and Original Message
Name Identification described on the previous page) include:
Original
Interbank
Settlement
Date
Original
Interbank
Settlement
Amount
Original
UETR
Original
End to End
Identification These Original elements enables the Instructed Agent in the
pacs.004 Payment Return to re-associate the Return with the
payment they originally sent.
Min 1 – Max 1
Transaction Information
Original End to end Identification
Original UETR
Original Interbank Settlement Amount
Original Interbank Settlement Date
418
```

## H0419

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=419|PDF 419]] · [[pacs.004#Jumlah kembali|Jumlah kembali]]

**pacs.004 Payment Return – Returned Interbank Settlement Amount and Interbank Settlement Date**

```text
pacs.004 Payment Return – Returned Interbank Settlement Amount and Interbank
Settlement Date
The Returned Interbank Settlement Amount and subsequent Interbank Settlement
Date are mandatory elements in the pacs.004 Payment Return, these elements are
used to capture the currency and amount being returned together with the settlement
date of the Payment Return.
The Returned Interbank Settlement Amount may be a different amount than the Original Interbank
Settlement Amount (amount received the Agent instructing the Payment Return) for example a charge may
have been levied for processing the Payment Return or the Payment Return is a partial amount for
overpayment or partial refund
In this case the Returned Instructed Amount should be equal to the Original Interbank Settlement Amount,
on the first leg of the Payment Return. Charge levied should also be captured in the Charge Information
element.
$
Transaction Information
Returned Interbank Settlement Amount
Interbank Settlement Date
Min 1 – Max 1 Min 1 – Max 1
419
```

## H0420

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=420|PDF 420]] · [[pacs.004#Jumlah kembali|Jumlah kembali]]

**pacs.004 Payment Return – Settlement Priority, Time Indication & Request**

```text
The pacs.004 message has two optional elements to capture the optional information related to the settlement
of the instructions.
420
Min 0 – Max 1
The Settlement Priority provides an optional choice of embedded codes to indicate the instruction’s
settlement priority from the perspective of the InstructingAgent. This point-to-point information may be used by
the InstructedAgent to identify the priority associated with the Settlement Method and should not be confused
with the Instruction Priority.
Min 0 – Max 1
The Settlement Time Indication optionally captures the time settlement occurred at a transaction administrator
such as a Market Infrastructure.
This DateTime can be captured in two nested elements, Debit Date Time and Credit Date Time.
pacs.004 Payment Return – Settlement Priority, Time Indication & Request
Note: Where the Settlement Method of the pacs.004 is ‘INDA’ (settled performed by the Instructed
Agent) this indicates the Settlement Priority. Code ‘INGA’ implies settlement has already occurred
for this point-to-point payment and therefore the Settlement Priority is not necessary.
Transaction Information
```

## H0421

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=421|PDF 421]] · [[pacs.004#Jumlah kembali|Jumlah kembali]]

**pacs.004 Payment Return – Returned Instructed Amount and Exchange Rate**

```text
421
pacs.004 Payment Return – Returned Instructed Amount and Exchange Rate
The mandatory Returned Instructed Amount captures currency and amount instructed by the
Debtor in the Return Chain, before deduction of charges, expressed in the currency as ordered by
the initiating party. This amount has to be transported unchanged through the transaction chain.
The Exchange Rate capture the factor (rate) used to convert an amount from one currency into
another. This reflects the currency pair price at which one currency was bought with another
currency.
Min 0 – Max 1
Min 1 – Max 1
£
$100
¥
Transaction Information
U
```

## H0422

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=422|PDF 422]] · [[pacs.004#Biaya pengembalian|Biaya pengembalian]]

**pacs.004 Payment Return – Charge Bearer**

```text
pacs.004 Payment Return – Charge Bearer
The pacs.004 Charge Bearer element uses an embedded code that is used to specify which party/parties
would bear any charges associated with processing the payment transaction. This element is comparable
with MT Field 71A ‘Details of Charges’
71A: Details
of Charges
Code Description
BEN Beneficiary
SHA Shared Charges
Charge
Bearer
(1.1)
Code Description
CRED Creditor
SHAR Shared
Note: Charge Bearer code DEBT (implying the Return Chain, Debtor will bear any charges) is removed from
the CBPR+ pacs.004. Should a non-CBPR+ Payment Return be received with Charge Bearer DEBT, it is
recommended to use SHAR in any onward processed Payment Return.
Transaction Information Charge Bearer
Min 1 – Max 1
422
```

## H0423

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=423|PDF 423]] · [[pacs.004#Biaya pengembalian|Biaya pengembalian]]

**pacs.004 Payment Return – Charge Information**

```text
pacs.004 Payment Return – Charge Information
Charge
Information
(0.*)
Amount
Currency
Agent BICFI
Name
Postal Address
The Charges Information element provides information on the return charges to be paid by the Charge
Bearer. This element is comparable with MT Fields: 71F ‘Senders Charges’ and 71G ‘Receiver’s Charges’,
although pre-paid charges (legacy 71G ‘Receiver’s Charges’ are an unlikely use case for Payment Returns
In addition to the legacy MT message the pacs.004 Charge
Information mandate the Agent, this represent the Agent
who has taken a charge (deduct from the transaction)
CBPR+ best practice recommends the use of the structured
Agent BIC.
Note: Charge Information element is required where a charge is taken on the Payment Return.A charge for
returning an incomplete payment by the originator of the Payment Return (Return Chain Debtor) is common
practice. It is encouraged that Agents who processed the original payment transaction consider the total
operation cost when defining their payment cost recovery model. Whereby further charges on Return Payments
should be avoided.
As the Charges Information element is repetitive it can capture charges related to previous legs of the
Payment Return transaction chain.
Transaction Information Charge Information
Min 0 – Max * Min 0 – Max 1
423
```

## H0424

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=424|PDF 424]] · [[pacs.004#Dua perspektif|Dua perspektif]]

**pacs.004 Payment Return - Instructed and Instructing Agents**

```text
pacs.004 Payment Return - Instructed and Instructing Agents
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
Transaction Information
Instructing Agent
Instructed Agent
pacs.004
Instructing
Agent: Agent B
Instructed
Agent: Agent C
pacs.004
Instructed
Agent: Agent B
Instructing
Agent: Agent C
424
pacs.008
Instructing
Agent: Agent C
Instructed
Agent: Agent D
pacs.002
Instructed
Agent: Agent C
Instructing
Agent: Agent D
```

## H0425

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=425|PDF 425]] · [[pacs.004#Dua perspektif|Dua perspektif]]

**pacs.004 Payment Return – Returned Chain**

```text
pacs.004 Payment Return – Returned Chain
B C E A
Debtor Debtor Agent Instructed Agent &
Creditor Agent
Creditor
Previous Instructing
Agent 1
Instructing Agent
B C E A
Creditor Creditor Agent Debtor Agent &
Instructing Agent
Debtor
Intermediary
Agent 2
Instructed Agent
D
Previous Instructing
Agent 2
D
Intermediary
Agent 1
Note: the static Previous InstructingAgent roles in the original payment transition to
Intermediary Agent roles in the return chain.
Account for parties in the return chain are not enable in version 9 of the pacs.004
therefore any Return Chain account TextualRules can be ignored 425
The mandatory Return Chain element captures all the parties involved in the return transaction, in much the same way the
underlying payment message captures all the parties involved in a payment.
In this element the role of the various parties change, to reflect the fact the payment is now a Payment Return, for example,
the Creditor Agent of the underlying payment may become the Debtor Agent of the Payment Return.
Although Ultimate Debtor and Ultimate Creditor are present in the Return chain it is extremely unlikely one of these Parties
would be involved in the return chain and can only do so if present as an Ultimate Party in the original payment.
Min 1 – Max 1
original return chain
Transaction Information
```

## H0426

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=426|PDF 426]] · [[pacs.004#Dua perspektif|Dua perspektif]]

**pacs.004 Payment Return – Returned Chain (continued)**

```text
pacs.004 Payment Return – Returned Chain (continued)
Arguably the most common example of a Payment Return is where it is initiated by the Creditor Agent of the
original payment, this Agent’s role the become the mandatory Debtor in the Return Chain element (as they
owe the money to the party the return is intended for).
Recognising that the original Creditor is not party to the return, for example, they might be a known customer
of the original Creditor Agent whereby a reject or return code ‘AC01’ may be used. In this way the original
Creditor was not involved in the Payment Return.
B C E A
Debtor Debtor Agent Instructed Agent &
Creditor Agent
Creditor
Previous Instructing
Agent 1
Instructing Agent
B C A
Creditor Creditor Agent Intermediary Agent 1 Intermediary Agent 2
D
Previous Instructing
Agent 2
426
Debtor &
Instructing Agent
Debtor Agent &
Instructed Agent
D E
original return chain
Transaction Information
Note: the static Previous Instructing Agent roles in the original payment transition to Intermediary
Agent roles in the return chain
```

## H0427

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=427|PDF 427]] · [[pacs.004#Dua perspektif|Dua perspektif]]

**pacs.004 Payment Return – Returned Chain (continued)**

```text
pacs.004 Payment Return – Returned Chain (continued)
Various other Payment Return use cases exist where the common principal is the initiator of the Payment
Return becomes the mandatory Debtor in the Return Chain element (as they owe the money to the party
the return is intended for). And the mandatory Creditor in the Return Chain element is the party the payment
is being returned to.
B C E A
Debtor Debtor Agent Instructed Agent Creditor Instructing Agent
B C A
Creditor Creditor Agent
D
427
Debtor &
Instructing Agent
Debtor Agent &
Instructed Agent
original return chain
Transaction Information
Note: a party Rejecting the payment using a pacs.002 would not be considered to be involved in
the Payment Return as they would not owe money to the party the return is intended for.
Creditor Agent Intermediary Agent 1
```

## H0428

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=428|PDF 428]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return – Return Reason Information**

```text
pacs.004 Payment Return – Return Reason Information
The Return Reason Information element captures detailed information on the return reason. Within this
element:
The code list representing the
Return Reason is part of the
ISO 20022 external code list
Min 1 – Max 1
Transaction Information Return Reason Information
Originator
Reason
Additional Information
• the Originator element helps identify the party who initiated the request to return the
payment. This party would have been included in the underlying payment and may also be
included the pacs.004 Return Chain.
• the Reason is mandatory and is represented by an externalised Code choice ( )
• the Additional Information element may also be included to provide further details on the
reason for return.
428
Take me tothe externalcode listsection
Take me to the external code list section
?
```

## H0429

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=429|PDF 429]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
429 429
Code Name ISO Definition High-Level Use Case
AC01 IncorrectAccountNumber
Format of the account number specified is not correct or
Account number is missing
Sent by any Agent when a settlement account number is incorrect
AC02 InvalidDebtorAccountNumber Debtor account number invalid or missing
Sent by any Agent when Debtor account number is incomplete
AC04 ClosedAccountNumber
Account number specified has been closed on the bank of
account's books
Sent by Creditor Agent when the Creditor account number is closed
AC06 BlockedAccount
Account specified is blocked, prohibiting posting of transactions
against it.
Sent by Creditor Agent when Creditor account is blocked from posting credit
entries.
Sent by any Agent when a settlement account is blocked
AC07 ClosedCreditorAccountNumber Creditor account number closed
Sent by Creditor Agent when account number is closed.
CBPRplus recommend using AC04, but support AC07 to remain interoperable
with other clearing systems.
AC13 InvalidDebtorAccountType Debtor account type is missing or invalid Sent by any Agent when Debtor account type element is incorrect
AGNT IncorrectAgent Agent in the payment workflow is incorrect
Sent by any Agent when an agent in the payment transaction has an incorrect
identification element
AG01 TransactionForbidden
Transaction forbidden on this type of account (formerly
NoAgreement)
Sent by any Agent when the type of payment transaction is not allowed for the
specified account
AG07 UnsuccesfulDirectDebit
Debtor account cannot be debited for a generic reason.
Code value may be used in general purposes and as a
replacement for AM04 if debtor bank does not reveal its
customer's insufficient funds for privacy reasons
Sent by Debtor Agent of a Direct Debit message, when debtor account can not
be debited.
AM02 NotAllowedAmount
Specific transaction/message amount is greater than allowed
maximum
Sent by any Agent when payment amount is above an allowed amount. For
example the clearing system with a upper amount threshold.
Definitions and High-Level Use Cases
```

## H0430

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=430|PDF 430]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
430 430
Code Name ISO Definition High-Level Use Case
AM03 NotAllowedCurrency
Specified message amount is a non processable currency
outside of existing agreement
Sent by any Agent when the currency of the payment is not allowed within the
existing business agreement
AM04 InsufficientFunds
Amount of funds available to cover specified message
amount is insufficient.
Sent by any Agent when there is not sufficient funds to settle the payment
transaction.
AM05 Duplication Payment is a duplicate of another payment
Sent by any Agent when the payment is a duplicate. CBPRplus recommend
using DUPL, but support AM05 to remain interoperable with other clearing
systems.
AM06 TooLowAmount
Specified transaction amount is less than agreed
minimum.
Sent by any Agent when the payment amount is below a minimum amount.
AM07 BlockedAmount
Amount specified in message has been blocked by
regulatory authorities
Sent by any Agent when the payment amount is blocked by regulators
AM09 WrongAmount Amount received is not the amount agreed or expected Sent by any Agent when the payment amount is incorrect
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
Sent by any Agent when the Creditor’s address is missing
Sent by Creditor Agent when the Creditor’s address is incorrect
BE05 UnrecognisedInitiatingParty
Party who initiated the message is not recognised by the
end customer
Sent by Creditor Agent when the initiating party is unknown to the beneficiary
BE07 MissingDebtorAddress
Specification of debtor's address, which is required for
payment, is missing/not correct.
Sent by any Agent when the address of the Debtor is missing or incorrect
Definitions and High-Level Use Cases
```

## H0431

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=431|PDF 431]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
431 431
Code Name ISO Definition High-Level Use Case
BE10 InvalidDebtorCountry Debtor country code is missing or invalid Sent by any Agent when the country code of the Debtor is missing or incorrect
BE11 InvalidCreditorCountry Creditor country code is missing or invalid
Sent by any Agent when the country code of the Creditor is missing or
incorrect
BE16 InvalidDebtorIdentificationCode
Debtor or Ultimate Debtor identification code missing or
invalid
Sent by any Agent when the identification of the Debtor or Ultimate Debtor is
missing or incorrect
BE17 InvalidCreditorIdentificationCode
Creditor or Ultimate Creditor identification code missing
or invalid
Sent by the any Agent when the identification of the Creditor or Ultimate
Creditor is missing or incorrect
CN01 AuthorisationCancelled Authorisation is cancelled.
Sent by any Agent when a third party debit authorisation has been cancelled
or is not in place.
CNOR Creditor bank is not registered
Creditor bank is not registered under this BIC in the
Clearing Settlement Mechanism (CSM)
Sent by any Agent when the Creditor Agent is not reachable in the Market
Infrastructure (CSM) and an appropriate correspondent can not be determined.
CURR IncorrectCurrency Currency of the payment is incorrect
Sent by the Creditor Agent when the Interbank Settlement Amount
Currency is not the same as the Creditor account currency and a currency
conversion is not accepted on the Creditor’s account.
CUST RequestedByCustomer Cancellation requested by the Debtor
Sent by any Agent upon request by Debtor. CBPRplus recommend using
FOCR, but support CUST to remain interoperable with other clearing systems.
DT01 InvalidDate Invalid date (eg, wrong or missing settlement date)
Sent by any Agent when the settlement date is in the past and an agreement
is in place to reject rather than apply the next possible value date.
DT04 FutureDateNotSupported Future date not supported
Sent by any Agent when a future settlement date is not supported or appear to
be an error e.g. is the wrong year.
Definitions and High-Level Use Cases
```

## H0432

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=432|PDF 432]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
432 432
Code Name ISO Definition High-Level Use Case
DUPL DuplicatePayment Payment is a duplicate of another payment Sent by any Agent when the payment is a duplicate
ERIN ERIOptionNotSupported
The Extended Remittance Information (ERI) option is not
supported.
Sent by any Agent when extended Remittance information (Related
Remittance Information) is not supported or bilaterally/multilaterally agreed
ED05 SettlementFailed Settlement of the transaction has failed.
Sent by any Agent when the settlement of payment has failed or been
unsuccessful.
FF03 InvalidPaymentTypeInformation
Payment Type Information is missing or invalid.
Generic usage if cannot specify Service Level or Local
Instrument code
Sent by any Agent when the Payment Type Information (Instruction Priority,
Clearing Channel) provided for the payment is incorrect or not supported.
FF04 InvalidServiceLevelCode Service Level code is missing or invalid
Sent by any Agent when the Payment Type Information Service Level
provided for the payment is incorrect or not supported
FF05 InvalidLocalInstrumentCode Local Instrument code is missing or invalid
Sent by any Agent when the Payment Type Information Local Instrument
provided for the payment is incorrect or not supported
FF06 InvalidCategoryPurposeCode Category Purpose code is missing or invalid
Sent by any Agent when the Payment Type Information Category Purpose
provided for the payment is incorrect or not supported
FF07 InvalidPurpose Purpose is missing or invalid
Sent by any Agent when the Purpose provided for the payment is either
missing or incorrect
FOCR FollowingCancellationRequest Return following a cancellation request
Sent by any Agent that has accepted a payment cancellation request
(camt.056) and subsequently is rejecting the unsettled payment instruction.
FR01 Fraud Returned as a result of fraud. Sent by any Agent when the payment is identified as fraudulent.
MD01 NoMandate No Mandate Sent by any Agent when a Direct Debit message has no mandate in place.
Definitions and High-Level Use Cases
```

## H0433

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=433|PDF 433]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
433 433
Code Name ISO Definition High-Level Use Case
MD02
MissingMandatoryInformationIn
Mandate
Mandate related information data required by the
scheme is missing.
Sent by any Agent when information required by the clearing scheme is
missing.
MD05 CollectionNotDue
Creditor or creditor's agent should not have collected the
direct debit
Sent by any Agent when a Direct Debit collection was not due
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
Reason has not been specified by agent. Sent by any Agent but no reason is specified
NARR Narrative
Reason is provided as narrative information in the
additional reason information.
Sent by any Agent the reason is provided as narrative information. Only to be
used where no other code is appropriate! (i.e. exceptional circumstances)
NOAS NoAnswerFromCustomer No response from Beneficiary
Sent by any Agent when the Creditor did not respond to query for additional
information in order that the payment could be credited e.g. currency control
documentation.
NOCM Not compliant (more generic)
Customer account is not compliant with regulatory
requirements, for example FICA (in South Africa) or any
other regulatory requirements which render an account
inactive for certain processing.
Sent by any Agent when the Creditor account is not compliant with certain
regulatory requirements.
RC01 BankIdentifierIncorrect
Bank Identifier code specified in the message has an
incorrect format (formerly
IncorrectFormatForRoutingCode).
Sent by any Agent when an incorrect BIC has been used in the payment
RC03 InvalidDebtorBankIdentifier Debtor bank identifier is invalid or missing Sent by any Agent when the Debtor Agent identification is incorrect or missing
Definitions and High-Level Use Cases
```

## H0434

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=434|PDF 434]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
434 434
Code Name ISO Definition High-Level Use Case
RC04 InvalidCreditorBankIdentifier Creditor bank identifier is invalid or missing
Sent by any Agent when the Creditor Agent identification is incorrect or
missing
RC08
InvalidClearingSystemMemberIden
tifier
ClearingSystemMemberidentifier is invalid or missing.
Generic usage if cannot specify between debit or credit
account
Sent by any Agent when the clearing system member identification for an
Agent is incorrect
RC11 InvalidIntermediaryAgent Intermediary Agent is invalid or missing Sent by any Agent when the intermediary agent identification is incorrect
RF01 NotUniqueTransactionReference
Transaction reference is not unique within the
message.
Sent by any Agent when the transaction reference (UETR and Instruction
Identification) are not unique
RR01
Missing Debtor Account or
Identification
Specification of the debtor’s account or unique
identification needed for reasons of regulatory
requirements is insufficient or missing
Sent by any Agent when the Debtor identification or debtor account is
missing, or the information provided are not sufficient
RR02 Missing Debtor Name or Address
Specification of the debtor’s name and/or address needed for
regulatory requirements is insufficient or missing.
Sent by any Agent since the Debtor name or Address is missing, or
information provided is not sufficient
RR03 Missing Creditor Name or Address
Specification of the creditor’s name and/or address needed
for regulatory requirements is insufficient or missing.
Sent by any Agent since the Creditor name or Address is missing, or
information provided is not sufficient
RR04 Regulatory Reason Regulatory Reason Sent by any Agent due to any unspecified regulatory reason
RR05 RegulatoryInformationInvalid
Regulatory or Central Bank Reporting information missing,
incomplete or invalid.
Sent by any Agent when the reporting information required by the central
bank or reporting authority is missing or not complete
RR06 TaxInformationInvalid Tax information missing, incomplete or invalid.
Sent by any Agent where required tax information is missing, not valid or not
complete
Definitions and High-Level Use Cases
```

## H0435

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=435|PDF 435]] · [[pacs.004#Mengapa dikembalikan|Mengapa dikembalikan]]

**pacs.004 Payment Return - Return Reason Codes**

```text
pacs.004 Payment Return - Return Reason Codes
435 435
Code Name ISO Definition High-Level Use Case
RR07 RemittanceInformationInvalid
Remittance information structure does not comply with rules
for payment type.
Sent by any Agent since the remittance information is incorrect
RR08 RemittanceInformationTruncated
Remittance information truncated to comply with rules for
payment type.
Sent by any Agent where the Structured Remittance Information has not
been bilaterally or multilaterally agreed, which or has resulted in truncation
RR09 InvalidStructuredCreditorReference Structured creditor reference invalid or missing.
Sent by any Agent when the structure of the creditor reference in the
remittance information is invalid or missing
RR11 InvalidDebtorAgentServiceID Invalid or missing identification of a bank proprietary service.
Sent by any Agent where the proprietary identification for the Debtor is
invalid or not understood
RR12 InvalidPartyID
Invalid or missing identification required within a particular
country or payment type.
Sent by any Agent where a proprietary party identification is considered
invalid or not understood
RUTA ReturnUponUnableToApply
Return following investigation request and no remediation
possible.
Sent by any Agent that is unsatisfied with the outcome of the unable to
apply request and is subsequently rejecting the payment instruction.
Alternatively it can be used by the original Creditor Agent when the creditor
is unable to apply the transaction
TM01 Invalid Cut off time
Associated message, payment information block, or
transaction was received after agreed processing cut-off
time.
Sent by any Agent when the message was received after the agreed
processing cut off time and an agreement is in place to reject rather than
apply the next possible value date.
UPAY UnduePayment Payment is not justified. Sent by any Agent the payment is undue
Definitions and High-Level Use Cases
```

## H0436

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=436|PDF 436]] · [[pacs.004#Potret sebelum dan sesudah|Potret sebelum dan sesudah]]

**pacs.004 Payment Return – Original Transaction Reference**

```text
pacs.004 Payment Return – Original Transaction Reference
The Original Transaction Reference optionally capture elements related to the original transactions.
The inclusion of this element is particularly useful where the Payment Return includes an Agent not party to
the original transaction, or where a significant time lapse has occurred between the original payment and the
Payment Return i.e., information may have been archived by Agent in the Return chain.
CBPR+ has two rules describing when the Original Transaction Reference should be used.
The Amount within the nesting of this Original Transaction Reference element only allows for the Instructed
Amount, as instructed by the Debtor in the original payment initiation request. If the Instructed Amount was
present in the original payment, populating this data is simple. However, we should also recognise the
Instructed Amount is not always present (and in fact is not available in the pacs.009), whereby this value
should represent the amount in the Interbank Settlement Amount of the pacs message being returned. The
use of Instructed Amount is best described in the pacs.008 Currency and Amount section.
Min 0 – Max 1
Transaction Information Original Transaction Reference
436
Note: the role of Parties and Agent in Original element remain unchanged
unlike elements such as the Return chain
```

## H0437

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=437|PDF 437]] · [[pacs.004#Potret sebelum dan sesudah|Potret sebelum dan sesudah]]

**Payment Return (pacs.004) – Highlighting key considerations.**

```text
Payment Return (pacs.004) – Highlighting key considerations.
Within the Payment Return (pacs.004)
• the Original Group Information element is used to refers to original message for which the return relates to.
e.g. based upon the above example pacs.008 as the original message would be included in the pacs.004
• the Transaction Information > Original UETR element would include UETR of the payment message
received. i.e. the same UETR is used on the Payment Return.
• the Original Transaction Reference element includes detail from the Original Message Name Identification
e.g. the Debtor of the original pacs.008.001.xx
• the Return Chain element includes the parties in the return payment chain, noting the parties reverse (i.e.
change role) from the original payment whereby the Debtor of the original payment becomes the Creditor
in the Return Chain.
pacs.008
pacs.004 pacs.004
pacs.008 pacs.008
+ Return
Reason
+ Return
Reason
pacs.002
+ Reject
Reason
B C A D
437
```

## H0438

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=438|PDF 438]] · [[pacs.004#Utuh, sebagian, atau pembayaran baru|Utuh, sebagian, atau pembayaran baru]]

**Index of pacs.004 Use Cases**

```text
Index of pacs.004 Use Cases
Use case should be considered as a principal example whereby use case may be cross referenced e.g. a use case involving a Market Infrastructure
can apply the Market Infrastructure legs to other use cases.
Serial Customer Payments
Use Case p.4.1.1 – Payment Return (pacs.004) of an incomplete Customer Credit Transfer (pacs.008)
Use Case p.4.1.2 – Payment Return (pacs.004) of a complete Customer Credit Transfer (pacs.008)
Use Case p.4.1.2.a – Partial Payment Return (pacs.004) of a complete Customer Credit Transfer (pacs.008)
Use Case p.4.1.2.b – Refund Payment of a complete Customer Credit Transfer (pacs.008)
Use Case p.4.1.3 - Payment Return (pacs.004) of an incomplete Customer Credit Transfer (pacs.008) involving a Market Infrastructure
Serial Financial Institution Payments
Use Case p.4.2.1 - Payment Return (pacs.004) of an incomplete Financial Institution Credit Transfer (pacs.009)
Use Case p.4.2.2 - Payment Return (pacs.004) of a complete Financial Institution Credit Transfer (pacs.009)
Use Case p.4.2.3 - Payment Return (pacs.004) of an incomplete Financial Institution Credit Transfer (pacs.009) involving a Market Infrastructure
Cover Method Payments
Use Case p.4.3.1.a - Payment Return (pacs.004) of an incomplete payment using the cover method
Use Case p.4.3.1.b - Payment Return (pacs.004) of an incomplete payment using the cover method
Use Case p.4.3.2 - Payment Return (pacs.004) of a complete payment using the cover method
Use Case p.4.3.2.a - Payment Return (pacs.004) of a complete payment using the cover method
Use Case p.4.3.3 - Payment Return (pacs.004) of an incomplete cover payment
438
```

## H0439

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=439|PDF 439]] · [[pacs.004#Utuh, sebagian, atau pembayaran baru|Utuh, sebagian, atau pembayaran baru]]

**Payment Return (pacs.004) of an incomplete Customer Credit Transfer (pacs.008)**

**Cara membaca kasus** · Rekening kreditur ditutup setelah ruas ke D sudah diselesaikan. D memakai return karena dana harus bergerak kembali walau nasabah belum dikredit.

```text
Having received the payment Agent
D recognises the payment can not
be completed as requested e.g. the
Creditor’s account is closed. Agent
D return the payment to Agent C
(as the original payment had
already settled) together with the
return reason.
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
Payment Return (pacs.004) of an incomplete Customer Credit Transfer
(pacs.008)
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
pacs.004
+ Return
Reason
A B C D
Use Case p.4.1.1
439
```

## H0440

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=440|PDF 440]] · [[pacs.004#Utuh, sebagian, atau pembayaran baru|Utuh, sebagian, atau pembayaran baru]]

**Payment Return (pacs.004) of a complete Customer Credit Transfer (pacs.008)**

**Cara membaca kasus** · Transfer sudah selesai sampai kreditur. Tentukan sumber keputusan pengembalian lalu pertahankan referensi pembayaran semula.

```text
Creditor determines that they wish
to return the payment e.g. they are
unable to apply, and instructs their
bank (Agent D) to return the
payment together with the reason.
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
Payment Return (pacs.004) of a complete Customer Credit Transfer (pacs.008)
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
7
Agent C return funds to Agent B, together
with the reason code for return.
Agent B return funds to Agent A,
together with the reason code for return.
8
8
pacs.008 pacs.008
+ Return
Reason
+ Return
Reason
2
3 4
pacs.004
+ Return
Reason
5
6
Agent D credits the account of
the Creditor, and may optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053)
5
6
Agent D returns the payment to
Agent C using a Payment Return
message (pacs.004) also
including the return reason code.
.
A B C D
7
Use Case p.4.1.2
440
```

## H0441

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=441|PDF 441]] · [[pacs.004#Utuh, sebagian, atau pembayaran baru|Utuh, sebagian, atau pembayaran baru]]

**Partial Payment Return (pacs.004) of a complete Customer Credit Transfer (pacs.008)**

**Cara membaca kasus** · Nilai berlebih dapat dikembalikan sebagian. Setelah aksi pertama, hitung berapa sisa yang masih dapat dikembalikan dalam konteks pokok yang sama.

```text
Creditor determines that they wish
to partially return the payment e.g.
they were over paid or provide a
partial refund, and instructs their
bank (Agent D) to partially return
the payment together with the
reason.
Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
Partial Payment Return (pacs.004) of a complete Customer Credit Transfer
(pacs.008)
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
7
Agent C return funds to Agent B, together
with the reason code for return.
Agent B return funds to Agent A,
together with the reason code for return.
8
8
pacs.008 pacs.008
+ Return
Reason
+ Return
Reason
2
3 4
pacs.004
+ Return
Reason
5
6
Agent D credits the account of
the Creditor, and may optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053)
5 6
Agent D returns the payment to
Agent C using a Payment Return
message (pacs.004) also
including the return reason code.
.
A B C D
7
Use Case p.4.1.2.a
441
```

## H0442

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=442|PDF 442]] · [[pacs.004#Utuh, sebagian, atau pembayaran baru|Utuh, sebagian, atau pembayaran baru]]

**Refund Payment of a complete Customer Credit Transfer (pacs.008)**

**Cara membaca kasus** · Penjual mengembalikan harga melalui pembayaran baru. Kaitannya bersifat komersial. Hindari mengubah pembayaran lama menjadi gagal.

```text
Creditor determines that they wish
to refund the payment e.g. they
could not provide the goods or
services paid for. They instruct a
new payment from their bank
account. Agent C processes the payment
on Agent D
Agent B processes the payment
on Agent C
Refund Payment of a complete Customer Credit Transfer (pacs.008)
pacs.008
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
pacs.008 pacs.008
2
3 4 5
Agent D credits the account of
the Creditor, and may optionally
provide a notification e.g. credit
notification in addition to an
account statement (camt.053)
5
A B C D
Use Case p.4.1.2.b
442
In some circumstances the Creditor may take it upon themselves to provide a refund, using a new
payment. Equally the period the original payment is store prior to data archive, particularly by the Creditor
Agent, is not indefinite. Whereby a new payment may be used as a refund. Due to the nature of this
refund not being identified as a Payment Return, reversal indicatory in the statement entry and reason
codes describing the nature of the refund are unlikely.
```

## H0443

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=443|PDF 443]] · [[pacs.004#Infrastruktur dan lembaga|Infrastruktur dan lembaga]]

**Payment Return (pacs.004) of an incomplete Customer Credit Transfer (pacs.008) involving a Market Infrastructure**

**Cara membaca kasus** · Telusuri penyelesaian sistem pasar pada pembayaran nasabah. Alur balik harus memperhitungkan bank yang benar-benar telah menerima dana.

```text
Having received the payment Agent
B recognises the payment can not
be completed as requested e.g. the
Creditor’s account is closed. Agent
B returns the payment to Agent A
using a Payment Return message
(pacs.004) also including the return
reason code.
The payment is settled via the
local ISO 20022 Market
Infrastructure, whereby the
payment is forwarded to the
Creditor Agent (B)
Payment Return (pacs.004) of an incomplete Customer Credit Transfer
(pacs.008) involving a Market Infrastructure
pacs.008
pacs.004
1
1
Debtor initiates a payment
instruction to the Debtor Agent
2
Debtor Agent (A) initiates a
serial payment towards the
Creditor Agent (B) using the
local currency ISO 20022
Market Infrastructure
3 4 The Market Infrastructure returns the
payment performing the necessary
settlement posting between Agent B
and Agent A.
4
pacs.008
+ Return
Reason
2
3
+ Return
Reason
pacs.004 A B
pre-settlement reject see
pacs.002 section
Use Case p.4.1.3
Market Infrastructure will either conform to HVPS+ guidelines or establish their
own usage guidelines based on the ISO 20022 standard.
443
```

## H0444

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=444|PDF 444]] · [[pacs.004#Infrastruktur dan lembaga|Infrastruktur dan lembaga]]

**Payment Return (pacs.004) of an incomplete Financial Institution Credit Transfer (pacs.009)**

**Cara membaca kasus** · Transfer lembaga belum mencapai penerima tetapi suatu ruas sudah selesai. Ruas itu membutuhkan pengembalian, walau keseluruhan belum berhasil.

```text
Having received the payment
instruction Agent D recognises the
payment can not be completed as
requested e.g. the Creditor’s account
is closed. Agent D rejects the
payment to Agent C using a Status
Information message (pacs.002) also
including the return reject code.
Payment Return (pacs.004) of an incomplete Financial Institution Credit Transfer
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
3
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
Use Case p.4.2.1
444
camt.053
pacs.009
```

## H0445

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=445|PDF 445]] · [[pacs.004#Infrastruktur dan lembaga|Infrastruktur dan lembaga]]

**Payment Return (pacs.004) of a complete Financial Institution Credit Transfer (pacs.009)**

**Cara membaca kasus** · Transfer lembaga telah selesai. Simpan rantai pihak arah balik dan acuan asli agar penerima mengetahui kewajiban mana yang dikoreksi.

```text
Having received the payment Agent
D recognises the payment is
incorrect e.g. the wrong amount
was received . Agent D sends a
Payment Return to Agent C
including the return reason.
Payment Return (pacs.004) of a complete Financial Institution Credit Transfer
(pacs.009)
pacs.004
1
1
Agent A as the Debtor initiates
a payment instruction to the
Debtor Agent (Agent B)
2
Debtor Agent (B) debits the
account of Agent A and
initiates a serial payment
towards the Creditor (Agent D)
using Agents C as an
intermediary.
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
camt.053
3
Creditor Agent (C) credits the
account of Agent D and may
optionally provide a notification
e.g. credit notification, in
addition to an account
statement (camt.053)
3
pacs.004 A B D C
5
5
Use Case p.4.2.2
+ Return
Reason
445
camt.053
pacs.009
```

## H0446

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=446|PDF 446]] · [[pacs.004#Infrastruktur dan lembaga|Infrastruktur dan lembaga]]

**Payment Return (pacs.004) of an incomplete Financial Institution Credit Transfer (pacs.009) involving a Market Infrastructure**

**Cara membaca kasus** · Sistem pasar menjadi bagian dari alur balik pembayaran lembaga. Bedakan bukti penyelesaian sistem dan bukti di rekening lembaga tujuan.

```text
Having received the payment Agent
C recognises the payment can not
be completed as requested e.g. the
Creditor’s account is closed. Agent
C returns the payment towards
Agent B using a Payment Return
message (pacs.004) also including
the return reason code.
Payment Return (pacs.004) of an incomplete Financial Institution Credit
Transfer (pacs.009) involving a Market Infrastructure
pacs.004
1
1
Agent A as the Debtor initiates
a payment instruction to the
Debtor Agent (Agent B)
2
Debtor Agent (B) debits the
account of Agent A and
initiates a serial payment
towards the Creditor (Agent D)
using the local currency ISO
20022 Market Infrastructure.
4
Agent B advises Agent A of the return
of payment together with the reason
using the camt.053 and may optionally
provide a notification e.g. credit
notification.
pacs.009
+ Return
Reason
2
pacs.009
+ Return
Reason
pacs.004
The payment is settled via the
local ISO 20022 Market
Infrastructure, whereby the
payment is forwarded to the
Creditor Agent (C)
3
3
5
5
The payment return is settled via the
local ISO 20022 Market Infrastructure,
whereby the payment return is
forwarded to the Creditor Agent (B)
4 Agent C returns the payment to
Agent B, together with the reason
code for return via the local currency
ISO 20022 Market Infrastructure.
A B C
6
6
Use Case p.4.2.3
Market Infrastructure will either conform to HVPS+ guidelines or establish their
own usage guidelines based on the ISO 20022 standard.
D
446
camt.053
pacs.009
```

## H0447

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=447|PDF 447]] · [[pacs.004#Cover bermasalah|Cover bermasalah]]

**Payment Return (pacs.004) of an incomplete payment using the cover method**

**Cara membaca kasus** · D meminta pengembalian dana cover yang sudah diselesaikan. Periksa laporan rekening D pada C dan alasan pengembalian.

```text
Agent D instructs the return of settled
covering funds, together with the
reason for return.
Agent C produces an end of day account
statement report. An optional real time
notifications e.g. credit notification
(camt.054) may have also been created
at the time of the credit posting
Agent C receives the payment
and credits the account of
Agent D
Agent B processes the payment
on to Agent C
Payment Return (pacs.004) of an incomplete payment using the cover method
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
credit the account of Agent (D)
with their correspondent (Agent
C)
3
4 5
5
7
Agent C returns the settled covering
funds to Agent B, together with the
reason code for return.
Agent C returns the settled covering
funds to Agent B, together with the
reason code for return.
8
8
6
+ Return
Reason
+ Return
Reason
3 4
6
A
B C
D
7
Having received the payment, Agent D recognises the payment can not be
completed as requested e.g. the Creditor’s account is closed. Having not
completed any accounting to the Creditor, but with the payment having
settled Agent D can only return the payment also providing the return
reason code.
Use Case p.4.3.1.a
447
+ Return
Reason
pre-settlement rejects see
pacs.004 use case p.2.3.1
```

## H0448

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=448|PDF 448]] · [[pacs.004#Cover bermasalah|Cover bermasalah]]

**Payment Return (pacs.004) of an incomplete payment using the cover method**

**Cara membaca kasus** · Ketika D belum melakukan setelmen INDA, ada penolakan di ujung dan pengembalian di hulu. Bandingkan h.401 agar tidak menghitung contoh sebagai dua insiden.

```text
Having not settled the pacs.009 cov
Agent D rejects the covering funds,
together with the reason for rejection.
Agent C receives the payment and credits their internal account with Agent D.
Agent C forwards a pacs.009 cov with Settlement Method INDA (indicating
Agent D is responsible for the settlement of this leg of the payment transaction.
Agent B processes the payment
on to Agent C
Payment Return (pacs.004) of an incomplete payment using the cover method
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
Agent B returns the settled covering
funds to Agent A, together with the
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
Use Case p.4.3.1.b
448
+ Reject
Reason
pacs.002
post-settlement return see
pacs.004 use case p.4.3.1.a
```

## H0449

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=449|PDF 449]] · [[pacs.004#Cover bermasalah|Cover bermasalah]]

**Payment Return (pacs.004) of a complete payment using the cover method**

**Cara membaca kasus** · Penerima sudah dikredit setelah cover cocok. Telusuri pengembalian berikutnya terhadap pembayaran awal yang benar-benar lengkap.

```text
Agent D requests the return of
covering funds, together with the return
reason.
Agent C produces an end of day
account statement report. An
optional real time notifications e.g.
credit notification may have also
been created at the time of the
credit posting
Agent C receives the payment and
credits the account of Agent D
Agent B processes the payment
on Agent C
Payment Return (pacs.004) of a complete payment using the cover method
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
credit the account of Agent (D)
with their correspondent (Agent
C)
3
4
5
5
8
Agent C return of covering funds to
Agent B, together with the reason code
for return.
Agent B return of covering funds to
Agent A, together with the reason code
for return.
9
9
7
+ Return
Reason
+ Return
Reason
4 3
6
Creditor determines that they wish
to return the payment e.g. they are
unable to apply, and instructs their
bank (Agent D) to return the
payment together with the reason.
Agent D reconciles the covering
funds and credits the account of the
Creditor, and may optionally
provide a notification e.g., credit
notification (camt.054)
6
7
A
B C
D
8
Use Case p.4.3.2
449
+ Return
Reason
```

## H0450

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=450|PDF 450]] · [[pacs.004#Cover bermasalah|Cover bermasalah]]

**Payment Return (pacs.004) of a complete payment using the cover method**

**Cara membaca kasus** · Ada ruas lanjutan ke E setelah D mencocokkan dana. Temukan bank pemberi kredit terakhir sebelum menggambar rantai pengembalian.

```text
Agent E returns the original pacs.008, using a
pacs.004 together with the reason for return.
Agent C produces an end of day account
statement report. An optional real time
notifications e.g. credit notification
(camt.054) may have also been created
at the time of the credit posting
Agent C receives the payment and credits
the account of Agent D
Agent B processes the payment
on Agent C
Payment Return (pacs.004) of a complete payment using the cover method
pacs.008
pacs.004
pacs.009 cov
1
1
Debtor initiates a payment
instruction to the Debtor Agent
Debtor Agent (A) initiates a
payment using the cover
method to the Creditor Agent
(D)
2a
2b
2b
In parallel the Debtor Agent (A)
initiates a covering payment to
credit the account of Agent (D)
with their correspondent (Agent
C)
3
4
5
5
8
10
11
6
+ Return
Reason
3 4
A
B C
D
9
Use Case p.4.3.2.a
pacs.008 2a
pacs.004
9
10
Agent D reconciles the covering
funds and processes the payment
onto Agent E
Agent E credits the account of
the Creditor, and may optionally
provide a notification e.g., credit
notification in addition to an
account statement (camt.053)
E
7
7
Creditor determines that they wish to return the payment
e.g. they are unable to apply, and instructs their bank
(Agent E) to return the payment together with the reason.
8
Agent D returns the original pacs.009
cov, using a pacs.004 together with the
reason for return.
Agent C return of covering funds to
Agent B, together with the reason code
for return.
11 Agent B return of covering funds to
Agent A, together with the reason code
for return.
+ Return
Reason
+ Return
Reason
+ Return
Reason
450
```

## H0451

[[ISO 20022_Programme_UHB_SR2026_FinalEdition v2.0.pdf#page=451|PDF 451]] · [[pacs.004#Cover bermasalah|Cover bermasalah]]

**Payment Return (pacs.004) of an incomplete cover payment**

**Cara membaca kasus** · C tidak memiliki rekening D. C menolak, B mengembalikan dana yang sudah diselesaikan, A meminta pembatalan perintah langsung. Setiap tindakan punya objek berbeda.

```text
Agent C receives the payment and
recognises the payment can not be
completed as requested e.g. the Agent D
does not maintain an account with them.
Agent B processes the payment
on Agent C
Payment Return (pacs.004) of an incomplete cover payment
pacs.008
pacs.002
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
credit the account of Agent (D)
with their correspondent (Agent
C)
3
4
4
Agent C rejects the covering funds to
Agent B, together with the reason code
for rejection.
Agent B return of covering funds to
Agent A, together with the reason code
for return.
5
5
+ Reject
Reason
+ Return
Reason
Agent A initiates a Request for
Cancellation include the Cancellation
reason code
3
camt.05
6
6
6
A
B C
D
Use Case p.4.3.3
451
See use case p.8.2.1 for the cover payment sample
c.29.2.2 for case resolution and p.56.2.2 for
payment return
```
