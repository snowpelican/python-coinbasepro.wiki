# Getting Started

```python
from cbp_client import AuthAPI

creds = json.loads(Path('path/to/credentials.json').read_text())

api = AuthAPI(**creds)
```

## Specific Authenticated Methods
The authenticated api inherits all functionality available in the public api.

```python
api.price('btc-usd')
api.products(fully_tradeable=True)
api.historical_data(start='2021-01-01', product_id='BTC-USD')
```

#### Authenticated methods
These methods will fail if you try to call them from the public api.

```python
# Get balance of specific coin wallet
api.balance('btc')

# Basic market buy and sell
api.market_buy(funds='75', product_id='BTC-USD')
api.market_sell(size='0.01', product_id='BTC-USD')

# Deposit
my_bank=api.payment_methods['payment_method_name']
api.deposit(amount='350', currency='USD', payment_method_id=my_bank.id)
# /deposits/payment-method
# This endpoint requires the "transfer" permission. API key must belong to default profile.
```