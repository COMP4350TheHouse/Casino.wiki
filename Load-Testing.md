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
