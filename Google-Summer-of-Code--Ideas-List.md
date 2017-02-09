* Develop a mobile app (iOS and/or Android)
  * Even though the web application works in browsers of mobile devices it does not support all functionalities and mobile browsers 

* End2End encryption for contact form
  * Journalistic platforms like Straßengezwitscher receive sensitive information. Of course the communication has to be encrypted. When somebody wants to send sensitive information, she can utilize our already-existing contact form. Currently messages are sent over HTTPS from the browser to the server. On the server side asymmetric public/private key encryption is added before the messages are sent out. HTTPS offers encryption, but end2end encryption, applying asymmetric public/private key encryption in the browser, is highly desirable

* Clustering algorithm and display improvement for map
  * Many objects on the map are close to each other or exactly on the same spot. These objects should be clustered on smaller zoom levels and displayed independently on larger zoom levels. Furthermore, a concept has to be developed to offer the user interaction with these objects independent of the zoom level 

* Make platform usable for other organizations
  * Currently the platform is relatively closely coupled to Straßengezwitscher. The idea is to remove this close coupling and make all aspects of the platform configurable to open up opportunities for other organizations

* Facebook like statistics
  * Right-wing and often xenophobic organizations organize themselves on Facebook. As our platform wants to document these movements it is interesting to monitor the amount of followers of these right-wing organizations. Therefore, we would like to retrieve the amount of followers on a daily basis and show statistics of these to our users. Furthermore, analytics could be run on this data

* Display improvement for map by better filtering
  * Instead of simple filtering by years, a scrollable timeline at the bottom of the page could help navigate through the time. Additionally, filtered entries could be displayed in tabular form.

* Cross-linking between elements
  * Main elements of the platform are currently events and facebook-sites. By and by, the platform will reach a huge amount of entries. While there is a deep link between the elements as regards content, only few linkings between e.g. events and facebook-sites are yet visualisable. 