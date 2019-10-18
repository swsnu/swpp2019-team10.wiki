## System Architecture
![image](https://user-images.githubusercontent.com/54742258/67041690-28ca9e80-f161-11e9-9af0-429e18b98743.png)

Our project consists of frontend and backend, and it will depend on external services for some features. Page view will be implemented with React, along with Redux for shared actions and states among components. Backend will be built using Django, with model being MySQL. Kakao Map and ML services will be used to provide and support some of our services.
***
## Model
<p align="center">
<img src="https://user-images.githubusercontent.com/32262002/67068534-59d4be80-f1b5-11e9-954a-e41476f7d11a.png" width="75%">
</img>
</p>

This is a schema diagram based on Django. Each rectangle stands for one Django model and each pair of variable name and type in the model stands for field. The first one of those pairs is primary key of that model.

The location field will be referenced by https://github.com/caioariede/django-location-field. Our restaurant and review model will contain this field. The json field will be referenced by https://django-mysql.readthedocs.io/en/latest/model_fields/json_field.html. Our user model will contain this for saving the taste of each user.
## View
![1  Log in, Sign up, My Page, and Main-1](https://user-images.githubusercontent.com/43871098/67055504-51fc2680-f183-11e9-8054-ab9ae1476875.png)
![2  Review Upload, Edit, Detail, and Recommendation System-1](https://user-images.githubusercontent.com/43871098/67055518-604a4280-f183-11e9-869a-418687630f33.png)
![3  Adding Friend, and Friend's main-1](https://user-images.githubusercontent.com/43871098/67055626-d6e74000-f183-11e9-8975-509ef646dff7.png) 
#### 1. Login page(`/login`)
* User can login and go to main page
* User should put correct ID and password to log in
* When user click Login button...
  * if ID and password match...
    * Go to main page
  * else...
    * Alert that ID or password is wrong
    * Stay in `/login` page
* When user clicks Register button...
  * Go to `/sign_up` page
* When user clicks 'sign in with Google' or 'log in with facebook'...
  * With external api pop-up...
  * if user information is not in the server...
    * Web service automatically make the user's account
  * else...
    * Go to `/main` page
#### 2. Sign up page(`/sign_up`)
#### 3. Main page(`/main`)(#3, #5, #6, #7, #8)
* Users can see their reviews in various ways
  * Default(#3)
    * User can see his/her reviews in most recent order
  * Calendar(#5)
    * If user clicks calendar tab, user can see reviews in calendar
    * If user clicks specific date...
      * user can see reviews he/she wrote at specific date
  * Location(#6)
    * If user clicks location tab, user can see locations of every restaurant which he/she wrote review about
    * If user clicks specific location of restaurant...
      * user can see all reviews of specific he/she wrote
  * Menu Type(#7)
  * Menu(#8)
#### 4. User Info page(`/user_info`)
***
## Controller
<p align="center">
<img src="https://user-images.githubusercontent.com/32262002/67068535-59d4be80-f1b5-11e9-9052-502c318e8863.png" width="50%">
</img>
</p>

This is a diagram of controller. All GET actions get data from corresponding models. On the contrary, other actions(POST, PUT, DELETE) send data to corresponding models. We will transfer data in JSON form.
## Implementation Details
### Frontend design
### Backend design
This is Django API for our application.

| Model | API | GET | POST | PUT | DELETE |
| :--- | :--- | :--- | :--- | :--- | :--- |
| User | ``` api/sign_up ``` | X | Create new user | X | X |
| | ``` api/sign_in ``` | X | Log in | X | X |
| | ``` api/sign_out ``` | Log out | X | X | X |
| | ``` api/user ``` | Get user info | X | Edit user info | X |
| | ``` api/friend ``` | Get friend list | Add new friend | X | X |
| | ``` api/friend/:friend_id ``` | Get specified friend | X | X | Delete specified friend |
| Review | ``` api/review ``` | Get review list | Create new review | X | X |
| | ``` api/review/:review_id ``` | Get specified review | X | Edit specified review | Delete specified review |
| Restaurant | ``` api/restaurant ``` | Get restaurant recommendation list | X | X | X |


## Implementation Plan
| Page | Feature | Difficulty | Sprints | Assignee | Challenges |
|:--------|:--------|:--------|:--------|:--------|:--------|
| Sign up | sign up | 0.5 | 3 | | |
| Login | log in | 0.5 | 3 | | |
| Login | log in with sns | 4 | 4 | | SNS link |
| Main | load review_list | 1 | 3 | | |
| Main | load calendar | 1.5 | 3 | | |
| Main | load location | 2 | 3 | | Kakao map api |
| Main | load filtered with type | 1.5 | 3 | | |
| Main | add friend show friends | 1.5 | 3 | | |
| User Info | account setting | 0.5 | 3 | | |
| User Info | show helps | 0.1 | 3 | | |
| Upload | add review | 1 | 3 | | |
| Review | show review detail | 1 | 3 | | |
| Recommendation | do recommend | 5 | 4 | | Recommendation algorithm |
| Recommendation | show recommendations | 1.5 | 4 | | |
| Friends | show friends' main | 1.5 | 3 | | |
| CSS | | 3 | 5 | | |
***
## Testing Plan
We have very tight schedule of each sprint of project. Saving time is very important. Therefore, we will use BDD(Behavior-Driven-Design) rather than TDD(Test-Driven-Design) because TDD tends to take more time than BDD. Because TDD tends to reduce more bugs than BDD, we will be careful when writing code to reduce bugs.	
We will make our code coverage up to 80%.	
### Unit test	
* React, Redux	
  * Jest: Javascript test framework. Jest have intuitive grammar and good mock module such as `jest.fn` and `jest.spyOn`. Especially, we can explain about test using `describe` and `it` statement which makes code legibility better.	
* Django	
  * python.unittest: python test framework. python.unittest have intuitive grammar. django.test package will also help us.	
### Functional test	
### Integration test