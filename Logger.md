Octopus have a default logger, that it's useful to see to what shard the query was sent. To enable it, add the following lines to your environment.rb:

<pre>
ActiveRecord::Base.logger = Octopus::Logger.new(config.log_path)
</pre>