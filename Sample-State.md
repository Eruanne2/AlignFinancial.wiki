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
        phone: "440-723-9487",
        accountIds: [849274]
      },
      12: {
        id: 12,
        username: "sallyanne",
        fname: "Sally",
        lname: "Brennack",
        email: "sallyanne@example.com",
        address: "",
        phone: "",
        accountIds: [837426, 219006]
      }
    },
    accounts: {
      849274: {
        id: 849274,
        accountType: "money market",
        userId: 7,
        external: false,
        interestRate: .8,
        balance: 427.88,
        transferIds: [2]
      },
      837426: {
        id: 837426,
        accountType: "checking",
        userId: 12,
        external: false,
        interestRate: .15,
        balance: 1,032.06,
        transferIds: [1]
      },
      219006: {
        id: 219006,
        accountType: "savings",
        userId: 12,
        external: false,
        interestRate: 1.3,
        balance: 17,843.12,
        transferIds: [1]
      },
        219006: {
        id: 515,
        accountType: "checking",
        userId: 7,
        external: true,
        interestRate: null,
        balance: null,
        transferIds: [2]
      }
    },
    transfers: {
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
        memo: "Transfer cash deposit from local account"
      }
    }
  },
  ui: {
    sidebar: true,
    loading: false,
    nightMode: true,
    accessibleView: false
  },
  errors: {
    login: ["The username and password you entered isn't valid. Try again."],
    transferForm: ["Please enter an amount."],
    linkAcctForm: [`There are ${errors[linkAcctForm].length-1} errors in the form you submitted.`, "Select an account type.", "Enter a valid routingnumber.", "Enter an account number.", "The account numbers you entered don’t match. Try again."],
    newAcctForm: ["Select an account type.", "Make a selection to continue."]
  },
  session: { id: 25 }
}


```