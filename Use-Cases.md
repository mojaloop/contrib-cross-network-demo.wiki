> Please capture use cases for cross-network, cross-currency and/or multi-account transactions that are not yet fully supported by Mojaloop today. The DA will work through these to prioritise and filter them to establish an "in-scope" list for the workshop on 29/30 October

### Use Case: Cross Currency, Single Network, Fixed Receive Amount

 - Alice wishes to send money to Bob.
 - Alice is sending XOF
 - Bob receives EUR
 - Alice wants to specify a fixed amount of EUR that Bob will receive

Notes: 
 - Alice knows she wants to send Bob EUR 10 but Alice's FSP needs to discover if Bob can accept EUR

### Use Case: Cross Currency, Single Network, Fixed Send Amount

 - Alice wishes to send money to Bob.
 - Alice is sending XOF
 - Bob receives EUR
 - Alice wants to specify a fixed amount of XOF that she will send

### Use Case: Cross Network, Single Currency
- Alice wishes to send money to Clive
- Alice lives in Indonesia, and Clive lives in Japan
- Alice has an account with FSPA in switch I, while Clive has an account with FSPC in switch J
- For simplicity's sake, this transaction occurs in USD

Notes:
- FSPA needs a way to discover Clive with FSPC in Switch J
- The 2 switches (and FSPs?) need to resolve acceptable currencies between them

### Single Network, Multi-Account
- Alice holds 2 accounts with the same DFSP: Account L and Account M
- Alice uses a single ID to accept payments: `MSISDN/255111222333`
- Alice wishes to make sure all payments to `MSISDN/255111222333` are sent to Account M, and not sent to Account L

### Cross-Network, Cross-Currency, Request to Pay (merchant payment)
- Alice is vising Japan from her home in Indonesia
- She gets thirsty and visits a vending machine to get a drink
- She selects a drink, and now needs to pay 100 JPY to the vending machine
- She holds an account with a DFSP in Indonesia, while the vending machine has an account with a DFSP in Japan
- She scans the QR code presented to her, and initiates a payment in IDR

### Single Network, Multi-Account and Currency
>disregard if this is too far out of scope
- Alice has a bank account with DFSP1, which allows her to bank in USD and AUD
- She has one payment identifier `IBAN/00001111` which she gives to her employer
- Alice's salary is paid in USD from her employer
- Alice sends money to her friends in Australia in AUD

Note:
- The decision here is: Can one account hold more than 1 currency? Or can 1 account hold only 1 currency? Optionally, this could be a scheme/DFSP specific rule (this decision might already be made, and I'm just ignorant to it)

### Cross Network, Multi-Currency Receiving
- The reason for dual (or multi) currencies in poor countries are often due to high inflation rates or for historic reasons. 
- One example is Liberia where US dollars are used alongside the Liberian dollar. An account holder in Liberia often has two accounts, one in USD and one in LRD. 
- If the account holder would like someone in for example Ivory Coast to receive a specific amount XOF, there needs to be a way for the account holder in Liberia to say which of the currencies that the amount should be converted from (USD or LRD) as the account holder has an account for both.


### Multi-Network, Multi-FX transaction
- Alice has AUD, while Clive has CAD, and they are connected to Switch A and B respectively
- On their respective switches, there is no fx pair for AUD and CAD, so they will have to convert to an intermediary currency (e.g. USD) first.
i.e.:
```
AUD ─────> USD ─────> CAD
 └─SwitchA─┘ └─SwitchB─┘
```
- In SwitchA, there are 2x FX providers that can convert AUD to USD: Fᵃᵘ¹ and Fᵃᵘ²
- In SwitchB, there are 2x FX providers that can convert USD to CAD: Fᵘᶜ¹ and Fᵘᶜ²
- This means that there are 2*2 = 4 possible routes between Alice and Clive after completing 2x currency conversions
- The switche(s) must find the most suitable path and quote for Alice to send funds to Clive

### Use Case: Cross Currency, Cross Network, Bulk Payments

 - A company MojaBux wants to run payroll with employees in different currency markets with Mojaloop Switches.
 - MojaBux wants to send payments in USD
 - Employees over the globe (connected Mojaloop based Hubs) receive in EUR, CAD, AUD, GBP, USD
 - MojaBux specifies the amount thats to be sent (SEND Amount)

### Use Case: Cross Currency, Cross Network, Fixed Receive Amount

- Alice wishes to send money to Clive
- Alice lives in Uganda, and Clive lives in Rwanda
- Alice has an account with FSPA in switch I, while Clive has an account with FSPB in switch J
- Alice is sending UGX 
- Clive receives RWF
- Alice wants to specify a fixed amount of RWF that Clive will receive, and get quote for transaction including FX rate plus any other charges set between the FSP's and/or FX transaction
