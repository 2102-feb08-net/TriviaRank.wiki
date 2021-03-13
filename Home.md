# Welcome to TriviaRank!

## What is TriviaRank?
Trivia rank is a platform to rank your trivia skills. Play different trivia games with your friends and get ranked amongst each other and globally.

## What can you do with TriviaRank?
* Create your own account
* Play trivia sessions with other users
* Get ranked on a leaderboard
* Make friends (stretch goal)


## Technologies used in implementing TriviaRank
* Angular
* C#/.NET5.0
* EF Core
* Azure Pipeline
* Azure Database

## Basic Features
* Create account
* User Authentication
* Create trivia games with other users
* View leaderboards
* Adding friends
* Messaging friends
* Making games public/private
* Choosing game modes and and inviting other friends


## Future Features
* Group messaging
* User account balance and winning prize money
* Predictive features

## Basic Database Schema

### User
* UserId (PK)
* Username
* Password (not sure how this works with Auth0/Okta)
* Birthday
* Points
* Answered A
* Answered B
* Answered C
* Answered D
* Answered True
* Answered False

### UserStatistics
* UserId
* Selection
* Amount

### GameUsers
* ID (PK)
* GameId (FK -> Game)
* UserId (FK -> User)
* TotalCorrect

### Game
* GameId (PK)
* OwnerId (FK -> User)
* StartDate
* EndDate
* GameMode
* TotalQuestions
* IsPublic

### Question
* Id (FK -> from API)
* GameId (FK - > Game)
* UserId (FK -> User)
* UserSelected

### UserMessage
* MessageId (PK)
* FromId (FK -> User)
* ToId (FK -> User)
* Body
* Date

### Friends
* UserId (FK -> User)
* FriendId (FK -> User)

### GameInviteOutbox
* InvitedId (FK -> User)
* Date
* GameId

### FriendInviteOutbox
* InviterId (FK -> User)
* InvitedId (FK -> User)
* Date

### Questions from Open Trivia API