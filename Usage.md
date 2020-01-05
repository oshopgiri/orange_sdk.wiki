To request for an access token, use:
```ruby
Orange::Auth.get_token
```

To send an SMS, use:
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
