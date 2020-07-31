Coronavirus Tracking Application: Web Project 2

Team Members:
Pranay Krishna Rachamadugu (Class ID-31)
Sowmya Reddy Katukuri(Class ID-20)

**Motivation:**
With the rise in the number of Covid-19 cases everyday, it is necessary to track the number of cases of Covid-19. Our application is an own personal app to track the rise in Covid-19 cases.

**Significance:**
The data is generated from an open source API which refreshes every 10 minutes. So we can closely monitor the rise in cases or the number of recovered cases or any such data the user wishes to know. 

**Objectives:**
•	To implement an android application which monitors the Coronavirus cases either globally or by country which the user selects.
•	Implement login and registration components using Firebase.
•	To implement text-to-speech when app opens and for the statistics.

**Features:**
•	Firebase for user authentication.
•	disease.sh open source API for user data.
•	Text-to-speech conversion.

Workflow:
First the registration and the login part is created.
![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/1.png)

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/2.png)

The google-services.json file is created from the Firebase which is added to the project for connection.

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/3.png)

We need to add a few dependencies in the gradle files for successful connection:
classpath "com.android.tools.build:gradle:4.0.1"
classpath 'com.google.gms:google-services:4.3.3'

implementation 'com.google.firebase:firebase-core:17.4.4'
implementation 'com.google.firebase:firebase-auth:19.3.2'

Now Whenever the user clicks on Sign-up, the details are saved in Firebase as follows:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/4.png)

The Login page is implemented as follows:
![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/5.png)

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/6.png)

On successful Signup or Login, the user is redirected to a Home page which has two buttons. One for redirecting to the CovidActivity home page and other for the Logout.

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/7.png)

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/8.png)

Now we start with the CovidActivity:
First we declare a few variables and connect them to the xml of that activity:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/9.png)

We fetch the data from the https://corona.lmao.ninja/ url which sends response in Json:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/10.png)

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/11.png)

We used Volley which is a HTTP library that makes working with the android apps easier. All our requests are added to a RequestQueue which takes care of the requests one by one.

implementation 'com.android.volley:volley:1.1.1'

RequestQueue requestQueue = Volley.newRequestQueue(this);
requestQueue.add(request);

Now for designing this page we used a lot of components:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/12.png)

Arc Loader is used which gives the loading effect whenever the data is being fetched.

implementation 'com.leo.simplearcloader:simplearcloader:1.0.+'

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/13.png)

The visibility of the loader is set to gone once the content has been loaded.

Piechart has also been implemented for visual representation.

implementation 'com.github.blackfizz:eazegraph:1.2.5l@aar'
implementation 'com.nineoldandroids:library:2.4.0'

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/14.png)

Now on clicking the ‘Track by country’ button we are redirected to a page which loads all the affected countries and displays them in a list along with the country flag which is also extracted from the API:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/15.png)

We used a custom adapter which populates the list and modifies the listen when a search element is given:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/16.png)

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/17.png)

A CountryModel java class is used which has the declarations and getter setter methods for each country data along with the flag.

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/18.png)

Glide library is used which autofills the flag into the imageView for the list:

implementation 'com.github.bumptech.glide:glide:4.11.0'
annotationProcessor 'com.github.bumptech.glide:compiler:4.11.0'

Now on clicking any country from the affected country list, we are redirected to a new page which displays all the desired data about that country.

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/19.png)

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/20.png)

**Output:**
Registration:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/21.png)

Login:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/22.png)

Home page:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/23.png)

Covid Global details along with piechart representation:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/24.png)

Track by country:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/25.png)

Virus data by country:

![](https://github.com/pranaykrishna1/Covid-App-WebProject2/blob/master/Documentation/26.png)

**Issues:**
•Difficulty in designing the Covid Activity and working with the custom adapter for populating the list.

**References:**
https://corona.lmao.ninja/
https://github.com/generic-leo/SimpleArcLoader
https://developer.android.com/training/volley
https://github.com/blackfizz/EazeGraph

Conclusion:
Implemented an Android Application which monitors Covid-19 cases globally and country wise which user wish to track. Implemented login and registration components using Firebase database to store the user details. Implemented text to speech when application loads.


































