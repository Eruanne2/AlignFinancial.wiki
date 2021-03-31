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
        accountType: "checking",
        userId: 7,
        external: false,
        interest_rate: .15,
        balance: 427.88,
        transfer_ids: [2]
      },
      837426: {
        id: 837426,
        accountType: "checking",
        userId: 12,
        external: false,
        interest_rate: .15,
        balance: 1,032.06,
        transfer_ids: [1]
      },
      219006: {
        id: 219006,
        accountType: "savings",
        userId: 12,
        external: false,
        interest_rate: 1.3,
        balance: 17,843.12,
        transfer_ids: [1]
      },
        219006: {
        id: 515,
        accountType: "checking",
        userId: 7,
        external: true,
        interest_rate: null,
        balance: null,
        transfer_ids: [2]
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
    loading: false,
    modal: false,
    nightMode: true
  },
  errors: {
    login: ["The username and password you entered isn't valid. Try again."],
    transferForm: ["Please enter an amount."],
    linkAcctForm: [`There are ${errors[linkAcctForm].length-1} errors in the form you submitted.`, "Select an account type.", "Enter a valid routingnumber.", "Enter an account number.", "The account numbers you entered don’t match. Try again."],
    newAcctForm: ["Select an account type.", "Make a selection to continue."]
  },
  session: { currentUserId: 25 }
}


```