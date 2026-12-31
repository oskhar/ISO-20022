---
tags:
  - cbpr/ujian
edisi: "SR 2026"
---

# Simulasi D

**English case practice** · [[Jalur ujian]] · [[Jurnal belajar]]

Pilih satu jawaban terbaik untuk setiap kasus. Catat alasan dan tingkat keyakinan sebelum membuka pembahasan.

## Soal 1

The message definition stays the same, but a new usage restriction is introduced. Which identifier can distinguish the new guideline?

- A. Debtor Account
- B. Creation Date alone
- C. Business Service
- D. Interbank Settlement Date

## Soal 2

A developer wants to add a private Market Practice value to all CBPR+ headers. What is the prudent reading of the handbook?

- A. Use Market Practice instead of BizSvc
- B. Always insert the bank name
- C. Consult the service administrator before using a specific value
- D. Make the element mandatory for every transfer

## Soal 3

A payment return processor must identify whether the original transfer used the cover profile. Which optional BAH component could help?

- A. Current Creation Date
- B. Priority
- C. Character Set
- D. Related

## Soal 4

Which reference is intended to remain unchanged along the same customer payment chain?

- A. Every settlement account
- B. Every message sender
- C. Every instruction identifier
- D. EndToEndId

## Soal 5

A DEBT payment carries charges deducted from the instructed principal. What requires review?

- A. Deducted charges conflict with the stated bearer in this context
- B. The receiver must always be a corporate
- C. The transaction must become a cheque
- D. The UETR should be regenerated

## Soal 6

Charges were booked in a different currency. Which representation is recommended for transparency?

- A. Always omit the charge
- B. Show them in the interbank settlement currency
- C. Always use the debtor account currency
- D. Change the original instruction amount

## Soal 7

An instruction is intended for the creditor agent several hops away. Where does it belong in the regular profile?

- A. Instruction for Next Agent only
- B. Instruction for Creditor Agent
- C. Original UETR
- D. Clearing System Reference

## Soal 8

In the core payment settling an ADV, which prefix identifies the underlying creditor in the last available instruction information occurrence?

- A. /UDLC/
- B. /INS/
- C. /INTA/
- D. /COPY/

## Soal 9

A beneficiary bank wants to anticipate a funds movement before its business day ends. The transfer is for financial institutions. Which pairing is appropriate?

- A. pacs.009 COV and camt.109
- B. pacs.008 and pain.002 only
- C. camt.055 and camt.058
- D. pacs.009 ADV and core

## Soal 10

A cover leg reaches its instructed agent with INDA and has not been settled. The agent cannot process it. What could happen on that leg?

- A. Rejection with a reason
- B. Mandatory second customer credit
- C. Automatic acceptance of every leg
- D. Issuing an account reporting request as a rejection

## Soal 11

A creditor agent confirms completion on the creditor account. Which status most specifically expresses this?

- A. ACSC
- B. ACCC
- C. ACWP
- D. ACTC

## Soal 12

The debtor account is open but has insufficient funds. Which listed reason most directly describes this?

- A. BE04
- B. AC04
- C. AM04
- D. DT04

## Soal 13

Which value ties a return to the tracking reference of the original payment?

- A. Last Page Indicator
- B. New return message ID
- C. New creation time
- D. Original UETR

## Soal 14

Who becomes the creditor in the ordinary return chain illustrated in the handbook?

- A. The network operator
- B. The original creditor
- C. The original debtor
- D. The reporting recipient

## Soal 15

A settled payment was too large and only the excess will be returned through the bank return flow. What should the system support?

- A. A partial pacs.004 linked to the original
- B. Only a full return
- C. Deletion of the original payment
- D. A technical acknowledgement as repayment

## Soal 16

Cover fails downstream while a direct instruction is outstanding. What may the initiating agent still need to request?

- A. An unrelated new credit
- B. Cancellation of the direct instruction
- C. A cheque stop notification
- D. A copy of a different statement only

## Soal 17

A notification contains multiple debit and credit entries. What should the consumer do?

- A. Process each entry in its own account context
- B. Keep only the first entry
- C. Treat all amounts as credits
- D. Treat the notification as an opening balance

## Soal 18

Which reported status can be reversed using the reversal indicator in this example?

- A. PDCR
- B. BOOK
- C. ACSP
- D. RJCR

## Soal 19

An optional Entry Details block is present in the notification. What is required inside according to the slide?

- A. A cheque stale date
- B. A new BAH
- C. Transaction Details
- D. A new report request

## Soal 20

A new external reason code is published. What should the team examine before changing the message version?

- A. Only the payment amount
- B. Only the last digit of the message name
- C. Only the previous production payload
- D. The external code set and applicable profile

[[Pembahasan D]]
