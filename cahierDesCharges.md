# Specifications
### Educational objectives

The educational objectives of the project are:
- discovering nighttime socializing venues in urban areas
	the application lets you discover new socializing spots and therefore new people to possibly broaden your circle of friends;
- getting to know the bars and establishments nearby better
	the application can suggest to users bars they did not know existed or that they have simply never been to;
- adopting responsible behavior during a night out
	we remind users that alcohol consumption must be moderate, and that when you drink you do not drive (using public transport is recommended)
- becoming familiar with the different types of bars
	the application can suggest a bar that may fall outside the user's habits, which leads to discovering dancing bars, shot bars, karaoke, board games, ...


#### References

-[Link to google maps](https://www.google.fr/maps) 

-[Link to alcoholics anonymous](https://alcooliques-anonymes.fr/)


### Description of the features

The features of the application are: 
- the random draw of a bar among the 10 closest bars
- displaying the bar's information (name, address, opening hours, ...)
- link redirecting to the bar's google maps page
- displaying the history of the last bars chosen by the roulette 
- the application can create a loop of bars for your next pub crawl
- sending a notification every 30 minutes to remind you to change bars (pub crawl)


### Application interface
- **Warning message**:  
  When the application is launched, a pop-up window informs the user that **alcohol abuse is dangerous for your health** and specifies that **the application's editor declines all responsibility for the actions of users**.
- **Navigation**:  
  A navigation bar located at the bottom of the screen provides access to the following sections:
  - **Home** (main page)
  - **History**
  - **Circuit creation (Pub crawl)**
  - **User profile**
- **Main page (Home)**:  
  This page contains an **interactive wheel**. When the user spins it, a bar is selected at random. A pop-up then appears, presenting the **information of the selected bar**: name, address, and photo. A button then lets you directly open the route to this bar in **Google Maps**.
- **History page**:  
  This section displays the last bars selected by the wheel, along with their **name** and **photo**.  
  A button lets the user **delete the history**.
- **User profile page**:  
  This page presents the user's **personal information**: last name, first name, username and email address. It also contains:
  - A button to **change the password**
  - A button to **change the username**
- **Pub crawl page**:  
  This interface lets the user **create a bar circuit** by specifying:
  - A start time
  - A start location
  - The **number of bars** to include in the circuit
- **Settings page**:  
  Accessible from the main page, this page lets you **enable or disable notifications**.



#### Player actions

The player's actions are as follows: 
- Click a button to spin the wheel 
- Click a button to reset the location 
- Click a button to create a circuit with bars around a given location
- Click a button to clear the history
- Can modify the notification settings
- Can modify the distance of the bars using a slider bar


### Scenarios

- During a pub crawl you want to change bars but without having to choose or search for the next bar. No problem, GetDrunk is here for that. 
- You have planned a pub crawl with your friends and they have designated you to set up the route for the evening but you have neither the motivation nor the knowledge. By entering the start location, the planned start and end time, and the desired number of bars, GetDrunk creates a circuit for you and sends you a notification when it is time to change bars.


### Development constraints

- Using Google Maps is not possible or barely possible (paid)
- The application must be usable on mobile
- The application must contain prevention information against the dangers (particularly those related to alcohol)


### Advanced features and scenarios


- The application must have a circuit creation feature; from your starting location, the desired duration and the number of bars you plan to do, it creates a pub crawl circuit with nearby bars.
- The application sends you a notification every X minutes (defined in advance) to inform you that it is time to change bars, with the address of the next bar. 
- Add bars to favorites
- Make a roulette with the user's favorite bars
- Add haptic feedback when the wheel spins
- choose bars according to their type and theme (shot bar, dancing bar, ...)
- a user must wait 15 minutes to spin the wheel again after having spun it
