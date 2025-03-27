## Note
 If you are trying to run this test and it isn't working it could be because the last load test left it in a messed up state. To fix this run the following commands in `rails console`.

```
Bet.delete_all
Wager.delete_all
Session.delete_all
User.delete_all
```

## Before you run the test
make sure you have the server running and you have `jmeter` installed

## To run the Load Test
Load the file "LoadTest.jmx" into Jmeter
If you haven't run the `Create New Users` task yet press the green play button
If you have already run the `Create New Users` task select it and right click on it and disable it. The press the green play button
After this you can check the results by selecting `View Result Tree`. You should see green checkmarks on all tasks relating to `Place Bets`
