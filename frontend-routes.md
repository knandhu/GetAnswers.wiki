Our components are organized as follows:

*  `Root`
   *  `App`
      *  `NavBar`
      *  (main component goes here)
      *  `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

*  `/`
   *  `Home`
*  `/login`
   *  `LoginContainer`
       * `SessionForm`
*  `/signup`
   *  `SignupContainer`
       *  `SessionForm`
*  `/index`
   *  `QuestionIndex`
       *  `QuestionIndexItem`
*  `/questions/ask`
   *  `QuestionForm`
*  `/index/:questionId`
   *  `AnswerForm`
*  `/users/:userId`
   *  `Profile`
