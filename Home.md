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

## Base Features
* Create account
* User Authentication
* Create trivia games with other users
* View leaderboards

## Future Features
* Adding friends
* Messaging
* Making games public or private
* Additional game modes
* User account balance and winning prize money

## Databases
### Players
* Username (Unique)
* Password
* Age
* Games
* Average (Correct answers/total questions)

### Games
* Player (FK to Players)
* Player (FK to Players)
* Player (FK to Players)
* Player (FK to Players)
* GameId (Unique)

### Game_Details
* QuestionId (Unique)
* Question
* Difficulty
* Category
* Percent (Correct answers/total questions)

### Composite Key
* GameId (Many)
* QuestionId (Many)