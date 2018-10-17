# !game

**NOTE:** As of 02 October, most of the bot has been rewritten, and not all the game commands are fully implemented yet.

!game is a stupid gambling game for the bot. Use the following commands to play and manage your credits. Note that some commands will not give a response in #general, please restrict it to the server's dedicated bot channel to limit spam.

**Credits** are a fake currency used only for CharredBot. They are literally worthless, except the person with the most credits is clearly better than the scrubs below them. Credits are always whole number values and are rounded down.

Please keep in mind that !game is just for fun. It is **not** an accurate simulation of gambling. CharredBot is rigged so you have a very slight profit. Gambling such as CS:GO coinflip and roulette are NEVER in the users' favor.

**Found a bug?** [Report it here!](https://github.com/charredgrass/raocsgo-discord-bot/issues/new)

Thanks to trash can for helping with the first draft of instructions, and mgrev for being the unknowing test subject.

## help

`!game help` returns this page.

## balance

`!game balance` will show you your current balance.

*Shorthand: `!game b`*

### balance [@user]

`!game balance @user`, where `@user` is a Discord mention of the target user, gives the current balance of the target. It is equivalent to the targeted user using `!game balance`.

![game balance](https://i.imgur.com/41UO9Q2.png)

## leaderboard

`!game leaderboard` display the 10 players with the highest balances. 

## free

`!game free` gives you free credits! You will be given a random amount of credits. 

The number of credits received is determined by rolling two dice and multiplying the results. One die has the numbers 2, 2, 3, 4, 5, 6 on it, and the other has 1, 1, 1, 10, 10, 50. 

Statistic | Value
-- | --
Mean | 44.61
StDev | 72.20
Median | 13

## give \[@user] \[credits] (Not Yet Implemented)

`!game give [@user] [credits]`, where `@user` is a Discord mention of the target user and credits is a number, will send that many credits to the target.

![game give](https://i.imgur.com/j9tTxfS.png)

# Games

## coinflip [credits] (Not Yet Implemented)

`!game coinflip [credits]`, where credits is a number, will coinflip that amount of credits. You will randomly either lose that many credits or gain that many credits.

## blackjack [credits]

`!game blackjack [credits]`, where credits is a number, will start a game of blackjack and bet that amount of credits. The credits are immediately removed from your balance.

`!game bj hit` tells the dealer to deal you one more card.

`!game bj stand` will stand (ending the game).

Blackjack payouts vary depending on your win. Below is the amount of credits you will receive for each ending scenario.

Scenario | Payout
--|--
Loss | 0
Push (draw) | 1 * inital bet (breaks even)
Win | 2 * initial bet
Win with Blackjack | 2.7 * initial bet

## slots [credits]

`!game slots [credits]`, where credits is a number, will spend that many credits and pull a slot machine.

The payout is determined by the 3 icons in the middle row of the display. Icons divided into tiers:

![slots tiers](https://i.imgur.com/j5u6ow9.png)

Based on the combinations of the icons, you will receive one of these payouts. If multiple combinations occur, the machine gives you the highest applicable payout possible. The payout listed is a multiplier, the actual amount paid is your initial bet * payout multiplier, rounded down to the nearest whole credit.

Combination | Payout
--|--
3 of any tier 2 | 20
2 of any tier 3 | 4
3 of any tier 3 | 45
2 of any tier 4 | 5
3 of any tier 4 | 50
2 of the same tier 1 | 1
3 of the same tier 1 | 15
2 of the same tier 2 | 3
3 of the same tier 2 | 40
2 of the same tier 3 | 8
3 of the same tier 3 | 500
2 of the same tier 4 | 10
3 of the same tier 4 | 1000
