# Wireframes and Front End Routes


## Wireframes


### Splash Page:
Based on the following splash page of Jira Service Management. I will simplify with fewer sections and also change to a different color scheme.
![splash](https://user-images.githubusercontent.com/95706331/167693686-7676c226-6c16-46db-8811-a1211df7bd01.png)


### User Profile Page:
Based on the following user profile page of Jira Service Management. I will have fewer features and sections.
![user-profile](https://user-images.githubusercontent.com/95706331/167694183-232dd95e-82b4-4aa5-ab4b-dade1e467421.png)


### Projects Page:
Based on the following projects page of Jira Service Management.
![projects](https://user-images.githubusercontent.com/95706331/167694563-8dfaebc6-b80b-4447-82fc-886fe14be944.png)


### Issues List Page:
Based on the following issues list page.
![issues-list](https://user-images.githubusercontent.com/95706331/167695023-f8951df7-286e-4782-9adf-c4b918a6d260.png)


### Issue Page
Based on the following issue page.
![issue-page](https://user-images.githubusercontent.com/95706331/167695199-eca1017b-9be6-4eae-b93b-e32a93812423.png)


## Front End Routes


### Splash/Home Page

`GET /`


### Profile Page

`GET /users/:id`


### Projects Page

`GET /projects/`


### Issues List Page

`GET /projects/:id/issues/`

### Issue Page

`GET /issues/:id`
