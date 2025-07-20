BedrockClans supports various economy plugins by default, including EconomyAPI and BedrockEconomy, but even if the plugin you want to use isn't explicitly supported (maybe even because it's a custom one), you can still easily integrate it with BedrockClans using a special "wrapper plugin". For this to work, the wrapper simply needs to export the following _asynchronous_ functions, which can then make use of the API of your economy provider for actually implementing the transactions:
```php
public function addMoneyAsync(string $player, int $amount, callable $onSuccess, callable $onFailure): void
public function removeMoneyAsync(string $player, int $amount, callable $onSuccess, callable $onFailure): void
```
Note that the `$player` parameter must be a string (the players' name in *lowercase*), not a `Player` instance.

BedrockClans only supports integer money values, so `$amount` must be typed as an integer. Of course, you can then internally cast it to a float if your economy provider requires this.

The parameters `$onSuccess` and `$onFailure` are callbacks (i.e. `callable`s in PHP); they shall be invoked when the transaction has been completed successfully or if it failed, respectively. Both take no arguments and return nothing. These callbacks _can_ be invoked asynchronously (that is, sometime later after returning from the method they have been passed to, e.g. `addMoneyAsync`), which is very useful (or even necessary) if your economy provider (only) exports an asynchronous API. If your economy plugin is synchronous anyway, this doesn't really matter, and you can just invoke the callbacks directly. Note that you *have* to invoke the correct callbacks in either case.

You can find an example wrapper plugin for BedrockEconomy [here](https://github.com/Wertzui123/BEBCWrapperExample); note that *you don't need this plugin* to use BedrockEconomy with BedrockClans as support for it is already built-in - the wrapper example is purely for educational purposes.

Last but not least, you have to actually tell BedrockClans to use your wrapper plugin for economy transactions in the `config.yml` by simply changing the `economy_plugin` field to the name of your wrapper plugin.

You should now be able to use BedrockClans with any economy provider, async or not. If you have any questions or suggestions regarding this wiki entry, just reach out to me!