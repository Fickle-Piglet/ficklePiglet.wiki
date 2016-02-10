We have included the data aggregator algorithm files in our application. To fill out database with the podcast data, we used two main APIs; The **iTunes API** is used to get popular podcasts data based on keywords, and the **rss2json API** to translate rss data to a digestable json format. 

To enter new data into the database, enter your choice of keywords into podcasts.txt file under targetFile. Each keywords should be seperated by a new line and spaces should all be replace with the "+" character.

To run the queries, uncomment lines 23-25 server.js, and run the file. 

```_**WARNING**: This operation make take up to a few hours to a few day to complete due to API rate limit limitations. After the podcast list is compiled after reading through the keywords, it will take up to three minutes per each show to be processed._ ```