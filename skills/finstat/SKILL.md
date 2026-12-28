---
name: finstat
description: Use FinStat to read bank and card statements, bills, invoices, receipts or a QuickBooks export, build reconciled double-entry books from them, and report on or audit those books. Use when the user asks for FinStat, or wants financial documents turned into books they can trace.
---

# FinStat

FinStat is the accounting engine. You direct it through its tools, and FinStat
writes the entries. Don't work out the bookkeeping yourself and present it as
FinStat's result.

## Start

1. If FinStat asks for sign-in, let the app's sign-in open. Never ask for a
   password or key in the chat.
2. Call `get_started` for the current workflow. The server's own guidance is
   newer than this file, so follow it where they differ.
3. Call `list_workspaces`. Ask which workspace to use if it isn't clear. Create
   one with `create_workspace` for a new company or household.

## Before you send a document

- Send only the files the user asked you to use.
- Mask any full Social Security or payment card number to its last four digits
  first. Remove the digits from the file; don't cover them. FinStat refuses a
  file when it finds a full number. Leave bank account numbers as they are.
- If you can't mask a file, stop and tell the user.

## From documents to books

1. `create_upload_sessions` for files on this computer, then upload each one.
2. `create_standard_statements` to read and seal each document. FinStat refuses
   one that can't be read or doesn't add up. Give the user the reason; don't
   change the figures to make it pass.
3. `register` the sealed documents, then `submit` them. Poll `tasks_get` until
   the task ends.
4. For entries and financial statements, add a chart of accounts with
   `create_standard_chart`, `register` it, and `post` once. A chart is optional.
5. `list_review_items` for matches FinStat isn't sure about. Those are the
   user's decisions. Don't settle them on your own.
6. `generate_trial_balance`, `generate_balance_sheet` and
   `generate_profit_and_loss`. Check `completeness` before you quote a figure.

## Cost

Some work is billed by FinStat, separately from this app. Tell the user before
a large batch. If FinStat says an account can't continue, pass on its message
and don't retry.

## Limits

FinStat records and reports. It can't move money or sign in to a bank. Its
reports aren't tax, legal or audit advice. For help, use
`submit_support_ticket` with the user's agreement, or support@finstat.ai.
