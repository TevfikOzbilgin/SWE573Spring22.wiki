## About This Document

This document is prepared to identify the requirement issues of the timeCircle project. It is based on the customer involvement and the necessities of her, and verify clear knowledge about the use of the product. The design of the project will be based on the requirements in this document and be released as a nother document following this one.

## Goals and Objectives

1. Identify how to store personal memories.
2. How to document history and culture.
3. Understanding customer needs.
4. Set the scope, constraints and limitations of the product.


## Assumptions and Constraints
The document is being prepared to show the requirements of the project using EARS template and MOSCOW technique.

## Team Members
The project will be developed by @TevfikOzbilgin since it is a individual project this term.

As a role of the customer, @uskudarli is another stakeholder of the project.

## Glossary
**User:** The person using the system.

## Requirements

#### Section 1: Registration & Login
***
###### R101
> If a user is not registered to timeCircler, it can not use the system.
>
> @TevfikOzbilgin
>
> v1.1
>
> 21.03.23
>
> completed
>
> registration


###### R102
> While registration the user must provide name, surname, email, password informations.
>
> @TevfikOzbilgin
>
> v1.1
>
> 21.03.23
>
> completed
>
> registration


###### R103
> Usernames must be unique.
>
> @TevfikOzbilgin
>
> v1.1
>
> 20.03.23
>
> completed
>
> user


###### R104
> Emails of all users must be unique.
>
> @TevfikOzbilgin
>
> v1.2
>
> 18.03.23
>
> completed
>
> user



###### R105
> If the user is already registered then is asked to login using username and password.
>
> @TevfikOzbilgin
>
> v1.1
>
> 18.03.23
>
> completed
>
> registration, login

###### R106
> While the user is logged in, the user should reach all the stroies and users in timeCircle.
>
> @TevfikOzbilgin
>
> v1.1
>
> 20.03.23
>
> completed
>
> registration, login

#### Section 2: User
***

###### R207
> timeCircle must store user information consist of name, surname, username and email.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user information



###### R208
> User could upload their one personal photo to their profile.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user information, picture



###### R209
> If user wants to edit their own user information, it should change any of the provided information.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user information, edit


###### R210
> User must be able to add multiple stories.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, story


#### Section 3: Event
***
###### R309
> timeCircle must store dates of multiple events for a single user.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, event, multiple events


###### R310
> Every event must have one title.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> event, title



###### R311
> timeCircle should store multiple pictures for a single event.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> event, picture



###### R312
> Every event must have at least one location information.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, location



###### R313
> Every event in timeCircle must have at least one time information.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, time


###### R314
> Events must store and show voice records if provided by the user.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, voice record


###### R315
> Events must store and show videos if provided by the user.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, video


###### R316
> Events must store and show pictures if provided by the user.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, picture


###### R317
> Events must store and show sketches if provided by the user.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, sketch



###### R318
> Events could store and show age information if provided by the user.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, age


###### R319
> Events in timeCircle should allow user to tag other users.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, tag



###### R320
> Events could allow user to express their feelings from a set of emojies.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, feeling



###### R321
> Events could allow user to blog their momories.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, blog


###### R322
> Events could allow user to express 'how you feel about it now?' from a set of emojies.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, feeling



###### R323
> Users must be able to respond to events.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> event, respond



#### Section 4: Features
***
###### R424
> Users must be able to follow other users by using follow button.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, follow



###### R425
> Users must be able to search for other users on searchbox.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, search, search user


###### R426
> Users must be able to search for events by keywords on searchbox.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, search, search event


###### R427
> Users must be able to like events by using like button.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, like


###### R428
> Users must see their own events using my stories feature.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, myStories



#### Section 5: Misuse
***
###### R529
> Users must be able to report unwanted content by using 'report event' button.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, event, report


###### R530
> If an event get 5 reports then timeCircle blocks the owner of that event.

> @TevfikOzbilgin

> v1.0

> 13.03.23

> completed

> user, block