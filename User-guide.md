## Features

The app is made of two main screens:

- **The main view** in which you will have an overview of all the sensors and
  their values
- **The settings panel** in which you will be free to specify various options
  regarding the app

---

Content:

- [Main view](#Main-view)
  - [Overview](#Overview)
  - [Mote history](#Mote history)
  - [Rename a mote](#Renaming-a-mote)
  - [Sending an email](#Sending-an-email)
- [Settings](#Settings)
  - [Notifications settings](#Notifications-settings)
  - [Time spans settings](#Time-spans-settings)
  - [API Settings](#API-Settings)
- [Notifications](#Notifications)

---

### Main view

#### Overview

When launching the app, you will have a list of all the sensors that are
responding through the IoTLab API and the values they are measuring.

<div style="text-align:center">
    <img src="./assets/images/app-main.png" width="200px"/>
</div>

Several information are displayed here such as:

- The sensor's name
- The temperature it is measuring (in Celsius)
- The luminosity of the room it is in (in Lux)

Given a predefined threshold, if the luminosity measured is high enough, the
light bulb icon will appeared lightened.

> Note: The names are displayed alphabetically

#### Mote history

When clicking on a mote, you can see its history and the data it has retrieved
about the brightness:

<div style="text-align:center">
    <img src="./assets/images/app-mote-graph.png" width="200px"/>
</div>

> On the Y axis is the brightness retrieved, in lux; and on the X axis is the
> hour on which it has been retrieved

#### Rename a mote

You may want to rename a mote to a more friendly name. This is possible by
clicking on the mote in the list.

A new panel will be opened in which you can freely specify a name that suits
you more:

<div style="text-align:center">
    <img src="./assets/images/renamed-mote-menu.png" width="200px"/>
</div>

After confirming your input, you can go back to the list and see how the labels
have changed. The new name will be displayed and their original name will still
be visible as a small label next to it:

<div style="text-align:center">
    <img src="./assets/images/renamed-mote.png" width="200px"/>
</div>

#### Sending an email

Using the email button in the bottom right corner, a default templated message
will be opened in one of your mail application (such as ProtonMail, Outlook,
etc.)

You may use this option to quickly notify someone of a specific behavior you
are currently noticing in the provided values.

The destination address is configurable in the settings panel and is, by
default, the mail address of TELECOM Nancy's headmaster.

### Settings

When clicking on the gear in the top right corner, the app will open the
following settings panel:

<div style="text-align:center">
    <img src="./assets/images/app-settings.png" width="200px"/>
</div>

On this screen, you will be able to customize your app configuration on various
aspects.

#### Notifications settings

You can specify two types of addresses:

- The first one is the destination address when the automatic mail is sent.
  This occurs when the app is detecting a strange behavior by itself
- The second is the default one to put when the templated mail is opened (see
  the previous "Sending an email" section)

Regarding the mail in itself, several options are available to customize it.

Email notifications are enabled by default. However, you are free to disable
them if you want to.

The application does not come with an embedded SMTP server, that's why you will
have to setup yours in order to automatically receive the alerts by email. You
can do so in the "SMTP server configuration" sub-menu:

<div style="text-align:center">
    <img src="./assets/images/app-settings-smtp.png" width="200px"/>
</div>

The "Try to send a mail" button will send you a default email with the same
format as the one you would normally receive. Using this option, you can
verify that your SMTP credentials are valid and see a preview of the
notification.

#### Time spans settings

Alerts and notifications are triggered according to several rules such as the
current time.

In order to set your own time spans to customize the application's activity
during specific periods of the day, you can specify the beginning and the end
of each of those time spans in the sub-menu "Time span configuration":

<div style="text-align:center">
    <img src="./assets/images/app-settings-timespans.png" width="200px"/>
</div>

You can then freely chose the duration and the period of time handled by the
alerts to categorize when it should be considered that an event is occurring int
the evening or in the night.

#### API Settings

In the "Web API" section, you can specify two main fields.

The first one defines the number of seconds to be awaited by the app before each call. Indeed, in order to continuously refresh its data, the app is
scheduling its call to the server. You can type the number of seconds before
each of those calls.

> Since the calls are scheduled, you will need to restart the app once you have
> updated this field

The second one defines the URL of the IoTLab API on which the app will retrieve
the updated data.

### Notifications

Three "strange" behaviors are implemented and detected by the application:

- A light turned on during the week's night
- A light turned on during the week-end's night
- A light turned on during the week's evening

Given the detected behavior, an alert will be sent, either by email or through
the Android notifications.

The email message will be sent in HTML and will result in the following:

<div style="text-align:center">
    <img src="./assets/images/alert-mail.png" width="500" />
</div>

The Android notification will appear in your phone's status bar:

<div style="text-align:center">
    <img src="./assets/images/alert-notification.png" />
</div>

> On click, the notification will open the IoTLab sensors to allow you to
> see by yourself the current measures
