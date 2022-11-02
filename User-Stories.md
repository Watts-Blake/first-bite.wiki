## 1. User Signup

---

### As an anonymous user, I would like to click a button that will sign me up for this application

#### ACCEPTANCE CRITERIA:

- I would like to click a button that takes me to the first signup form
- On that event for i would like to see:

  - Email
  - Password

- Once filling out my email.password, i would like to go to the next form page and fill out my
  - Name
  - Age
  - Bio
  - Location(zip code)

- After filling out those details, i would like to go to the next form page where i can
  - add photos of myself (8)

- After adding photos i would like to be able to add my availablility on every day of the week by the hour

- After updating my availabiltiy i would like to be taken to the next form where i can fill out option profile details like
  - Job Title
  - Height
  - Build Type
  - Hobbies


## 2. Viewing Restaurants Map

---

### As a logged in user, I would like a click a button on the bottom of my screen to see restaurants

#### ACCEPTANCE CRITERIA:

- Upon clicking that button i should be redirected to a page that shows me a map of nearby restaurants

 - Once on that page i should be able to see 
  - my location with a blue pulsating dot
  - Restaurant names that i have not liked with a solid grey dot that are in my close proximity
  - Restaurant names that i have liked with a solid green dot that are in my close proximity
  - Restaurant names that i have dis-liked with a solid red dot that are in my close proximity
  - A button that will set my mileage radius of viewable restaurants.

  ### As a logged in user I want to be able to click a restaurant in my map so that i can see more information

#### Acceptance Criteria

- I should be able click a restaurant that will show me the following information
  - my like status of that restaurant(that is changeable)
  - a picture of that restaurant
  - name of the restaurant
  - business hours
  - google/yelp review (still undecided on which)
  - a button that will take me to other users who like this restaurant to match with
  - a back button

  ### I Would also like a button on this map page that can change the view to list view

#### Acceptance Criteria

 After clicking that button I should be able to see restaurants that are nearby one at a time with the given milage radius.

  - I Should be able to see
   - my like status of that restaurant(that is changeable)
   - a picture of that restaurant
   - price rating
   - google/yelp review rating (still undecided on which)
   - name of the restaurant
   - business hours
   - a button that will take me to other users who like this restaurant to match with
 

## 3. Sending Date Request

---

  ### As a logged in user would like to be able to send a date request to another user that likes the same restaurant as me

#### Acceptance Criteria

 - I should be able to view a pool of users that likes a similar restaurant as me.
  - When viewing a user i should be able to see
  - their profile info (first name, age, location, photos)
  - I should be able to tap on the left or right side of the screen to navigate through their photos
  - I should be able to swipe left to to choose not to send a date and view the next user
  - I should be able to swipe right, indicating i would like to send this person a date request
  - I should have a button that would allow me to send a date request as well
   - Once i swipe right or click the date request button i would to be directed to the date request page
     - The date request page should show a calendar with days that i and the other user are available, days that we are not available should be grayed out
     - I should be able to click any of the available days
     - When clicking one of the available days, it should ask me an available time i would like to schedule this date
     - Once i schedule the time it should ask me if I'm paying, the other user is paying, we are splitting it down the middle, or we decide to leave it up to fate.
    - After choosing a time, i should then be asked to supply a message.
    - Once i have written a message i should see a send button, 
    - Once i click the send button, the date request should be sent


## 4. Receiving Date Request 

---

### As a logged in user i should be able to receive push notifications that redirect me to a date request

#### Acceptance Criteria

 - Once I receive a date request I should receive a clickable notification, that notification should bring me to the date request
  - Once i am on the date request i should be able to see the other persons slider profile with photos, message and a buttons for yes or no
  - I should also be able to swipe left for no and right for yes
  - After accepting the date request i should be able to see the date and time the other user wanted to go out
  - I should be presented with 2 buttons
    - One for accepting the proposed date and time
    - if i accept the proposed date and time, i should now be able to send a message back to this user and the date should be accepted
    - One for choosing a new date and time
    - If i choose to select a new time, i should see two buttons
      - One button for day
        - If the day button is clicked i should see a calendar with both users available schedules and grayed out days
      - One button for time
        - If the time button is clicked i should see available time slots for both users
     - after proposing a new time i should be able to send a message back to the other user and the date should be accepted without confirmed day/time


## 5. Date being accepted

---

  ### As a logged in user i should be able to receive a clickable push notification saying my date has been accepted, clicking that notification should take me to that specific date in in my dates of the application!

#### Acceptance Criteria

 - Once on that specific date page, i should see
   - A small clickable picture/name of the other user that accepted my date
     - That picture should redirect me to that users slider profile
   - Wether or not the original date and time was accepted or a new one was proposed
   - A log of our messages between each other
   - A text input area to send messages/gifs/emoji's to that user
   - In the top right of the screen i should see a small clickable shield icon
     - Clicking on that shield icon will provide me with options to cancel our date, report and block the other user
   - If the user accepted my date request but suggested another time, i should see the new time with a yellow background and some ? marks around it
     - to the right of new time/date i should see a clickable green x to confirm
       - if the green x is clicked, the time background should change to green and text saying 'its a date' should replace the question marks
     - to the left i should see a clickable reschedule button
       - when that button is clicked, it should pop up a calendar of mine and the other users available times and days
       - it should also allow me to send a message for why i would like to reschedule

## 5. Calendar

---

  ### As a logged in user i should be able to see a calendar button on my botton navbar
  - Once i click on this button it should take me to a page where i can see my calendar with previous days grayed off and my upcoming dates
  - if i have an upcoming date, a small icon of that person image should be displayed on that day with the time we scheduled
  - each calendar day should be clickable
    - once clicking on that day it, the day should take over the whole screen showing my dates and availability times for that day
    - I should also be able to click on that date to take my date with that user
  - I should also be able to see a clickable settings button in the top right
    - when clicking that button i should be able to set my availability for upcoming days

## 6. Dates

---

  ### As a logged in user i should be able to see a clickable date icon in my bottom nav bar
  
  - Once clicking on that icon it should take me to a list of my dates showing the the most recent ones first
  - Each Date card should have a picture of that person with there name, date and time of the date and a message button
  - Clicking on the date will take me to our date screen which will display the date, time, place, photo of the other user, and a message button.
  - there should be a clickable setting icon in the top right that allows me to change the date time/day or cancel the date
  - clicking on the users profile picture should take me to their profile
  - clicking the message button should take me to the messages between that user and i.
