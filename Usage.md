#### To request for an access token, use:
```ruby
Orange::Auth.get_token
```

#### To send an SMS, use:
```ruby
Orange::SMS.dispatch(
	 sender_contact: '+22737373737', 
	 recipient_contact: '+22737373737', 
	 message: 'Test SMS'
)
```
`Orange::SMS.dispatch` accepts the following parameters:
* `sender_name`: Name of the sender to be displayed. Defaults to `sender_contact`
* `sender_contact`: Contact number of the sender. Should include the country code
* `recipient_contact`: Contact number of the recipient. Should include the country code
* `message`: Message to be sent


#### To initiate a transaction for Orange Money, use:
```ruby
order_id = order123

transaction_details = Orange::Money.initialize_transaction(
	order_id: order_id,
	amount: 2000,
	currency: 'OUV',
	return_url: "https://www.myecommerce.com/orders/#{order_id}?payment_success=success",
	cancel_url: "https://www.myecommerce.com/orders/#{order_id}?payment_success=cancel",
	notify_url: "https://www.myecommerce.com/orders/#{order_id}",
	lang: 'en',
	merchant_name: 'My ECommerce'
)
```
`Orange::Money.initialize_transaction` accepts the following parameters:
* `order_id`: Unique Order ID from the system
* `amount`: Numeric payment amount
* `currency`: Currency for the `amount`
* `return_url`: URL for when the transaction is successful
* `cancel_url`: URL for when the transaction fails
* `notify_url`: URL to notify for any change in the transaction
* `lang`: ISO 639-1 language code. Will affect the language of the Orange Money payment page
* `merchant_name`: Name of the merchant used to register with Orange Money

The method will return an instance of [Orange::Money::TransactionDetail](https://github.com/oshopgiri/orange_sdk/blob/master/lib/orange/money/transaction_detail.rb). To get the payment URL, call:

```ruby
transaction_details.payment_url
```
