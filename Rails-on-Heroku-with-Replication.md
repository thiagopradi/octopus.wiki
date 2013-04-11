## Configuration

First, install the gem as usual (see 'Install' section in [the README](https://github.com/tchandy/octopus#readme)).

If you have one or more read-only followers on a Heroku deployment, to have each follower configured correctly as slaves for Octopus, place the following dynamic configuration in `config/shards.yml`:

```
<%
require 'cgi'
require 'uri'

def attribute(name, value, force_string = false)
  if value
    value_string =
      if force_string
        '"' + value + '"'
      else
        value
      end
    "#{name}: #{value_string}"
  else
    ""
  end
end

configs = case Rails.env
when 'development', 'test'
  # use dev and test DB as feaux 'slave'
  [YAML::load_file(File.open("config/database.yml"))[Rails.env]]
else
  # staging, production, etc with Heroku config vars for slave DBs
  master_url = ENV['DATABASE_URL']
  slave_keys = ENV.keys.select{|k| k =~ /HEROKU_POSTGRESQL_.*_URL/}
  slave_keys.delete_if{ |k| ENV[k] == master_url }

  slave_keys.map do |env_key|
    config = {}
    begin
      uri = URI.parse(ENV["#{env_key}"])
    rescue URI::InvalidURIError
      raise "Invalid DATABASE_URL"
    end

    raise "No RACK_ENV or RAILS_ENV found" unless ENV["RAILS_ENV"] || ENV["RACK_ENV"]

    config['adapter'] = uri.scheme
    config['adapter'] = "postgresql" if config['adapter'] == "postgres"

    config['database'] = (uri.path || "").split("/")[1]

    config['username'] = uri.user
    config['password'] = uri.password

    config['host'] = uri.host
    config['port'] = uri.port

    # config['params'] = CGI.parse(uri.query || "")
    config
  end
end
%>
octopus:
  replicated: true
  fully_replicated: true
  <% if configs.present? %>
  environments:
    <%= "- #{ENV["RAILS_ENV"] || ENV["RACK_ENV"] || Rails.env}" %>
  <%= ENV["RAILS_ENV"] || ENV["RACK_ENV"] || Rails.env %>:
    <% configs.each_with_index do |c, i| %>
    <%= "slave_#{i + 1}" %>:
      <%= attribute "adapter",  c['adapter'] %>
      <%= attribute "database", c['database'] %>
      <%= attribute "username", c['username'] %>
      <%= attribute "password", c['password'], true %>
      <%= attribute "host",     c['host'] %>
      <%= attribute "port",     c['port'] %>

    <% end %>
  <% end %>
```

This  configuration uses the environmental variables that Heroku sets up when you create your heroku-postgresql add-on databases to automatically set up any slaves that are present. This assumes that you desire all non-primary databases to be used as read-only slaves, and are thus set up for full replication (e.g. follow the primary database closely).

The primary database will be configured as usual by the configuration Heroku injects into database.yml.

## Logging

As of 48ab4804c882e2dd1ac549a1113093d26264e1aa, Octopus integrates with Rails logging and will prepend the SQL log line with the shard/slave queried:

Master: 
```
Person Load (0.2ms)  SELECT "people".* FROM "people"
```

Slave(s):
```
[Shard: slave_1]  Person Load (0.3ms)  SELECT "people".* FROM "people" 
```
```
[Shard: slave_2]  Person Load (0.2ms)  SELECT "people".* FROM "people" 
```

There was a bug with this logging customization for the recommended Rails configuration format (used above), this was fixed as of issue/pull #166.

## Initializer

Add the following to `config/initializers/octopus.rb` for convenient logging of the slaves configured:

```
if Octopus.enabled?
  count = Octopus.config[Rails.env].keys.count
  Rails.logger.info "=> #{count} #{'database'.pluralize(count)} configured as read-only #{'slave'.pluralize(count)} with Octopus"
end
```