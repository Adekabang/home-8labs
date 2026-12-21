---
title: "Billing, plans, and invoices"
description: "Use Client Panel as the authority for hosted prices and payment terms."
contentId: "customer-billing-plans-overview"
owner: "8Labs support"
reviewedVersion: "LabsPanel 6.0.43"
reviewedDate: "2026-12-21"
translationStatus: "original"
---

**Audience:** the service account holder or an authorized billing contact.
For hosted 8Labs services, [Client Panel](https://my.8labs.id) is authoritative for live stock, price, payment, and invoices.
[Cloud Panel](https://cloud.8labs.id) controls server runtime. It is not a replacement checkout for an externally billed service.

<span id="virtual-labs"></span><span id="other-product-families"></span><span id="the-model"></span>

## Review the actual product terms

Product families can use different billing units and network entitlements.
Some offers use LAB Coin; do not assume every service uses coins or has the same renewal model.
Review the checkout summary rather than historic price tables.
Check vCPU, memory, storage, transfer allowance, IP types, term length, tax, and renewal conditions before paying.
Do not infer a refund policy, uptime guarantee, or backup entitlement from this software guide.

<span id="payment-methods"></span><span id="topping-up"></span><span id="who-pays"></span><span id="solvency"></span>

Share the original product link. Checkout links can keep the plan and product options. When you reopen a link, select the operating system again and enter the hostname. The current checkout keeps the VM password and hostname out of the URL.

Older links can still contain sensitive details. If you shared a link that included a VM password, change that password inside the VM. Keep the old link out of support tickets.

## Make and verify a payment

1. Sign in to Client Panel with the service account.
2. Open the intended order or invoice.
3. Confirm its amount, currency or billing unit, and reference.
4. Select a payment method offered by that checkout.
5. Follow its payment instructions.
6. Return to the invoice and check the confirmed status.

A payment submitted to a bank or gateway is not necessarily confirmed in Client Panel.
Do not create duplicate payments because provisioning is still queued.
If the status remains pending, contact support privately with the invoice reference and payment time.
Never post transfer receipts, account details, or payment links publicly.

## Follow a paid order to your VM

Open **Services** in Client Panel and select the service ID from your order. Two services can have the same hostname. Keep the service page open while the progress updates.

| Status | What to do |
| --- | --- |
| **Awaiting activation** or **Waiting for a provisioning worker** | Check the invoice once. A paid order may still be queued. |
| **Creating your VM and installing the OS** | Wait for installation. The server link is not available yet. |
| **VM ready** | Choose **Go to Server**. Complete two-factor authentication if prompted. Check the selected server, power state and assigned addresses. |
| **Provisioning needs attention** | Contact support privately with the service ID and invoice reference. Do not order or pay again. |

If sign-in expires, return to that service and choose **Go to Server** again. Never share the sign-in link. If a different VM opens, leave its controls untouched and contact support.

<span id="billing-details-on-your-invoice"></span><span id="invoices-tax"></span>
<span id="invoices-amp-tax"></span><span id="invoices--tax"></span>

## Find invoices and billing details

Open the service or invoice area in Client Panel.
Use the available invoice view or download action and review the recorded billing details.
Ask support to correct an inaccurate invoice through the approved process.
Do not edit a downloaded invoice to misrepresent its source.
Tax and invoice requirements depend on the applicable service and approved provider policy.

<span id="seeing-what-a-server-costs"></span><span id="ip-add-ons"></span><span id="changing-a-plan"></span>

## Change resources or renew a service

Check the service's offered change or renewal options in Client Panel.
Confirm the effective date, price difference, disk limitations, network add-ons, and downtime before agreeing.
A larger plan does not prove that every guest partition grows automatically.
Changing a primary IP or moving a folder in Cloud Panel is not approval for a different provider plan.

Keep these stages separate: invoice paid, desired plan recorded, resource operation accepted, and effective VM resources confirmed. A paid invoice or saved plan does not prove CPU, RAM, or disk changes completed.

Wait for the approved resource operation. Use a controlled shutdown followed by startup only when the current operation or support permits it. **Restart** is not equivalent. Verify effective VM resources after completion, then check guest partition sizes separately.

If an operation is pending or its outcome is unknown, contact support before another change. Do not resubmit a timed-out mutation, repeat payment, or reapply an obsolete resource target. Refresh and request review if the intended plan changes.

<span id="deleting-a-server-refunds"></span>
<span id="deleting-a-server-amp-refunds"></span><span id="deleting-a-server--refunds"></span>

## Stop, cancel, or request a refund review

**Immediate cancellation deletes the VM and its data.** Save a copy outside the VM first. Check the service ID and the selected timing before you confirm.

**Cancellation received. Removing your VM.** means the request is in progress. Wait for **Cancelled. VM removed.** If the page asks you to check removal, give support the service ID. VM removal does not confirm a refund.

Stopping a server retains its runtime resources and does not necessarily stop provider charges.
Deleting a server can destroy data without cancelling the provider service.
Use Client Panel's supported cancellation process or ask support which action ends your service obligations.
Keep an independent backup before termination. Do not assume deletion refunds unused time or a failed installation triggers a refund.
Support must review the original order and applicable policy.

<span id="notifications"></span><span id="referrals"></span>

## Messages and optional offers

Check the contact address and notification preferences associated with your service.
A missed email does not establish that an invoice or renewal is absent.
Referral credit, promotional balances, and service credits apply only when the current offer explicitly provides them.
Do not assume credits are transferable or withdrawable.

## Optional native LabsPanel billing

LabsPanel software can offer wallets, plan assignments, metered usage, and prepaid terms on deployments that enable them.
That capability does not mean it is the hosted 8Labs billing path for your order.
**Do not pay twice:** ask support before using a native Cloud Panel wallet for an externally billed service.
An externally managed server can intentionally have no native billing plan or self-delete control.
Turning native billing off does not erase existing invoices, history, or payment obligations.
Organization runtime access does not by itself transfer provider invoice ownership.

[Order and first access](/docs/getting-started/intro/) · [Support](/docs/help/contact/)
