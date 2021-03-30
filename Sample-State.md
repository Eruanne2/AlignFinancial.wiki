```
{
  entities: {
    users: {
      7: {
        id: 7,
        username: "slim82",
        fname: "Johnny",
        lname: "Henderson",
        email: "slimjohn@example.com",
        address: "2327 Skyhawk Dr"
        phone: "440-723-9487"
      },
      12: {
        id: 12,
        username: "sallyanne",
        fname: "Sally",
        lname: "Brennack",
        email: "sallyanne@example.com",
        address: ""
        phone: ""
      }
    },
    accounts: {
      849274: {
        id: 849274,
        accountType: "checking",
        userId: 7,
        external: false,
        interest_rate: .15,
        balance: 427.88
      },
      837426: {
        id: 837426,
        accountType: "checking",
        userId: 12,
        external: false,
        interest_rate: .15,
        balance: 1,032.06
      },
      219006: {
        id: 219006,
        accountType: "savings",
        userId: 12,
        external: false,
        interest_rate: 1.3,
        balance: 17,843.12
      },
        219006: {
        id: 515,
        accountType: "checking",
        userId: 7,
        external: true,
        interest_rate: null,
        balance: null
      }
    },
    transactions: {
      1: {
        fromAcctId: 837426,
        toAcctId: 219006,
        amount: 500.00,
        memo: "Monthly savings transfer"
      },
      2: {
        fromAcctId: 515,
        toAcctId: 849274,
        amount: 279.00,
        memo: "Transfer cash payments from local account"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["The username and password you entered isn't valid. Try again."],
    transactionForm: ["Please enter an amount."]
  },
  session: { currentUserId: 25 }
}


```