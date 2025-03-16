# COMP 4350 Proposal - Second Team

### Group members:

- Caelan Myskiw (Leader)
- Cole Chuchmach
- Michael Walld
- Niko Christie
- Owen Zonneveld

## Project summary and vision

Our project vision is to create an online “casino” website. This website will allow users to play casino games using an online currency (no real cash equivalent). The currency will be able to be used across all different games with users being able to use their username to save a profile that maintains a persistent currency amount.  Additionally, to create an increased sense of community and realism we will have a global chat feature which allows users to talk amongst themselves.

We want to create a platform where users can enjoy gambling our fake currency, feel a sense of community, and experience friendly competition.

The stakeholders of this project are players, the development team, and the evaluators (TA and Prof).

## Core features

1. Manage an account, be able to create an account using a simple Username and then login using that same account. This would store stats related to player and the games they’ve played.

2. A wallet system that allows users to bet any amount on games + persistence between games. Additionally, the user will be given an “allowance” wherein each day the user will be given 1000 of our fake currency to play with.

3. Chat system with global chat when in the main lobby, and individual chats when in the specific games (horse racing, roulette, blackjack)

4. Horse racing will select a fixed number of horses with chances of winning adding up to 1, the horses with lower % will offer higher payout.

5. Roulette will have a grace period for users to bet on specific numbers or colours and then will spin after the period ends

### Feature-lite
- Ability to switch between casino games via a lobby system.

## Capacity Features:
-  20 users with a total of 200 requests per minute concurrently

## Optional Features 
- Leaderboard which will display the top users account balance and other related stats.
- Blackjack will be playing with a deck against 3-4 players concurrently. Each player will have a certain amount of time (15s) to decide before going on to each player. After all players have gone the AI will flip their card and draw until 17 or bust.
## [User Stories](https://github.com/COMP4350TheHouse/Casino/wiki/User-Stories)
Our User Stories can be found on their [wiki page](https://github.com/COMP4350TheHouse/Casino/wiki/User-Stories)
## Technologies

- Ruby on rails
- MySQL
- Docker
- Github Actions


## Block Diagram:
![A block diagram representing our architecture](https://github.com/COMP4350TheHouse/Casino/blob/main/BlockDiagram.png "Block Diagram")
