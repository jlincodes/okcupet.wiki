I have no idea what I am doing...

![no idea what I'm doing](https://img.memecdn.com/i-have-no-idea-what-im-doing_o_865021.gif)


Functional Component Hierarchy
* `Root`
   * `App`
        * `NavBar`
        * `Mainpage`
        * `Footer`

NavBar
* `NavBar`
Components:
    * `SessionButtonsContainer` + `SessionButtons`
        * State: `session`

Profile
* `ProfileContainer`
    * Route: `/#/users/:userId`
    * State: `users`, `conversation`
    * Components:
        * ``
            * ``

Browse

Messaging

Session
* `SessionFormContainer` + `SessionForm`
    * Route: `/#/signup` and `/#/login`
    * State: `errors.login`
