## Functional Component Hierarchy
* `Root`
   * `App`
        * `NavBar`
        * `Mainpage`
        * `Footer`

## NavBar
* `NavBar`
Components:
    * `SessionButtonsContainer` + `SessionButtons`
        * State: `session`

## Profile
* `ProfileContainer`
    * Route: `/#/users/:userId`
    * State: `users`, `conversation`
    * Components:
        * `Questions` + `QuestionsContainer`
        * `QuestionForm` + `QuestionFormContainer`

## Browse
* `MatchesContainer` + `Matches`
    * Route: `/#/match`
    * State: `users`
    * Components:
        * `MatchItem`

## Messaging
* `MessagesContainer` + `Messages`
    * Route: `/#/messages`
    * State: ``
    * Components:
        * `ConversationContainer` + `Conversation`

## Session
* `SessionFormContainer` + `SessionForm`
    * Route: `/#/signup` and `/#/login`
    * State: `errors.login`


***

![no idea what I'm doing](https://img.memecdn.com/i-have-no-idea-what-im-doing_o_865021.gif)