# Bank
class BankAccount:

    def __init__(self, owner, balance, is_active=True):
        self.owner = owner
        self.is_active = is_active
        self._balance = 0
        self.balance = balance
        self._history = []

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if not self.is_active:
            raise ValueError("Account is blocked")

        if value < 0:
            raise ValueError("Balance cannot be negative")

        self._balance = value

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")

        self.balance = self.balance + amount
        self._history.append(f"Deposit: {amount}")

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive")

        if amount > self.balance:
            raise ValueError("Insufficient balance")

        self.balance = self.balance - amount
        self._history.append(f"Withdraw: {amount}")

    @property
    def history(self):
        return self._history.copy()

    def __len__(self):
        return len(self._history)

    def __getitem__(self, index):
        return self._history[index]

    def __str__(self):
        return f"Account {self.owner} | Balance: {self.balance}"

    def __repr__(self):
        return f"BankAccount('{self.owner}', {self.balance})"

    def __eq__(self, other):
        if not isinstance(other, BankAccount):
            return NotImplemented
        return self.balance == other.balance

    def __lt__(self, other):
        if not isinstance(other, BankAccount):
            return NotImplemented
        return self.balance < other.balance

    def __gt__(self, other):
        if not isinstance(other, BankAccount):
            return NotImplemented
        return self.balance > other.balance

    def __add__(self, other):
        if not isinstance(other, BankAccount):
            return NotImplemented

        new_owner = self.owner + " & " + other.owner
        new_balance = self.balance + other.balance

        return BankAccount(new_owner, new_balance)

    def __iadd__(self, amount):
        self.deposit(amount)
        return self

    def close_account(self):
        self.is_active = False

    def __float__(self):
        return float(self.balance)

    def __bool__(self):
        return self.is_active and self.balance > 0


def main():

    account = BankAccount("Ali", 5000)

    print("Phase 2: Transaction Tests")

    account.deposit(2000)
    account.withdraw(1000)

    print("Transaction History:", account.history)
    print("Number of Transactions:", len(account))

    print("\nPhase 3: Negative Balance Test")

    try:
        account.balance = -500
    except ValueError as e:
        print("Error:", e)

    print("\nPhase 4: Creating Second Account")

    acc2 = BankAccount("Reza", 3000)
    print(acc2)

    print("\nPhase 5: Comparison Tests")

    print("Equality:", account == acc2)
    print("Greater Than:", account > acc2)

    print("\nPhase 6: Addition Test")

    acc3 = account + acc2
    print(acc3)

    print("\nPhase 7: Closing Account")

    account.close_account()

    try:
        account.deposit(1000)
    except ValueError as e:
        print("Error:", e)

    print("\nPhase 8: Type Conversion Tests")

    print("Float Balance:", float(account))

    if account:
        print("Account is active and has balance")
    else:
        print("Account is inactive or has no balance")


if __name__ == "__main__":
    main()
    
