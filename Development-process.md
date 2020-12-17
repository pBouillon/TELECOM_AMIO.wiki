# Development processes

## Organization

### Board

In order to structure our workload and schedule the features, we used GitHub
extensively.

By splitting our tasks in features, we were able to use the boards embedded in
the repository to structure the roadmap of the project. Moreover, combined with
the labels, we could easily differentiate the topics of each of our issues.

The project's board is available [here](https://github.com/pBouillon/TELECOM_AMIO/projects/1).

Its structure is quite simple. Split among several columns, we moved the issue's
cards from one column to another. By doing so, the overview of the project's
advancement is very easy to visualize.

Our columns are:

- **Aborted**: to reference the issues that we initially suggested by decided to
  close. By keeping them in a separate column, it is easier not to suggest them
  again later, in the case in which we would have forgotten them.
- **Ideas**: suggestion to be sorted later of any feature that would come to
  our minds.
- **Planned**: selected ideas to be developed.
- **To Do**: planned features selected in the current development iteration.
- **In Progress**: issue currently actively developed.
- **Done**: closed issue, with the associated and approved merge request.

### Code quality

To keep our code base clean and efficient, we used several methodologies and
tools:

- Each development was validated using a merge request and reviewed by the other
  team member
- Each merge request has to pass all the steps of the CI (test, build and code
  quality)
- We frequently reviewed the state of our application and code and discuss its
  architecture and the next steps to build the planned features
- We integrated a code quality tool, [CodeFactor](https://www.codefactor.io),
  to ensure that our code was clean enough given the widely approved standards.
  Its report is [available here](https://www.codefactor.io/repository/github/pbouillon/telecom_amio)

## Difficulties

Despite being proud of what we built and the way we did it, we still
encountered some issues while developing the project:

- For a very long period of time, the API wasn't available or responded with
  nonsenses (very low temperatures, fixed timestamp, etc.). This was a little
  trickier to test the app and build enough confidence in our code.  
  To tackle this problem down, we used unit tests and mocked values. This helped
  us to check and validate the behavior of our app. Combined with an extensive
  logging of our classes, we could assert that the workflow was valid.
- At first, we didn't get the requirements right and the mote's name was not
  part of the notification's content. When we realized it, the codebase was
  already almost finished and huge. This modification implied to update a
  critical part of the app and we took a lot more time than we took for other
  feature in order to avoid to introduce a bug in the final stages of our v1.
- For several features, we were not quite sure of what the subject meant. The
  main example for this case is the mail notification. We were confused if the
  app has to request the user to send the email by himself whenever it was
  detecting an abnormal behavior or if it has to automatically send it using
  an SMTP. This was even harder given that those two ways implied the use of
  very different technologies (SMTP or Android Intents).

## Planned features

We planned two other versions of our app.

The first one will populate the mote list items by showing a graph of the value
retrieved by the selected mote over time and the possibility to change its name.
It is mainly a milestone focused on the user experience (UX).

> The issues related to the v2 are available [here](https://github.com/pBouillon/TELECOM_AMIO/issues?q=is%3Aopen+is%3Aissue+label%3Av2)

The second will focus more on new features by using other systems (share on
social medias, compare the values with a weather API, etc.)

> The issues related to the v3 are available [here](https://github.com/pBouillon/TELECOM_AMIO/issues?q=is%3Aopen+is%3Aissue+label%3Av3)
