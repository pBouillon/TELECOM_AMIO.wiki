# Project structure

## Overview

The application is subdivided in several modules, both for the UI and the logic parts.  

They communicate with each others as described in the following diagram:

![Architecture overview](./assets/images/overview.png)

## Detailed description

Let's take a closer look at each part of the architecture

### IoTLab

In this package is defined every models and queries to map and represent the
logical representation of the sensors provided by the IoTLab API.

Three main sub-folders are used to categorize:

- The requests made to the API in an object-oriented way (`cqrs/`)
- The DTO of the received entities from the API (`dto/`)
- The objects as manipulated by the application, mapped from the API
  representation (`entities/`)

To reduce the boilerplate code and improve its efficiency,
[gson](https://github.com/google/gson) is used to convert the retrieved JSON
to strongly typed classes. As for the HTTP requests, they are made using
[OkHttp](https://square.github.io/okhttp/).

### Polling

In this package lies the core logic of the IoTLab Sensors application.

You will find:

- The main service, structuring the app's workflow
- The scheduled task, retrieving the IoTLab values and handling them

This is also the package responsible of forwarding the data to the UI to
update the display.

### Notification

In this package is defined all the logic regarding the behavior detection and
the notification's logic.

To trigger one or several rules, a rule engine
([easy-rules](https://github.com/j-easy/easy-rules)) as been used.

The behavior detection is the following:

- The `EventDispatcher` is receiving a collection of new motes (digested
from the API response)
- It will then setup the rule engine's context and fire all of the rules
- The rules for whom their condition has been met will call the `NotificationDispatcher` which will send the notification on the appropriate
channel (mail or Android notification) through the associated notifier

This package contains all the sub-packages associated to those roles:

- `annotations/` contains the definition of the annotations used by a rule
  to describe the notifier used when it is met (e.g: if a rule is tagged
  with an annotation targeting Android, the Notifier used will be the one
  sending an alert to the Android's notifications)
- `conditions/` contains the atomic conditions to be evaluated by a rule
  (e.g: is it the week-end ? Is the light on ?)
- `flags/` references the notification types
- `notifier/` contains the notifier definitions for the appropriate channels
- `rules/` defines all the rules to be fired and evaluated

### Persistence

In order to keep track of the records and of the motes tracked by the
application, we used [Android Room](https://developer.android.com/reference/androidx/room/package-summary).

In the `persistence` package is defined the database schema, the entities
definition and the associated DAO to access the stored values.

This package also exposes a singleton to handle a unique database instance
across the app.
