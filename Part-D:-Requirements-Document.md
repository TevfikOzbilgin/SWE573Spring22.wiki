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

**Story:** The event told by a user.



**Numbering Denotation of Requirements:**

**R** implies it is a requirement

**first letter** denotes the section

and **last two letters** denotes the number of the requirement in total

**Timing Notations:**

**x-x** between two times

**-x**  before a time

**x-**  after a time

**xx**   an exact time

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


#### Section 3: Stories
***

###### R311
> Every story must have one title.
>
> @TevfikOzbilgin
>
> v1.0
>
> 20.03.23
>
> completed
>
> story, title



###### R312
> timeCircle must be able to store multiple pictures for a single story.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, picture



###### R313
> Every story must have at least one location information.
>
> @TevfikOzbilgin
>
> v1.0
>
> 21.03.23
>
> completed
>
> story, location



###### R314
> Every story in timeCircle must have at least one time information with xx, -x, x-, and x-x definitions.
>
> @TevfikOzbilgin
>
> v1.3
>
> 13.03.23
>
> completed
>
> story, time


###### R315
> Stories must store and show voice records if provided by the user.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, voice record


###### R316
> Stories must store and show videos if provided by the user.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, video


###### R317
> Stories must store and show pictures if provided by the user.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, picture


###### R318
> Stories must store and show sketches if provided by the user.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, sketch



###### R319
>Stories could store and show age information if provided by the user.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, age


###### R320
> Stories in timeCircle should allow user to tag other users.
>
> @TevfikOzbilgin
>
> v1.2
>
> 15.03.23
>
> completed
>
> story, tag



###### R321
> Stories could allow user to express their feelings from a set of emojies.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, feeling



###### R322
> Stories could allow user to blog their momories.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed

> story, blog


###### R323
> Stories could allow user to express 'how you feel about it now?' from a set of emojies.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, feeling



###### R324
> Users must be able to respond to stories.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> story, respond



#### Section 4: Features
***
###### R425
> Users must be able to follow other users.
>
> @TevfikOzbilgin
>
> v1.1
>
> 17.03.23
>
> completed
>
> user, follow



###### R426
> Users must be able to search for other users.
>
> @TevfikOzbilgin
>
> v1.2
>
> 16.03.23
>
> completed
>
> user, search, search user


###### R427
> Users must be able to search for stories by keywords on searchbox.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, search, search story


###### R428
> Users must be able to like stories.
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, like


###### R429
> Users must see their own stories using 'my stories' feature.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, myStories



#### Section 5: Misuse
***
###### R530
> Users must be able to report unwanted content.
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, story, report


###### R531
> If an event get 5 reports then timeCircle blocks the owner of that story.
>
> @TevfikOzbilgin
>
> v1.0
>
> 13.03.23
>
> completed
>
> user, block