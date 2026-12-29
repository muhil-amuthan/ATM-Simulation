# ATM Simulation

Create an account, sign in with a PIN and make transactions from a Java console. Each successful deposit or withdrawal prints a timestamped receipt with the remaining balance.

[Java source](ATMSimulation.java) · [Browser demo source](demo/index.html) · [Portfolio](https://muhil-dev.vercel.app/)

## Run the console version

Install a JDK (8 or later) and run these commands in a terminal.

```bash
git clone https://github.com/muhil-amuthan/ATM-Simulation.git
cd ATM-Simulation
javac -encoding UTF-8 ATMSimulation.java
java ATMSimulation
```

To try the separate JavaScript demo without a JDK, open `demo/index.html` in a browser after cloning. The demo uses a sample account and keeps its own state.

## Try a transaction

Use fictional details only. Enter numbers without a currency symbol.

1. Choose **Create Account**. Enter a name, account number, four-digit PIN and an initial deposit of `5000`.
2. Choose **Insert Card (Login)** and enter the same account number and PIN.
3. Withdraw `1200`, then deposit `500`. **Balance Inquiry** should show ₹4,300.
4. Try a withdrawal of `5000`. Check that the program rejects it and the balance stays at ₹4,300.
5. Change the PIN, remove the card and sign in again with the new PIN.

## How the simulation works

`ATMSimulation` reads menu choices and keeps accounts in an `ArrayList`. `BankAccount` handles the balance, PIN changes, withdrawal checks and receipt output.

- Closing the Java process clears the accounts. The console displays PIN input and reads it as an integer.
- The withdrawal cap is ₹100,000. The counter starts at ₹100 for a new account and resets to zero when the card is removed. The program does not track calendar days.
- The exercise uses `double` for amounts. A banking application would need exact decimal arithmetic, durable storage and secure authentication.

## Further work

Possible extensions include masked PIN entry, persistent accounts, transfers, transaction history and a Java desktop interface. [Issues and contributions](https://github.com/muhil-amuthan/ATM-Simulation/issues) are welcome.

## Author and license

[Muhil Amuthan M](https://github.com/muhil-amuthan) · [Portfolio](https://muhil-dev.vercel.app/)  
Electronics and Communication Engineering · V.S.B. Engineering College

MIT license.
