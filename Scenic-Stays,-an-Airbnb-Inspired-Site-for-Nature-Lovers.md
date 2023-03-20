# DataBase Schema and API Docs:
On the main ReadMe for this project, the whole API document and db schema can be seen. Below is the URL for the GitHub repo:
https://github.com/alex-rafael-13/API-project.git  

# Redux State Pseudocode:
Below is an image of the redux state chart that was used for this project:

<img width="444" alt="Screenshot 2023-03-20 at 9 39 57 AM" src="https://user-images.githubusercontent.com/108106312/226408801-01a53403-692b-4a32-868f-c4b3eed8fd81.png">

# Feature Highlights:
Here are a few features from this project:
### Landing Page:
* On the Home page, you are greeted with a Nav bar on top of the page that is accessible no matter where you are in the site
* On the Nav Bar, there is a profile button present. When clicked it will ask If you want to sign in or create a new user. If you want quick access to user privileges, click login and there click the demo user button, this will sign you in as our demo user!(AKA Iron Man)
* On the Nav bar and once signed in, an option to create a new spot will show up right next to the profile button, click on it and it takes you to the create spot page!  
* On the Home page, spot cards are displayed with their preview image, name, star rating, and price.
* Click on one of the cards and it leads to a new url for that spot 

### Spot Create, Update, and Delete Spots
* On the Nav bar and once signed in, an option to create a new spot will show up right next to the profile button, click on it and it takes you to the create spot page!
* Once on that page, there are a certain number of specs you need to pass for the form to be successfully submitted and your new spot to successfully be created
* Once successfully created, the site will take you to the spot page url to preview your newly created page
* Once signed in as an user, in the profile dropdown menu there will be a new option 'Manage Spots', click on this option to take you to your page of all your spots
* On the Manage Spots page, your spots are listed in the same format that the home page spots are listed, except there will be two new buttons at the bottom of the spot card, 'update' and 'delete'
* If update is clicked, the site will take to a form page similar to the create a spot form, but this time it will be preloaded with the spot's already inputed info
* To successfully submit an update, you must pass the specs written in red. Once successful, the site will take you to newly updated spots page
* Back in your Manage Spots page, there is a delete button that allows you to delete your spot. Once clicked, it will open a modal asking you to double check if you really want to delete the spot. If you click no, the spot will remain and you will be redirected back to your manage spots page. If you click yes, your spot will be deleted and you won't be able to see it on your Manage spots page or the home page anymore    



