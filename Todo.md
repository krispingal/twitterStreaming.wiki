There is lots of work I have planned, some may be unfeasible or abstract, but not implemented yet since my idea is to get a basic working model out first & then work on the optimizing or adding more features to it.

Some of the plans include:
Performance
-----------
* Explore more on buffered channels
* Look into concurrent logging, maybe refer to [this][con_log]
* Change the architecture to incorporate more concurrency: eg. add a separate goroutine to handle writing to file

Features
--------
* Change output format from csv to json which will be flat. This has multiple benefits
   1. Removes ambiguity of ',' and newlines in tweet text. (commas maybe eliminated in the beginning when outputting to file, but this will add overhead of parsing through text and replacing it there, which may affect performance ?)
   2. Increases readability
* Add more informative logging(maybe [logrus][logrus_url] )
* Take action when receiving signals from external system. Maybe something like increased logging on receiving signal or proper shutdown of system.
* Mail/Alert on receiving error.   
* Get performance stats of system for a burst, on request, something like aop

Security
--------
* Encrypt the twitter api keys


[logrus_url]: https://github.com/Sirupsen/logrus
[con_log]: http://openmymind.net/Concurrent-Friendly-Logging-With-Go/