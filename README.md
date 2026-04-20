# Account class
class Account:
    def __init__(self, acc_number, balance):
        self.acc_number = acc_number
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        print(f"Amount after deposit: {self.balance}")

    def withdraw(self, amount):
        if self.balance >= amount:
            self.balance -= amount
            print(f"Balance after withdraw: {self.balance}")
        else:
            print("Insufficient funds")

    def display_balance(self):
        return self.balance


# Customer class
class Customer:
    def __init__(self, name, account):
        self.name = name
        self.account = account

    def display_customer(self):
        print("Customer Details:")
        print("Customer Name:", self.name)
        print("Account Number:", self.account.acc_number)
        print("Current Balance:", self.account.balance)


# Bank class
class Bank:
    def __init__(self, name):
        self.name = name
        self.customer = None

    def set_customer(self, customer):
        self.customer = customer

    def display_welcome(self):
        print(f"Welcome to {self.name} Bank")


# Main Program
bank_name = input("Enter Bank Name: ")
bank = Bank(bank_name)

customer_name = input("Enter Customer Name: ")
account_number = input("Enter Account Number: ")
initial_balance = int(input("Enter Initial Balance: "))

account = Account(account_number, initial_balance)
customer = Customer(customer_name, account)

bank.set_customer(customer)
bank.display_welcome()

deposit_amount = int(input("Amount to Deposit: "))
account.deposit(deposit_amount)

withdraw_amount = int(input("Amount to Withdraw: "))
account.withdraw(withdraw_amount)

customer.display_customer()
