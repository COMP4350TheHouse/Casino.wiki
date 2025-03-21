This document contains a list of our user stories and the related acceptance tests.

## Account System
### User Stories
- As a new user, I want to be able to create an account in the casino, so that I can save my winnings when I no longer have time to play.
- As a returning user, I want to be able to login with a username, so that I can continue gambling using my saved gaming stats and earned winnings.
- As a logged in user, I want to be able to log out to ensure my account is not able to be used by others on my device.

### Acceptance Test
- New User to website, navigate to log in screen, click create account, enter info, create account, log in, navigate to account page to verify that account has been created.
- Returning User (Logged out), Navigate to site, click log in, Verify able to log in with previously created account credentials.
- Returning User (Not Logged out), Navigate to site, Verify still logged in as session data was saved from previous log in session.
- Logged in User, click log out button, verify site no longer sees me as logged out, navigate away from and back to site, verify that session data is not saved and user is still logged out.

## Wallet
### User Stories
- As a user, I want to be able to use the currency to be global, so that I can win one game, and use that won concurrency to bet in another game. 
- As a user, I want to be able to receive a daily allowance that I can use to gamble with in my favourite games.

### Acceptance Test
- Logged in user, navigate to game and place bet, currency depletes, navigate to account, see my global wallet deplete.
- Logged in user, navigate to game and place a winning bet, currency changes proportionally, navigate to a different game, see the same global wallet value as before.
- Logged in user, navigate to account, see currency, next day, log in to website, see currency increase by daily allowance amount (1000$)

## Chat
### User Stories
- As a user, I want to be able to chat with other users across the whole site, so that I can socialize with other players and ask them what games they would recommend.
- As a user, I want to be able to chat with other users at the same table as me, so that I can have an authentic gambling experience as if we were all really playing the same game. 

### Acceptance Test
- Logged in user, open global chat, send message in chat, second user also logged in can see the message and respond.
- Logged in user, navigate to game, open game chat, send message in chat, second user also logged in can see the message and respond.
- Logged in user, navigate to game, open game chat, send message in chat, second user also logged in on the lobby and cannot see the game chat message.
- Logged in user, navigate to game, open global chat, send message in chat, second user also logged in on the lobby and can see and respond to the global chat message.

## Roulette 
### User Stories
- As a user, I want to be able to place bets on wider odds in roulette, so that I can still win some money with an overall lower risk of losing.
- As a user, I want to be able to place bets on narrower odds (eg. individual numbers) in roulette, so that I can risk losing more with the potential of a higher payout. 

### Acceptance Testing
- Logged in user on roulette page, place bet on red or black, roulette spin, win/lose based on outcome of spin.
- Logged in user on roulette page, place bet on individual number/green, roulette spin, win/lose based on outcome of spin.
- Logged in user on roulette page, place bet on multiple numbers, roulette spin, win/lose based on outcome of spin.

## Horse Racing
### User Stories
- As a user, I want to view the horses about to race in horse racing, so that I can compare and contrast the win rate and potential payoff of each in real time.
- As a user, I want to be able to bet on a single horse in horse racing, so that I can focus on just one horse and maximize my potential winnings if that horse wins.
- As a user, I want to be able to bet on multiple horses in horse racing, so that I can increase my chances of winning by diversifying my bets.
- As a user, I want to be able to make a multi-bet in horse racing, so that I can combine multiple horse predictions into a single wager and potentially win larger payouts.

### Acceptance Tests
* Test that you can navigate to a horse race and place a bet on a given horse. Verify that after the race the user is payed out the correct amount
* Test that you can navigate to a horse race and place multiple bets on a given horse and a bet on a separate horse. Verify that after the race the user is payed out the correct amount for all wagers that hit or miss.
* Verify that after a race has finished, the horses move back the the starting line and race again



# Optional Features
## Lobby
### User Stories
- As a user, I want to be able to switch between multiple games on the website, so that I can explore different gaming options without being stuck only playing the game I initially picked.

## Blackjack
### User Stories
- As a user, I want to be able to hit or stand with my current hand in blackjack, so that I have the opportunity to strategize about my hand before the dealer gets to draw.
- As a user, I want to be able to double down with my current hand in blackjack, so that I am able to risk busting or having a lower count for a larger payout.
- As a user, I want to be able to split my current hand in blackjack, so that I am able to risk running two hands with the potential of winning a larger payout.
- As a user, I want to be able to play with other users at the same time, so that I can determine the best move based on the actions of the other players.
- As a user, I want to be able to play a blackjack game at the same time as others, so that I feel as though I am actually at a real table with players and a dealer.

## Leaderboard
### User Stories
- As a user, I want to be able to see the other top players in the casino, so that I can try to beat other players currency count and win rates.

