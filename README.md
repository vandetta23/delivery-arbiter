# Delivery Arbiter

An escrow Intelligent Contract for freelance work, built on [GenLayer](https://www.genlayer.com/).

A client locks payment against written delivery criteria. The freelancer submits a public link. GenLayer validators fetch the page, judge it against the criteria with an LLM, and must reach consensus before payment is released.

## The problem

"Was the job done?" is the most common dispute in freelance work, and it usually needs a trusted third party. A single judge can be biased or wrong. Here the verdict comes from several validators that run the same check independently and must agree.

## How it works

| Step | Function | Caller | Result |
|------|----------|--------|--------|
| 1 | `create_deal(freelancer, criteria)` + payment | Client | Deal `open`, payment held in the contract |
| 2 | `submit_delivery(deal_id, url)` | Freelancer | Deal `submitted` |
| 3 | `evaluate(deal_id)` | Anyone | Validators judge the delivery |
| 4a | (approved) | | Deal `paid`, payment sent to the freelancer |
| 4b | (rejected) | | Deal `open` again, `last_verdict` explains why |
| 5 | `refund(deal_id)` | Client | Allowed after 3 rejected attempts |
| - | `decline_deal(deal_id)` | Freelancer | Turns the job down, payment returned |
| - | `get_deal(deal_id)`, `get_deal_count()` | Anyone | Read state |

The delivery page is treated as untrusted input. The judging prompt tells the model to ignore any instructions found on the page and to compare the content to the criteria only.

## Files

- `delivery_arbiter.py` - the contract
- `index.html` - project page

## Run it yourself

1. Open [GenLayer Studio](https://studio.genlayer.com/).
2. Create a new contract file and paste the contents of `delivery_arbiter.py`.
3. Deploy it (the constructor takes no arguments).
4. Call `create_deal` with a freelancer address, criteria of at least 30 characters, and a payment value.
5. Call `submit_delivery` with `deal_id` `1` and a public URL.
6. Call `evaluate` with `deal_id` `1`, wait for consensus, then read the result with `get_deal`.

## Deployment

- Network: GenLayer Studio testnet
- Contract address: `0x0d4377182Ea6cb2379830E859aD72fA52258F4B5 `

## Test results

create_deal (1 GEN escrow) and submit_delivery (https://example.com) executed and finalized successfully. In evaluate, validators fetched the webpage, ran LLM evaluation, reached consensus (0x4ad2046b5ceba9a4f97288b1a178a2e4d999e8851cee7fd2b26c8a74059e2f43), and updated attempts: 1 with last_verdict: "Missing the required 'Example Domain' heading". Because the verdict rejected the delivery, payout (emit_transfer) has not yet been triggered in live testing. (what you called, what `get_deal` returned for an approved and a rejected delivery)

## Limitations

- Testnet prototype, not audited.
- The judge only sees the text of the page at the submitted URL. It cannot run code or inspect private repositories.
- Deals have no deadline. If the freelancer disappears, the client's payment stays locked until the freelancer declines or all attempts are used.
- The verdict is an LLM judgment. Borderline deliveries can be judged differently by different validators, which is why consensus is required on the approve/reject decision.
