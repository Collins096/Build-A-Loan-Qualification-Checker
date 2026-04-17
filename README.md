# 🏦 Loan Eligibility Checker (JavaScript)

## 📌 Description

This project is a simple JavaScript program that determines which loans a user qualifies for based on their **annual income** and **credit score**.

The program checks eligibility for:

* Duplex loan
* Condo loan
* Car loan

---

## 🚀 Features

* Evaluates multiple loan types
* Uses conditional logic (`if...else if...else`)
* Returns clear eligibility messages
* Beginner-friendly and easy to understand

---

## 🛠️ Technologies Used

* JavaScript (ES6)

---

## 📂 Project Structure

```
loan-checker/
│── index.js
│── README.md
```

---

## 🧠 How It Works

1. Define minimum income and credit score requirements for each loan type
2. Compare user input (income & credit score) against these requirements
3. Return a message based on the highest loan the user qualifies for

---

## 💻 Code

```javascript
const minIncomeForDuplex = 60000;
const minCreditScoreForDuplex = 700;

const minIncomeForCondo = 45000;
const minCreditScoreForCondo = 680;

const minIncomeForCar = 30000;
const minCreditScoreForCar = 650;

function getLoanMessage(annualIncome, creditScore) {
  if (creditScore >= minCreditScoreForDuplex && annualIncome >= minIncomeForDuplex) {
    return "You qualify for a duplex, condo, and car loan.";
    
  } else if (annualIncome >= minIncomeForCondo && creditScore >= minCreditScoreForCondo) {
    return "You qualify for a condo and car loan.";
    
  } else if (annualIncome >= minIncomeForCar && creditScore >= minCreditScoreForCar) {
    return "You qualify for a car loan.";
    
  } else {
    return "You don't qualify for any loans.";
  }
}

// Example usage
console.log(getLoanMessage(75000, 720));
console.log(getLoanMessage(50000, 690));
console.log(getLoanMessage(32000, 660));
console.log(getLoanMessage(20000, 600));
```

---

## 📊 Example Outputs

| Income | Credit Score | Result                      |
| ------ | ------------ | --------------------------- |
| 75000  | 720          | Duplex, condo, and car loan |
| 50000  | 690          | Condo and car loan          |
| 32000  | 660          | Car loan                    |
| 20000  | 600          | No loan                     |

---

## ⚠️ Limitations

* No input validation (assumes valid numbers)
* Does not handle edge cases (e.g., negative values)

---

## 📈 Future Improvements

* Add input validation
* Build a user interface (HTML/CSS)
* Convert into a web app
* Add unit tests

---

## 👨‍💻 Author

Collins Mwangi

---

## 📜 License

This project is open-source and free to use.
