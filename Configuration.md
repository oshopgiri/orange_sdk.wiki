Following are the configurations required before using the gem:

```ruby
Orange.configure do |config|
    # authorization token from the Orange App's Details section
    config.authorization_token = ''

    # merchant key received after activating the Orange Money WebPay Dev service
    # only required if using Orange Money WebPay Dev
    config.merchant_key = ''
end
```
