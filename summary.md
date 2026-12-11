# Project Summary & Test Cases

Bank Transaction Validator - reads the transaction from the text file, validates against banking rules, updates the balance and gives output.

I faced problem as too many rules are there confusion also came. So, carefully have to see rules write the code according to it. Sometimes error came in between, but I tried again to remove that error.
I used matplotlib here for showing valid and invalid transactions in the form of graph.. 

## Test Case Execution Summary
(Opening Balance = 10000)

### Test Case 1: Normal Input
- Input:
  Deposit,5000
  Withdraw,2000
- Output:
  Line 1: Valid | Balance: 15000
  Line 2: Valid | Balance: 13000
  Valid: 2 | Invalid: 0 | Final balance: 13000

### Test Case 2: Boundary / Minimum Input
- Input:
  Withdraw,10000
- Output:
  Line 1: Valid | Balance: 0
  Valid: 1 | Invalid: 0 | Final balance: 0

### Test Case 3: Invalid Input
- Input:
  Withdraw,20000
  Deposit,-500
  Transfer,100
  Deposit,abc
- Output:
  Line 1: Invalid - insufficient balance
  Line 2: Invalid - amount must be positive
  Line 3: Invalid - unknown type 'Transfer'
  Line 4: Invalid - amount 'abc' is not a number
  Valid: 0 | Invalid: 4 | Final balance: 10000

### Test Case 4: Different Valid Scenario
- Input:
  Deposit,150000
  Deposit,50000
  Withdraw,60000
- Output:
  Line 1: Invalid - exceeds limit of 100000
  Line 2: Valid | Balance: 60000
  Line 3: Valid | Balance: 0
  Valid: 2 | Invalid: 1 | Final balance: 0

### Test Case 5: Full File Execution (Lines 1 to 100)
- Input:
  transactions.txt (Lines 1 to 100, Opening Balance = 10000)
- Output:
  Line 1: Valid | Balance: 15000
  Line 2: Valid | Balance: 13000
  Line 3: Valid | Balance: 3000
  Line 4: Invalid - insufficient balance
  Line 5: Invalid - amount must be positive
  Line 6: Invalid - unknown type 'Transfer'
  Line 7: Invalid - amount 'abc' is not a number
  Line 8: Invalid - exceeds limit of 100000
  Line 9: Valid | Balance: 53000
  Line 10: Invalid - insufficient balance
  Line 11: Valid | Balance: 57500
  Line 12: Valid | Balance: 56000
  Line 13: Valid | Balance: 68000
  Line 14: Valid | Balance: 64500
  Line 15: Invalid - amount must be positive
  Line 16: Invalid - unknown type 'Payment'
  Line 17: Invalid - amount 'xyz' is not a number
  Line 18: Invalid - exceeds limit of 100000
  Line 19: Valid | Balance: 89500
  Line 20: Valid | Balance: 71500
  Line 21: Valid | Balance: 79500
  Line 22: Valid | Balance: 77300
  Line 23: Valid | Balance: 83800
  Line 24: Valid | Balance: 79800
  Line 25: Invalid - amount must be positive
  Line 26: Invalid - unknown type 'Transfer'
  Line 27: Invalid - amount 'hello' is not a number
  Line 28: Invalid - exceeds limit of 100000
  Line 29: Valid | Balance: 109800
  Line 30: Valid | Balance: 84800
  Line 31: Valid | Balance: 94300
  Line 32: Valid | Balance: 92500
  Line 33: Valid | Balance: 99700
  Line 34: Valid | Balance: 96500
  Line 35: Invalid - amount must be positive
  Line 36: Invalid - unknown type 'Refund'
  Line 37: Invalid - amount 'test' is not a number
  Line 38: Invalid - exceeds limit of 100000
  Line 39: Valid | Balance: 136500
  Line 40: Valid | Balance: 101500
  Line 41: Valid | Balance: 107000
  Line 42: Valid | Balance: 105800
  Line 43: Valid | Balance: 114600
  Line 44: Valid | Balance: 111900
  Line 45: Invalid - amount must be positive
  Line 46: Invalid - unknown type 'Send'
  Line 47: Invalid - amount 'bad' is not a number
  Line 48: Invalid - exceeds limit of 100000
  Line 49: Valid | Balance: 131900
  Line 50: Valid | Balance: 116900
  Line 51: Valid | Balance: 127900
  Line 52: Valid | Balance: 125500
  Line 53: Valid | Balance: 131500
  Line 54: Valid | Balance: 129600
  Line 55: Invalid - amount must be positive
  Line 56: Invalid - unknown type 'Credit'
  Line 57: Invalid - amount 'num' is not a number
  Line 58: Invalid - exceeds limit of 100000
  Line 59: Valid | Balance: 161600
  Line 60: Valid | Balance: 133600
  Line 61: Valid | Balance: 141100
  Line 62: Valid | Balance: 139500
  Line 63: Valid | Balance: 148700
  Line 64: Valid | Balance: 144900
  Line 65: Invalid - amount must be positive
  Line 66: Invalid - unknown type 'Debit'
  Line 67: Invalid - amount 'err' is not a number
  Line 68: Invalid - exceeds limit of 100000
  Line 69: Valid | Balance: 166900
  Line 70: Valid | Balance: 147900
  Line 71: Valid | Balance: 154700
  Line 72: Valid | Balance: 153300
  Line 73: Valid | Balance: 161700
  Line 74: Valid | Balance: 158800
  Line 75: Invalid - amount must be positive
  Line 76: Invalid - unknown type 'Wire'
  Line 77: Invalid - amount 'val' is not a number
  Line 78: Invalid - exceeds limit of 100000
  Line 79: Valid | Balance: 186800
  Line 80: Valid | Balance: 165800
  Line 81: Valid | Balance: 171000
  Line 82: Valid | Balance: 169900
  Line 83: Valid | Balance: 177800
  Line 84: Valid | Balance: 175500
  Line 85: Invalid - amount must be positive
  Line 86: Invalid - unknown type 'Cash.450'
  Line 87: Invalid - amount 'data' is not a number
  Line 88: Invalid - exceeds limit of 100000
  Line 89: Valid | Balance: 210500
  Line 90: Valid | Balance: 184500
  Line 91: Valid | Balance: 193100
  Line 92: Valid | Balance: 191400
  Line 93: Valid | Balance: 201900
  Line 94: Valid | Balance: 197700
  Line 95: Invalid - amount must be positive
  Line 96: Invalid - unknown type 'UPI'
  Line 97: Invalid - amount 'text' is not a number
  Line 98: Invalid - exceeds limit of 100000
  Line 99: Valid | Balance: 215700
  Line 100: Valid | Balance: 203700
  Valid: 47 | Invalid: 53 | Final balance: 203700
