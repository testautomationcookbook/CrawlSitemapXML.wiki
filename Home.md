Welcome to the CrawlSitemapXML wiki!

This Jmeter script will help you to hit all urls of sitemap.xml

### What this script does:
Once you run the script it will first hit _sitemap.xml_ url of the site.
From response, the script will store all the urls in a variable.
After that, it will hit all the urls one by one.
All the urls will get hit once only.

The output of the Jmeter script will store in _**SimpleDataWriter.csv**_
(The file can be found in the folder where the script is executed. Generally,it will in the _bin_ folder of the _Jmeter_)

If you want to increase the hits to the urls then open the script in the Jmeter and Go to Thread Group item.
Enter according data to _Thread properties_.

For more info please refer my blog: [https://testautomationcookbook.wordpress.com/2019/10/11/how-to-hit-all-urls-of-sitemap-xml-in-jmeter/](https://testautomationcookbook.wordpress.com/2019/10/11/how-to-hit-all-urls-of-sitemap-xml-in-jmeter/)