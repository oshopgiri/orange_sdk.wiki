## Installation

Add this line to your application's Gemfile:

```ruby
gem 'orange_sdk'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install orange_sdk

## Configuration

Once the gem is successfully installed, run:

    $ rails g orange_sdk:install

This will add the configuration file `orange_sdk.rb` in your app's `config/initializers/` directory.

Add the Authorization token from the Orange App details section in the initializer file:



```ruby
Orange.configure do |config|
    config.authorization_token = 'ORANGE AUTHORIZATION TOKEN GOES HERE'
end
```