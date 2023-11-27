### Feature 0 - User Auth - 1 Day - (11/27)

* User can sign up with email and password; Appropriate validations are performed and database stores a hashed Password.
* User can login with their email and password. If not valid, show appropriate error messages.
* User sees a splash page without logging in and a logged in user sees their  (1) "home page" (2) Navbar with option to logout (3) link to User show page


### Feature 1/2 - Create and Take a  Quiz - 3 days - (11/28 - 11/30)

#### Creating a quiz 
* Logged In User clicks on "create quiz", shows a form - enters a subject and comfort level 
* Backend creates a quiz with 10 questions (to begin with) - you can extend to add 10 more and so on .. Each question has (1) question, (2) four options (3) One right answer. Questions are mutiple choice with one right answer only.
* Backend fetches questions from OpenAI API based on the subject and the level specified
* Logged in User sees a "create quiz" and sees all the quizzes that they have created (Bonus: sharing of quizzes and public quizzes)
* On creating a quiz, they are navigated to the quiz "show" page to take the quiz. 
#### Taking a quiz
* User sees a question and the options. 
* User chooses an option from the presented option. Clicking submit finalizes the choice
* Immediately finds out whether it is right or wrong. Option to ask for answer/ explanation. (should we allow choosing one more option)
* Backend registers all the answers, and whether it is correctly chosen or not .
* At any point, frontend can show the status on whether a quiz was taken/ completion status/ answers correct / answers etc.

### Feature 3 - Quiz Retakes - 1-2 days (12/1 - 12/2)

* Go back and retake any quiz.
* Updates the answers in the database 
* Records attempts 

### Feature 4 - User Show page - 1 day (12/3)

* Statistics on different quiz taken - completion status/ right answers etc.


