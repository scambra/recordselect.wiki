## Preparing

Make sure you are including jQuery or Prototype.

## Install

Add 'recordselect' to the Gemfile.

[Download from GitHub](http://github.com/cainlevy/recordselect/zipball/master) and unzip into vendor/plugins.
Then add the CSS and JavaScript to the application.js and application.css with `require record_select` (if you are using ActiveScaffold, the bridge will add them with `require active_scaffold`)

Enable and configure it on a controller.

```ruby
class UsersController < ApplicationController
  record_select :per_page => 5, :search_on => 'username'
end
```

1. Add the following to your routes.rb:
```ruby
resources :model_id do
  record_select_routes
end
```
2. Now go ahead and use it somewhere.