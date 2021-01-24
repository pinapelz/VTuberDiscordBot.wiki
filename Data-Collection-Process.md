# Data Collection Process
The bot scrapes data from the [offical hololive schedule website](https://schedule.hololive.tv/simple). The data is scraped using Python 3.6 and then sent to a text file where it is read by the Java program. The Python code is directly adapted from [holo-schedule-cli](https://github.com/TeepaBlue/holo-schedule-CLI)

Subscriber counts in a full !hlranking are also scraped from a third party website [Holotools](https://trackholo.live/en/) (with the exception of YAGOO). Subscriber counts from indexing using the !hl command are obtained via the offical YouTube API. This is done in order to not exceed the query quota. 

Music commands are made using [lavaplayer](https://github.com/sedmelluq/lavaplayer) all search results are obtained using offical Youtube API
