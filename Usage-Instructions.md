This guide provides detailed steps on how to use the LeafLink platform, including the website, the desktop database management app, and the domain-specific language, LeafDSL.

## Accessing the LeafLink Website

### Signing Up and Logging In
1. **Visit the website**: Open your web browser and go to [LeafLink](http://172.211.85.100:5173/).
2. **Create an account**: Click on the 'Sign Up' button and follow the prompts to register. You will need to provide some basic information such as your name, email address, and a password.
3. **Log in**: If you already have an account, click on 'Log In' and enter your credentials to access the platform.

  ![Log In/Sign Up GIF](https://i.imgur.com/tVroUek.gif)


### Participating in Events
1. **Browse events**: Use the 'Events' tab to see a list of upcoming environmental activities.
2. **Event details and media**: Click on an event to view more information and see the media of said event.

  ![Event Details GIF](https://i.imgur.com/s3nXzFI.gif)

### Monitoring Environmental Data
1. **Check air quality**: Navigate to the 'Air Quality' section to view real-time data on air pollution and pollen levels.
2. **Understand data visualization**: Graphs and other visual tools will help you interpret changes in environmental conditions over time.

  ![Environmental Data](https://i.imgur.com/V4ObqYt.gif)


## Using the Desktop Database Management App

The Desktop Database Management App is an essential component of the LeafLink platform, designed to give administrators and authorized users the ability to interact directly with the database. This app provides a comprehensive view of all database models, facilitates the editing of data, and supports the scraping and generation of data reports.

### Features of the Database Management App

#### View Database Models
- **Overview**: This feature allows users to view all the models stored in the database, providing a complete picture of the data in the database.

  ![View Database Models GIF](https://i.imgur.com/0eVjmyl.gif)

#### Editable Data Interface
- **Data Modification**: Users can edit information directly within the app, updating entries, and modifying data as required. This feature ensures that data management is flexible and accessible.

  ![Editable Data Interface GIF](https://i.imgur.com/3X3xZYC.gif)

#### Data Scraping
- **Scraping Functionality**: The app includes tools to scrape data from predefined sources, importing it into the database without the need for manual entry. This automation saves time and enhances data accuracy.

  ![Data Scraping GIF](https://i.imgur.com/0xZ0ZYO.gif)

#### Generating Data
- **Data Creation**: Go to the tab Generator and input the wanted number of faked data. Choose what type of data you want to generate. Click generate and it will write out the wanted amount of data similar to real values. You can add it to the database and it will be added with a flag which represents the faked data, and you can later filter by it.

  ![Generating Reports GIF](https://i.imgur.com/KXKes6p.gif)

This app not only streamlines database management but also ensures that users can easily maintain and utilize their data effectively, supporting the overall functionality of the LeafLink platform.

#### LeafDSL

**1.** In the LeafDSL folder there is a test.txt file in which you can put in your code that is in the LeafDSL grammar.
**2.** The input is being processed by running the program from the environment by running the Main.kt file.
**3.** The result (which is the input, that has been processed into GeoJSON format) is printed into the console.
**4.** To be able to check for nearby parks based on your location, input this into the test.txt file:
 “marker "u" = (x, y)
 foreach "x" near "u" {
 find "x" 
 } “ where x and y in the brackets are your longitude and latitude.


