## Before asking for support, make sure you try these things first
* Make sure you have updated to the latest version. 
* ["Have you tried turning it off and on again?"](https://www.youtube.com/watch?v=nn2FB1P_Mn8)
* Analyzing your logs, you just might find the solution yourself!
* **Search** the [Wiki](https://github.com/Boerderij/Varken/wiki), [FAQs](https://github.com/Boerderij/Varken/wiki/Frequently-Asked-Questions) and [Installation guides](https://github.com/Boerderij/Varken/wiki/Installation).
* If you have questions, feel free to ask them on [Discord](https://discord.gg/VjZ6qSM). Please include a link to your logs. See [How can I share my logs?](#how-can-i-share-my-logs) for more details.
    * [Quick access to discord support](http://cyborg.decreator.dev/channels/518970285773422592/530424560504537105/). No app or account needed!

## How can I share my logs?

1. Logs can be found in your data folder or via the console. The default log location is" typically `/opt/Varken/data/logs/varken.log`.
1. Open the log file and **upload the text** by going to our [Log Bin](https://bin.cajun.pro).
1. **Share the link** with support on [Discord](https://discord.gg/VjZ6qSM) by copying the URL of the page.

If Varken is unable to start, then the `varken.log` file is located in the `data/logs` folder in the main Varken installation folder or by pulling the logs from the console.

### Notes: 
* Upload the **entire** log file. Only uploading what you think is important just makes the process of figuring out what is wrong take longer.
* Not seeing any errors is just as useful as seeing errors. It could indicate that something _isn't_ happening, that should be happening.
* Do not clear your logs unless asked to.

## What is in my logs?

### Varken Logs

_Filename: `varken.log`_

Varken already sanitizes tokens, urls, and API keys from this log, leaving the following potentially sensitive information in there:
* Tautulli Module - Coordinates (Debug Mode Only)
    * GeoIP2 Lite DB is purposefully inaccurate so there should be no concern of exact locations. 
* Tautulli Module - Location of a stream (Debug Mode Only)
    * GeoIP2 Lite DB is purposefully inaccurate so there should be no concern of exact locations. 
* Tautulli Module - Usernames (Debug Mode Only)
    * Especially if your users leave them as email addresses

If you want to keep this private feel free to replace the usernames before uploading the logs as long as you do so consistently! For example replacing `alice` with `user1` and `bob` with `user2` is fine, but don't replace one instance of `alice` with `user1`, and another with `user2` or replacing both `alice` and `bob` with `user`.
