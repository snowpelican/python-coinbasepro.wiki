# Getting Started

```python
from cbp_client import AuthAPI

creds = json.loads(Path('path/to/credentials.json').read_text())

api = AuthAPI(**creds)
```

## Note
The authenticated api inherits all functionality available in the public api.

```python
api.price('btc-usd')
api.products(fully_tradeable=True)
api.historical_data(start='2021-01-01', product_id='BTC-USD')
```

## Specific Authenticated Methods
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

## Orders

#### All Orders
```python
api.orders()
```

#### Open Orders
```python
api.orders(status='open')
```

#### Settled Orders
When all fills have settled and any holds are cleared; Most common for historical order info
```python
api.orders(settled=True)
```

## Account History
```python
btc_acct = api.accounts(currency='BTC')
```

```python
api.account_history(start='2021-01-01', account_id=btc_acct.id)
# default end to now
```
returns response as is with details nesting for now.. until I want to figure out a cleaner way to handle response
