# Without Stockpiles

First, for simplicity, let us review the sequence of events and transactions in a labor-time economy without considering any inventories along the way to store goods locally.

- A person needs a product _p_, so that person buys a unit of _p_ from a distributor.
- The distributor has a _plan_ to sell a batch ("order size") of units of _p_.
  - This plan has a (fake) order attached to it in order to identify the product (_p_) and the quantity (one batch, i.e., "order size"). In effect, the distributor orders the _distribution_ of _p_ and hands the order _to itself_ to be filled.
  - The plan also includes a _budget_, including
    - The estimated cost of machinery, which is 0 (to simplify matters for now).
    - The estimated cost of input (upstream) products, which, here, is the price per unit of _p_ times the size of the batch (its "order size").
    - The estimated labor involved in stocking the shelves, etc.
    - The _debt to society_ incurred by these expenditures. These expenditures bring with them a promise to distribute the goods to customers. The debt takes the form of the additive inverse (the negative) of the sum of the costs in the budget, which, in this case, is simply the cost of labor to distribute the products. (This is the entry called _prd_.)
- The distributor has to get that batch of products _p_, so it sends an _order_ (a real one!) to a producer for "order size" of _p_. Let's call this producer _A_
- The producer _A_ receives the order and attaches it to a plan to fill the order.  The plan has a budget to account for making the batch of _p:_
  - Estimated machinery depreciation costs.
  - Estimated input product ("raw materials") costs.
  - Estimated work ("living labor") costs.
  - A debt to society — the promise to deliver the planned goods requested in the order — a negative number whose magnitude equals the sum of all of the costs.
- The producer _A_ executes the plan to make "order size" of product _p_. To start, it gets all the upstream input products (materials) it needs — from other producers. For each such input product, it sends an order to a producer of that input product.  (It also orders machines, but it does that when the machines wear out, not whenever it starts a new production plan.)
  - Each upstream producer goes through the same process — it accepts the order, writes up a plan that contains a budget, and then executes the plan to make and deliver the product.
- The workers of producer _A_, now that they have all they need, set about making the batch of product _p_.
- When _A_ is finished making the batch of _p_, it delivers the batch to the distributor who had ordered it.
- In return, the distributor pays the cost out of its input products (materials) budget belonging to the plan to distribute _p_.
- The producer _A_ uses that payment to reduce the magnitude of the _debt_ entry in the budget of its plan to make an order of product _p_. If all goes well, that cancels the debt, showing that _A_ has put the work into making a batch of _p_ and delivered on its promise to ship the order to the party that needed it — here, the producer.
- Whenever a customer buys a unit if _p_ from the distributor, the customer's payment reduces the distributor's debt. When enough customers buy units of _p_, that debt will become 0, and the plan to distribute _p_ will also be comple