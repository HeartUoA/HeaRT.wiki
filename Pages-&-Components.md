## Pages

#### Homepage
This page allows the user to login to their account or make a new account if they do not already have one. 
<img width="2048" alt="Homepage" src="https://user-images.githubusercontent.com/42624632/95930227-70dada80-0e22-11eb-9c00-4b1ec56fd881.png">

#### Create Account
Users create a new account here. It has error-checking in place to notify the user of any invalid details.
<img width="2048" alt="CreateAccount" src="https://user-images.githubusercontent.com/42624632/95930216-6c162680-0e22-11eb-98bd-fceb15ca6167.png">

#### Login
Users enter their credentials here. It has error-checking in place to notify the user of any invalid credentials.
<img width="2048" alt="Login" src="https://user-images.githubusercontent.com/42624632/95930360-bbf4ed80-0e22-11eb-80de-24f7ae82277b.png">

#### Dashboard (Courses)
The user can view their courses here or make a new course. They can also view the instructions on how to play the HeaRT game.
<img width="2048" alt="Courses" src="https://user-images.githubusercontent.com/42624632/95930441-f2326d00-0e22-11eb-8816-e5a7d61aed26.png">

#### Create Course
The user can create a new course in their account by filling out the necessary details. Error-checking is in place to assist the user and notify them of any invalid details.
<img width="2048" alt="Create Course" src="https://user-images.githubusercontent.com/42624632/95932822-52c4a880-0e29-11eb-8900-32be797e9a0c.png">

#### Dashboard (Charts)
The user can view the charts they have previously created for a course as well as create a new chart to play the HeaRT game. From this page, they can also compare charts for the same course and print the cards to play the game in-person.
<img width="2048" alt="Charts" src="https://user-images.githubusercontent.com/42624632/95930430-e8106e80-0e22-11eb-942a-7734973a2912.png">

#### Create Chart
The user can explain the reason they are playing the game here. This information is confidential and only used for development purposes.
<img width="2048" alt="Create Chart" src="https://user-images.githubusercontent.com/42624632/95932808-4dfff480-0e29-11eb-9d48-2edf24b12f9e.png">

#### Display Cards
This page contains the main gameplay of the HeaRT game. Users can select statements which correspond with their course the most and justify their reasoning for their stance.

##### Select Card
The user must select one of two statements.
<img width="2048" alt="Display Cards - Card" src="https://user-images.githubusercontent.com/42624632/95931446-ab924200-0e25-11eb-973b-3561437a7235.png">

##### Select Stance & Describe Reason
The card chosen indicates which end of the spectrum the course lies on. The user can adjust this position and provide an explanation for their stance.
<img width="2048" alt="Display Cards - Stance" src="https://user-images.githubusercontent.com/42624632/95931501-ca90d400-0e25-11eb-8e92-7b7b8f74b727.png">

#### Preview
The user can preview all their responses and make changes if necessary. (The user must click "Save Chart" for their changes to be saved).
<img width="2048" alt="Preview" src="https://user-images.githubusercontent.com/42624632/95945400-e193ee00-0e46-11eb-96a1-efeecb566719.png">

#### Replay
The user can play the game again for the same course or return to the Dashboard.
<img width="2048" alt="Replay" src="https://user-images.githubusercontent.com/42624632/95946209-937fea00-0e48-11eb-90d4-348076276a6c.png">

#### Compare Charts
The user can select up to 3 charts for the same course on the Charts Dashboard and compare their responses over time.
<img width="2048" alt="Compare Charts" src="https://user-images.githubusercontent.com/42624632/95945562-3b94b380-0e47-11eb-9861-45ac514277a3.png">

#### Print Cards
On this page, the user can print the cards to play the game in-person.
<img width="2048" alt="Print Cards" src="https://user-images.githubusercontent.com/42624632/95932900-899abe80-0e29-11eb-8fe8-61d73000ece5.png">

## Components

#### Header
The user can directly return to the Dashboard/Homepage by clicking on the Logo or logout of their account.
<img width="2048" alt="Header" src="https://user-images.githubusercontent.com/42624632/95932954-a931e700-0e29-11eb-8fde-db222103e77f.png">

#### Instructions
This component allows the user to view the instructions on how to play the HeaRT game.
<img width="2048" alt="Instructions" src="https://user-images.githubusercontent.com/42624632/95933050-eeeeaf80-0e29-11eb-95cd-a28c613bb0fa.png">

#### Course
<img width="491" alt="Course" src="https://user-images.githubusercontent.com/42624632/95933136-370dd200-0e2a-11eb-81ee-415736d90807.png">

#### Chart
This component allows you to access a chart, print cards for the chart and compare it against other charts. An incomplete tag is shown if the game has not been completed by the user, as the game stores any progress made in the chart. Comparing is disabled for incomplete charts.
<img width="980" alt="Charts" src="https://user-images.githubusercontent.com/42624632/95933128-2d846a00-0e2a-11eb-8de5-ee63c8e215d0.png">

#### Dimension
This component is used in the Display Cards and Preview pages to allow the user to adjust their stance and reasoning.
<img width="2048" alt="Dimension" src="https://user-images.githubusercontent.com/42624632/95933178-691f3400-0e2a-11eb-9649-e173e8ba2002.png">

#### Preview Dimension
This component is a combination of the Dimension component and the components on the Display Cards page, as on the Preview page, the user can click on a dimension to view it individually.

#### Print Full Dimension
This component is used in the Print Cards page to display the cards for each dimension.
<img width="1031" alt="Print Full Dimension" src="https://user-images.githubusercontent.com/42624632/95934022-573e9080-0e2c-11eb-8fd1-6dd1f994094f.png">

#### Dimension Comparator
This component is used to compare a dimension between the charts selected to be compared.
<img width="1298" alt="Screen Shot 2020-10-14 at 4 33 45 PM" src="https://user-images.githubusercontent.com/42624632/95940551-1ac66100-0e3b-11eb-9a72-4eb0c0b6889d.png">