<img width="400" alt="image-20201017112613558" src="https://user-images.githubusercontent.com/35529999/96331725-9c67fa00-109a-11eb-8449-833b23963313.png">

# Design and Planning Document    
##### Document Revision History
> ver 1.00  2020-10-31 : initial version


## System Architecture
<img width="702" alt="SystemArchitecture" src="https://user-images.githubusercontent.com/46814676/97736255-c00d5480-1b1e-11eb-879b-eddd58ac127f.png">



## Model

### Model Details




<img src="https://user-images.githubusercontent.com/47642084/97770746-67b77080-1b79-11eb-970c-2f13a526de9a.png" width=80%></img>
      
      



## View
Brief view relationship is as following:


<img width="938" alt="그림1" src="https://user-images.githubusercontent.com/35529999/96331731-ae499d00-109a-11eb-85cf-e09721f54eec.png">



      
      
## Controller


<img src="https://user-images.githubusercontent.com/47642084/97770778-a6e5c180-1b79-11eb-86f5-a43c7ea40612.png" width=60%></img>

     
     
## Design Detail

### Frontend Design

#### Frontend Components & Containers
The white lists are components, and the grey lists are containers. The dotted lines show the rendering path.


<img src="https://user-images.githubusercontent.com/47642084/97770564-c24fcd00-1b77-11eb-950a-6f606d98d47d.png"></img>



- Logo
  - onClickLogo():
    - Called when logo is clicked.
    - Redirects to the *Home* page.
- UpperSearchBar
  - onClickSearch():
    - Called when `search-button` is clicked.
    - Redirects to the *Search Result* page.

+ UpperUserBar
  + onClickSignIn():
    + Called when `sign-in-button` is clicked.
    + Redirects to the *Sign In* page.
  + onClickSignUp()
    + Called when `sign-up-button` is clicked.
    + Redirects to the *Sign Up* page.
  + onClickCreateRoadmap()
    + Called when `create-roadmap-button` is clicked.
    + Redirects to the *Create Roadmap* page.
  + onClickMyPage()
    + Called when `my-page-button` is clicked.
    + Redirects to the *MyPage* page.
+ SignUp
  + onClickSignUp()
    + Called when `username`, `password`, and `password-confirm` input has typed and `sign-up-button` is clicked.
    + Checks if the inputs are valid, and calls the action `signUp`.
+ SignIn
  + onClickSignIn():
    + Called when `username` and `password` input has typed and `sign-in-button` is clicked.
    + Checks if the inputs are valid, and calls the action `signIn`.
  + onClickSignUp():
    + Called when `sign-up-button` is clicked.
    + Redirects to the *Sign Up* page.
+ SearchResult
  + onClickSearch():
    + Called when `search-button` is clicked.
    + Checks if `search-words` is not empty, and redirects to the *Search Result* page.
+ SearchOption
  + onClickCheckbox(`key`, ` value`):
    + Called when an input checkbox is clicked.
    + Change the state of the search option.
  + onClickSortButton(`value`):
    + Called when a `sort-by-button` is clicked.
    + Change the state of the search option.
  + onClickClear():
    + Called when `clear-button` is clicked.
    + Set the state of the search option to default.
+ MyPage
  + onClickProfileEdit():
    + Called when `profile-edit-button` is clicked.
    + Calls the action `editUserProfile`.
  + onClickSignOut():
    + Called when `sign-out-button` is clicked.
    + Calls the action `signOut`, and redirects to the *Home* page.
  + onClickMyRoadmap():
    + Called when `my-roadmap-button` is clicked.
    + Displays My Roadmap list.
  + onClickPinned():
    + Called when `pinned-button` is clicked.
    + Displays Pinned Roadmap list.
+ RoadmapList
  + onClickPrev():
    + Called when `prev-button` is clicked.
    + Displays the previous RoadmapItem of the list.
  + onClickNext():
    + Called when `next-button` is clicked.
    + Displays the next RoadmapItem of the list.
+ RoadmapItem
  + onClick():
    + Called when RoadmapItem is clicked.
    + Redirects to the *Roadmap Detail* page.

+ TagList
  + onClickDeleteTag():
    + Called when `delete-tag-button` is clicked.
    + Deletes the tag from the state.
  + onClickAddTag():
    + Called when `add-tag` input has typed and `add-tag-button` is clicked.
    + Adds the tag to the state.
+ RoadmapDetail
  + onClickPin():
    + Called when `pin-button` is clicked.
    + Calls the action `toggleRoadmapPin`.
  + onClickLike():
    + Called when `like-button` is clicked.
    + Calls the action `toggleRoadmapLike`.
  + onClickDuplicate():
    + Called when `duplicate-button` is clicked.
    + Calls the action `duplicateRoadmap`.
  + onClickDetailBack():
    + Called when `back-roadmap-detail-button` is clicked.
    + Redirects to the previous page.
  + onClickDeleteRoadmap():
    + Called when `delete-roadmap-button` is clicked.
    + Calls the action `deleteRoadmap`.
  + onClickEditRoadmap():
    + Called when `edit-roadmap-button` is clicked.
    + Redirects to the *Edit Roadmap* page.
  + onClickStartProgress():
    + Called when `start-progress-button` is clicked.
    + Displays `quit-progress-button`, `finish-progress-button`, the text `'In progress'`, and the checkbox in each Task, and calls the action `startProgress`.
  + onClickQuitProgress():
    + Called when `quit-progress-button` is clicked.
    + Displays `start-progress-button`, hides the checkbox in each Task, and calls the action `updateProgress`.
  + onClickFinishProgress():
    + Called when `finish-progress-button` is clicked.
      + Displays `clear-progress-button` and the text `'Finished'`, disables each the checkbox in each Task, and calls the action `updateProgress`.
  + onClickClearProgress():
    + Called when `clear-progress-button` is clicked.
    + Displays `start-progress-button` , hides the checkbox in each Task, and calls the action `updateProgress`.
+ CommentList
  + onClickConfirm():
    + Called when `new-comment-content` input has typed and `confirm-new-comment-button` is clicked.
    + Calls the action `createComment.`
  + onClickDelete():
    + Called when `delete-comment-button` in Comment is clicked.
    + Calls the action `deleteComment`.
  + onClickEdit():
    + Called when `confirm-edit-comment-button` in Comment is clicked.
    + Calls the action `editComment`.
+ CreateRoadmap
  + onClickLevel():
    + Called when `roadmap-level-basic`/`roadmap-level-intermediate`/`roadmap-level-advanced` is clicked.
    + Set the Roadmap level in the state to `basic`/`intermediate`/`advanced`.
  + onClickCreateSection():
    + Called when `create-section-button` is clicked.
    + Displays the input field `create-section-title` and `create-task-button`.
  + onClickCreateTask():
    + Called when `create-task-button` is clicked.
    + Displays the input field `create-task-title`, the select `create-task-type-select`, the href `create-task-url`, and the input field `create-task-description`, and updates the Task objects in the state.
  + onClickDeleteSection():
    + Called when `delete-section-button` is clicked.
    + Hides the input field `create-section-title` and `create-task-button`, and deletes the Section and the Tasks in it from the state.
  + onClickDeleteTask():
    + Called when `delete-task-button` is clicked.
    + Hides `create-task-title`, `create-task-type-select`, `create-task-url`, and `create-task-description`, and delete the Task data object from the state.
  + onClickCreateBack():
    + Called when `back-create-roadmap-button` is clicked
    + If any input has been typed, the confirm box with the message `Leave the page? Changes you made will be deleted.` pops up.
  + onClickCreateConfirm()
    + Called when `confirm-create-roadmap-button` is clicked
    + If the input `roadmap-title` has been typed and  `roadmap-level-basic`/`roadmap-level-intermediate`/`roadmap-level-advanced` has been clicked, calls the action `createRoadmap`
+ EditRoadmap
  + onClickLevel():
    + Called when `roadmap-level-basic`/`roadmap-level-intermediate`/`roadmap-level-advanced` is clicked.
    + Set the Roadmap level in the state to `basic`/`intermediate`/`advanced`.
  + onClickCreateSection():
    + Called when `create-section-button` is clicked.
    + Displays the input field `create-section-title` and `create-task-button`
  + onClickCreateTask():
    + Called when `create-task-button` is clicked.
    + Displays the input field `create-task-title`, the select `create-task-type-select`, the href `create-task-url`, and the input field `create-task-description`, and updates the Task objects in the state.
  + onClickDeleteSection():
    + Called when `delete-section-button` is clicked.
    + Hides the input field `create-section-title` and `create-task-button`, and deletes the Section and the Tasks in it from the state.
  + onClickDeletetask():
    + Called when `delete-task-button` is clicked.
    + Hides `create-task-title`, `create-task-type-select`, `create-task-url`, and `create-task-description`, and delete the Task data object from the state.
  + onClickEditBack():
    + Called when `back-edit-roadmap-button` is clicked
    + If any has modified, the confirm box with the message `Leave the page? Changes you made will be deleted.` pops up.
  + onClickeEditConfirm():
    + Called when `confirm-edit-roadmap-button` is clicked
    + If the input `roadmap-title` has been typed and  `roadmap-level-basic`/`roadmap-level-intermediate`/`roadmap-level-advanced` has been clicked, calls the action `editRoadmap`
     


#### Frontend Relations
Each boxes represents the components. The dotted lines show routing path in each component , and the solid lines show the rendering path.


<img src="https://user-images.githubusercontent.com/47642084/97770604-26729100-1b78-11eb-9125-8d13f5c1cde8.png" width=90%></img>


     
#### Reducers & Redux state

##### States

- UserReducer

  - my_roadmaps
  - pinned_roadmaps
  - liked_roadmaps
  - recommended_roadmaps
  - selectedUser
  - all_users

- RoadmapReducer

  - best_roadmaps
  - new_roadmaps
  - selected_roadmap

- CommentReducer

  - selected_comments

- SearchReducer

  - search_words
  - search_options
  - search_result_roadmaps

  

##### Data Structures

- user
  - id
  - email
  - username
  - password
  - user_picture_url
- roadmap_simple
  - id
  - title
  - date
  - level
  - like_count
  - comment_count
  - pin_count
  - progress
  - author_name
  - author_picture_url
  - tags

- roadmap_detail
  - id
  - title
  - date
  - level
  - like_count
  - comment_count
  - pin_count
  - progress
  - author_name
  - author_picture_url
  - original_author_name
  - tags
  - sections
  - current_liked_state
  - current_pinned_state
- section
  - id
  - title
  - tasks
- task
  - id
  - title
  - url
  - type
  - description
  - checked
- comment
  - id
  - author_id
  - author_name
  - author_picture_url
  - content 
  - roadmap_id
- options (key-value)
  - match : Title / Tag / Username
  - level : basic / intermediate / advanced
  - sort : new / likes / pins



##### Actions



| Reducer |                            Action                            | <center>Function</center>                                    |
| :------: | :---------------------------------------------------------- | :----------------------------------------------------------- |
| User    |                     signUp(`user`\\`id`)                     | Sends `username`,  `email`,  `password`, and `user-picture-url` to the backend, and receives sign up `success`/`failure` status. |
|         |                signIn(`username`, `password`)                | Sends `username` and `password` to the backend, and receives sign in `success`/`failure` status and the matching `user` data, along with `session cookie`. |
|         |                 signOut(`selected_user_id`)                  | Sends `selected_user_id` to the backend, and receives sign out `success`/`failure` status. |
|         |                   editUserProfile(`user`)                    | Sends the modified `user` data to the backend, and receives edit `success`/`failure` status. |
|         |                        getAllUsers()                         | Receives the `user` objects of all users from the backend.   |
|         | toggleRoadmapLike(`user_id`, `roadmap_id`, `current_liked_state`) | Changes the liked state of the User on the Roadmap according to `current_liked_state`. Sends `user_id`, `roadmap_id`, and `current_liked_state` to the backend, and receives toggle like `success`/`failure` status. |
|         | toggleRoadmapPin(`user_id`, `roadmap_id`, `current_pinned_state`) | Sends `user_id`, `roadmap_id`, and `current_pinned_state` to the backend in order to change the `pinned roadmaps` of the **User** object according to `current_pinned_state`. Receives toggle pin `success`/`failure` status. |
| Roadmap |                      getBestRoadmaps()                       | Receives the list of `roadmap_simple` data of the best Roadmaps from the backend to be shown in the *Home* page. |
|         |                       getNewRoadmaps()                       | Receives the list of the `roadmap_simple` data of the new Roadmaps from the backend to be shown in the *Home* page. |
|         |               getSelectedRoadmap(`roadmap_id`)               | Sends `roadmap_id` to the backend, and receives the `roadmap_detail` data to be shown in *Roadmap Detail* page. |
|         |            createRoadmap(`roadmap_detail`\\`id`)             | Sends `roadmap_detail` data without `id` to the backend, and receives create Roadmap `success`/`failure` status. |
|         |                 deleteRoadmap(`roadmap_id`)                  | Sends `roadmap_id` to the backend, and receives delete Roadmap `success | failure` status. |
|         |                editRoadmap(`roadmap_detail`)                 | Sends editted `roadmap_detail` data without `id` to the backend, and receives edit Roadmap `success`/`failure` status. |
|         |               duplicateRoadmap (`roadmap_id`)                | Duplicates the **Roadmap** object to the **User** object's `my-roadmaps`. Sends `roadmap_id` to the backend, and receives duplicate Roadmap `success`/`failure` status. |
|         |                  updateProgress(`progress`)                  | Updates the `progress` state of the `selected_roadmap`. Sends the `progress` state to the backend in order to update the `progress` of the selected **User** object, and receives update progress `success`/`failure` status. |
|         |                 toggleTaskChecked(`task_id`)                 | Sends `task_id` to the backend in order to toggle the `checked` of the **Task** object. |
|         |                   createComment(`comment`)                   | Sends the new `comment` data to the backend, and receives create Comment `success`/`failure` status. |
|         |                 deleteComment(`comment_id`)                  | Sends the `comment_id` to the backend, and receives delete Comment `success`/`failure` status. |
|         |                    editComment(`comment`)                    | Sends the editted `comment` data to the backend, and receives edit Comment `success`/`failure` status. |
|         |              getSelectedComments(`roadmap_id`)               | Sends the `roadmap_id` of the Roadmap on the *Roadmap Detail* page to the backend, and receives the **Comment** objects of the **Roadmap** object. |
| Search  |               doSimpleSearch (`search_words`)                | Sends the `search_words` to the backend, and receives the list of `roadmap_simple` data of matching Roadmaps. |
|         |     doAdvancedSearch (`search_words`, `search_options`)      | Sends the `search_words` and `search_options` to the backend, and receives the list of `roadmap_simple` data of matching Roadmaps. |




     
     
### Backend Design

#### Backend API



|  Model  |                API                |                             GET                              |            POST            |                             PUT                              |            DELETE             |
| :-----: | :-------------------------------: | :----------------------------------------------------------: | :------------------------: | :----------------------------------------------------------: | :---------------------------: |
|  User   |         api/user/signin/          |                              X                               |    Process user sign-in    |                              X                               |               X               |
|         |         api/user/signout/         |                        Sign out user                         |             X              |                              X                               |               X               |
|         |             api/user/             |         Get authentication info of the current user          | Create new user (= signup) |                              X                               |               X               |
|         |        api/user/:user_id/         | Get user information for the user with the specified user id |             X              |                   Edit profile of user #id                   |               X               |
|         |          api/user/like/           |                              X                               |             X              | Toggle the user's 'Like' state for the specified roadmap item |               X               |
|         |           api/user/pin/           |                              X                               |             X              | Toggle the user's 'Pinned' state for the specified roadmap item |               X               |
|         |       api/user/recommended/       |            Get recommended roadmaps for user #id             |             X              |                              X                               |               X               |
|         |          api/user/users/          |                        Get all users                         |             X              |                              X                               |               X               |
| Roadmap |           api/roadmap/            |                              X                               |     Create new roadmap     |                              X                               |               X               |
|         |      api/roadmap/duplicate/       |                              X                               | Create duplicated roadmap  |                              X                               |               X               |
|         |     api/roadmap/:roadmap_id/      |                  Get the specified roadmap                   |             X              |                  Edit the specified roadmap                  | Delete  the specified roadmap |
|         | api/roadmap/:roadmap_id/progress/ |                              X                               |             X              |             Update progress state of the roadmap             |               X               |
|         |         api/roadmap/best/         |                Get top 12 most liked roadmaps                |             X              |                              X                               |               X               |
|         |         api/roadmap/new/          |          Get top 12 most recently created roadmaps           |             X              |                              X                               |               X               |
|         |    api/roadmap/simple_search/     |                    Get searched roadmaps                     |             X              |                              X                               |               X               |
|         |   api/roadmap/advanced_search/    |                    Get searched roadmaps                     |             X              |                              X                               |               X               |
|  Task   |         api/task/:task_id         |                              X                               |             X              |              Change "checked" state of the task              |               X               |
| Comment |           api/comment/            |                              X                               |     Create new comment     |                              X                               |               X               |
|         |     api/comment/:comment_id/      |                  Get the specified comment                   |             X              |                  Edit the specified comment                  | Delete the specified comment  |


     


#### API implementation detail & Request/Response JSON format    

We use the modified version of HW4's global specifications for request method since the overall design is similar.
(ref: https://github.com/swsnu/swppfall2020/tree/master/hw4#features )

- For all non-allowed requests (X marked in the API table), response with `405` (and any information must not be modified).
- For all requests about **Roadmap** and **Comment** without signing in, response with `401` (and any information must not be modified).
- For all requests about non-existing **Roadmap** and **Comment**, response with `404` (and any information must not be modified).
- For all PUT and DELETE requests from non-author, response with `403` (and any information must not be modified).
- For failing in parsing the request body, response with `400` (and any information must not be modified).
Among these global specifications, the prior specification has the higher priority.    

The implementation detail of the API should be as follows:        
     
##### User

- POST `api/user/signin/` : The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like `{username: string, password: string}`      
    Using this information, authenticate the user.    
    On success, log-in the user (change the authentication info properly) and respond with `204`.     
    In this case, the response body should contain data in JSON format.     
    The JSON format should look like    
    `{username: string, user_picture_url: string, pinned_roadmaps: list of roadmaps ids, my_roadmaps: list of roadmaps ids, liked_roadmaps: list of roadmaps ids}`     
    On failure, respond with `401`.    
- GET `api/user/signout/`:
    If the user is logged in, log-out the user(change the authentication info properly).     
    On success, respond with `204`.     
    On failure, respond with `401`.     
- POST `api/user/`: The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like `{email: string, username: string, password: string}`     
    Create a user with the information given in the request body.     
    On success, respond with `201`.     
    On failure, respond with `400`.     
    (e.g. When a user with the information given in the request body already exists, or when the request body has a wrong format etc.)     
- GET `api/user/`: The response body should contain data in JSON format.     
    The JSON format should look like `{is_signed_in: bool}`     
    If the user who sent the request is logged in, respond with `200`. (response body: `{is_signed_in: True}`)     
    If the user who sent the request is logged in, respond with `200`. (response body: `{is_signed_in: False}`)     
- GET `api/user/:user_id/`: The response body should contain data in JSON format.    
    The JSON format should look like    
    `{username: string, user_picture_url: string, pinned_roadmaps: list of roadmaps ids, my_roadmaps: list of roadmaps ids, liked_roadmaps: list of roadmaps ids}`     
    On success, respond with `201` and a request body with the format above.     
    On failure, respond according to the global specifications mentioned above.    
- PUT `api/user/:user_id/` : The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like `{user_picture_url: string, password: string}`      
    Using this information, modify the user's profile image and password.     
    The response body should contain data in JSON format.    
    The JSON format should look like    
    `{username: string, user_picture_ulr: string}`     
    On success, respond with `200` and a request body with the format above.     
    On failure, respond according to the global specifications mentioned above.      
- PUT `api/user/like/` :     
    If **Roadmap** with the specified id is not included in the user's 'liked roadmap list', include it and respond with `204`.     
    If **Roadmap** with the specified id is not included in the user's 'liked roadmap list', exclude it and respond with `204`.     
    On failure, respond according to the global specifications mentioned above.     
- PUT `api/user/pin/` :      
    If **Roadmap** with the specified id is not included in the user's 'pinned **Roadmap** list', include it and respond with `204`.     
    If **Roadmap** with the specified id is not included in the user's 'pinned **Roadmap** list', exclude it and respond with `204`.     
    On failure, respond according to the global specifications mentioned above.           
- GET `api/user/recommended/` :      
    On success, respond with `200` and include the list of recommended **Roadmap** in the request body.     
    On failure, respond according to the global specifications mentioned above.     
- GET `api/user/users/` :     
    On success, respond with `200` and include the JSON format as below in the request body.
    
     ```
     {
        {username: string, user_picture_url: string, pinned_roadmaps: list of roadmaps ids, my_roadmaps: list of roadmaps ids, liked_roadmaps: list of roadmaps ids},
        {username: string, user_picture_url: string, pinned_roadmaps: list of roadmaps ids, my_roadmaps: list of roadmaps ids, liked_roadmaps: list of roadmaps ids},
        ...
     }
     ```
    On failure, respond according to the global specifications mentioned above.     
     
##### Roadmap 

(Specified the behavior only for success. For the behavior on failure, refer to the global specifications mentioned above.)     
(For the simplify the explanation, we will call the following object as **Roadmap Object**.)     

```
  { title: string,
    level: int,
    date: string,
    like_count: int,
    comment_count: int,
    pinned_count: int,
    progress: int,
    author: author_id,
    org_author: author_id or null,
    sections: [
      {
        section_title: string,
        tasks: [ ...]
      },
      {
        section_title: string,
        tasks: [ ...]
      },
      ...
    ]
  }
```
- POST `api/roadmap/`: The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like
    ```
    { title: string,
      level: int,
      sections: [
        {
          section_title: string,
          tasks: [ ...]
        },
        {
          section_title: string,
          tasks: [ ...]
        },
        ...
      ]
    }
    ```
    Create the Task, Section, Roadmap object with data in the request body.    
    On success, and respond with `204`.
    In this case, the response body should contain data in JSON format.    
    The JSON format should look like **Roadmap Object**.
    
- POST `api/roadmap/duplicate` :    
  
- GET `api/roadmap/:rodmap_id/` :     
    On success, and respond with `200`.
    In this case, the response body should contain data in JSON format.    
    The JSON format should look like **Roadmap Object**.
    
- PUT `api/roadmap/:rodmap_id/` : The request should contain data using the JSON format in the body of the request.      
    The JSON format should look like      
    ```
    { title: string,
      level: int,
      sections: [
        {
          section_title: string,
          tasks: [ ...]
        },
        {
          section_title: string,
          tasks: [ ...]
        },
        ...
      ]
    }
    ```
    On success, and respond with `200`.      
    In this case, the response body should contain data in JSON format.      
    The JSON format should look like **Roadmap Object**.      
- DELETE `api/roadmap/:rodmap_id/` :     
    Delete the target roadmap and response with `200`. When deleting a roadmap, all comments under the target roadmap must be deleted too.     
    (Only the author of the roadmap can delete it.)     
    
- PUT `api/roadmap/:rodmap_id/progress/` : The response body should contain data in JSON format.    
    The JSON format should look like `{progress_state: int}`         
    Update the progress field of the specified roadmap based on the data in the request body.   
    On success, and respond with `200`.    
    In this case, the response body should contain data in JSON format.      
    The JSON format should look like **Roadmap Object**.     
    
- GET `api/roadmap/best`:     
    On success, and respond with `200`.     
    In this case, the response body should contain information for the top 12 most liked roadmaps.    
    The JSON format should look like a list of **Roadmap Object**.     
    
- GET `api/roadmap/new`:     
    On success, and respond with `200`.     
    In this case, the response body should contain information for the top 12 most recently created roadmaps.    
    The JSON format should look like a list of **Roadmap Object**.     
    
- GET `api/roadmap/simple_search/` :      
    On success, and respond with `200`.      
    In this case, the response body should contain information for the result for simple search (only using tag, roadmap title).    
    The JSON format should look like a list of **Roadmap Object**.     
    
- GET `api/roadmap/advanced_search/` :    
    On success, and respond with `200`.   
    In this case, the response body should contain information for the result for advanced search (able to set options).    
    The JSON format should look like a list of **Roadmap Object**.     
     
##### Task      

- PUT `api/task/:task_id/` : The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like `{ title: int, url: string, type: int, description: string, checked: bool, task_id: int}`.     
    Edit the Task object with data in the request body.    
    On success, and respond with `200`.     
    In this case, the response body should contain data in JSON format.    
    The JSON format should look like `{ title: int, url: string, type: int, description: string, checked: bool, task_id: int}`.     
     
##### Comment   

(Specified the behavior only for success. For the behavior on failure, refer to the global specifications mentioned above.)     
(For the simplify the explanation, we will call the following object as **Comment Object**.)     

```
{
  roadmap_id: int,
  content: string,
  author_id: int,
}
```
- POST `api/comment/` : The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like `{ roadmap_id: int, content: string,}`.     
    Create the Comment object with data in the request body.    
    On success, and respond with `200`.     
    In this case, the response body should contain data in JSON format.    
    The JSON format should look like **Comment Object**.        
- GET `api/comment/:comment_id/` :     
    Get information for the specified comment with #commend_id.     
    On success, respond with `200`.     
    In this case, the response body should contain data in JSON format.    
    The JSON format should look like **Comment Object**.    
- PUT `api/comment/:comment_id/` : The request should contain data using the JSON format in the body of the request.    
    The JSON format should look like `{ roadmap_id: int, content: string,}`.     
    Edit the Comment object with data in the request body.    
    On success, and respond with `200`.     
    In this case, the response body should contain data in JSON format.    
    The JSON format should look like **Comment Object**.         
- DELETE `api/comment/:comment_id/` :     
    Delete the target comment and response with `200`.     

       
     
      
## Implementation Plan   
|        Page         | Task ID |                 Task                  | Priority | Dependency<br />(Task ID) | Time<br />(day) | Sprint |     Assignees      |
| :-----------------: | :-----: | :-----------------------------------: | :------: | :-----------------------: | :-------------: | :----: | :----------------: |
| User Authentication |    1    |                Sign up                |   High   |             -             |        2        |   2,3    | 조유진<br />문용균 |
|                     |    2    |                Sign in                |   High   |             1             |        2        |   2,3    | 조유진<br />문용균 |
|                     |    3    |               Sign out                |   High   |           1, 2            |        2        |   2,3    | 조유진<br />문용균 |
|                     |    4    |                Testing                |   High   |          1, 2, 3          |        1        |   2,3    | 조유진<br />문용균 |
|   Roadmap Detail    |    5    |          Get Roadmap details          |   High   |           1, 2            |        3        |   3    | 김경혜<br />손진아 |
|                     |    6    | Get comments and add or edit comments |   Low    |          1, 2, 5          |        1        |   3    | 김경혜<br />손진아 |
|                     |    7    | Like, pin, and duplicate the Roadmap  |   Mid    |          1, 2, 5          |        3        |   3    | 김경혜<br />손진아 |
|                     |    8    |     Delete and track the Roadmap      |   High   |          1, 2, 5          |        3        |   3    | 김경혜<br />손진아 |
|                     |    9    |                Testing                |   Mid    |     1, 2, 5, 6, 7, 8      |        3        |   3    | 김경혜<br />손진아 |
|   Roadmap Editor    |   10    |          Create new Roadmap           |   High   |          1, 2, 5          |        3        |   3    | 조유진<br />문용균 |
|                     |   11    |             Edit Roadmap              |   High   |          1, 2, 5          |        3        |   3    | 조유진<br />문용균 |
|                     |   12    |                Testing                |   Mid    |      1, 2, 5, 10, 11      |        3        |   3    | 조유진<br />문용균 |
|    Search Result    |   13    |           Get search result           |   High   |             5             |        3        |   4    | 김경혜<br />손진아 |
|                     |   14    |      Set advanced search option       |   Mid    |         5, 7, 13          |        3        |   4    | 김경혜<br />손진아 |
|                     |   15    |                Testing                |   Mid    |       5, 7, 13, 14        |        3        |   4    | 김경혜<br />손진아 |
|        Home         |   16    |  Get best Roadmaps and new Roadmaps   |   Mid    |           5, 7            |        2        |   4    | 조유진<br />문용균 |
|                     |   17    |       Get recommended Roadmaps        |   High   |        1, 2, 5, 7         |        4        |   5    | 조유진<br />문용균 |
|                     |   18    |                Testing                |   Mid    |    1, 2, 5, 7, 16, 17     |        3        |   4    | 조유진<br />문용균 |
|       MyPage        |   19    |        Go to Edit Profile page        |   Low    |           1, 2            |        2        |   4    | 김경혜<br />손진아 |
|                     |   20    |  Get My Roadmaps and pinned Roadmaps  |   Mid    |        1, 2, 5, 7         |        2        |   4    | 김경혜<br />손진아 |
|                     |   21    |                Testing                |   Mid    |    1, 2, 5, 7, 19, 20     |        3        |   4    | 김경혜<br />손진아 |

* For each task, unit testing and functional testing are included.
* Acceptance & integration testing will be done after relevant tasks are implemented and tested(unit testing, functional testing).
  ‘Testing’ task refers to the acceptance & integration testing for each page.


     
### The major risks for the project & how we plan to mitigate them

> **Risk 1 : ML feature for Roadmap recommendation**    
> To recommend roadmaps to users, Rotus uses the tag information of the roadmaps which are created by the user. Currently, in our backend design we created  a Tag model and included this into the Roadmap model as ManyToMany Field. We chose this design because we can use the reverse lookup function in Django ManyToMany Field and we can manage tags with identical tag names as a single Tag model. But since we don’t have much knowledge about ML, we are not confident if this design will be suitable for applying  ML on tag data.     
> **How we plan to mitigate this risk:**   
> In the worst case, we may have to change the design of Tag and Roadmap model partially. If this happens after multiple features using Tag and Roadmap model are implemented, this can cause a major revision. So, by studying ML algorithms in advance and discussing this issue with TAs in our sprint meetings, we are planning to fixate this feature as soon as possible. (Hopefully before sprint3 ends).    

      
      
## Testing Plan

### Unit Testing

Every components, reducers, and modules will be tested before being comitted. A code coverage percentile of >90% is expected. 

+ Frontend(React): Jest, Enzyme

+ Backend(Django): Python Unit Test

### Functional Testing

Every API will be tested with Python Unit Test. During the test, model data will be mocked. To manage the data conveniently, we are planning to utilize Django `admin` page and `superuser`. Also, we will utilize Postman and create a 'Team workspace' and save the API requests used in our project. For simplicity, we will group related features into 'collections'.

### Acceptance & Integration Testing

We will test the user stories with Travis CI.

