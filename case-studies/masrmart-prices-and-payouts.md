# MasrMart: keeping checkout prices and seller payouts consistent

I built [MasrMart](https://masrmart.com/) for Egyptian sellers with their own storefronts. Two backend decisions mattered for the money flow: which price applies after a buyer places an order, and which balance a seller can draw from when two payout requests arrive together.

## Record the price the buyer agreed to

The catalog price is what the next shopper sees. An order needs its own record of the price agreed at checkout. In a fictional example, a buyer orders two items at **EGP 450 each**. The seller later changes the listing to EGP 520. The original line still records EGP 450 per unit and EGP 900 for the two items, before other charges. A new order uses the new catalog price.

That snapshot lets order history explain what happened without assuming the current listing still matches the purchase.

## Check the balance and record the payout together

Imagine a store with **EGP 1,200** available for payout. Two distinct requests, for EGP 800 and EGP 700, arrive together. If both read the same balance before either records its request, each looks affordable in isolation.

MasrMart uses a PostgreSQL advisory lock scoped to the store to coordinate the payout transaction. The transaction checks for a replay, reads the available balance, and records the request only if there is enough remaining. If the EGP 800 request is processed first in this example, the next one sees EGP 400, not the earlier EGP 1,200. It cannot record an EGP 700 payout against that balance.

A lock scoped to the store lets unrelated stores proceed independently. It is also a convention: code that changes the same balance must participate in the same coordination scheme. This protects the local decision; it does not, by itself, prove that a bank transfer succeeded.

The amounts and requests above are fictional. They illustrate the design without using real buyer or seller records.

[Portfolio overview](https://ibrahimhafez1.github.io/#masrmart) · [MasrMart storefront platform](https://masrmart.com/)
