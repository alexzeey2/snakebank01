# 💰 FlexBank - Modern Banking Simulator

A professional banking simulation app built with vanilla JavaScript. Experience borrowing, investing, and managing your finances in a sleek, mobile-first interface.

![FlexBank](https://img.shields.io/badge/Status-Live-brightgreen) ![Version](https://img.shields.io/badge/Version-1.0-blue)

## ✨ Features

### 🏦 Core Banking
- **Deposit Money** - Add funds to your account
- **Check Balance** - View your current balance in real-time
- **Transaction History** - Track all your financial activities

### 💵 Borrowing System
- **0% Interest Loans** - Borrow money with zero interest
- **Smart Eligibility** - Must deposit ₦1,000 minimum to unlock borrowing
- **Borrow Limits** - Up to 50% of your deposits (max ₦100,000)
- **One Active Loan** - Repay before taking another loan
- **Flexible Repayment** - Choose 30, 60, 90, or 120-day terms

### 📈 Investment Platform
- **18% Annual Returns** - Industry-leading interest rates
- **Daily Compounding** - Watch your money grow every day
- **Flexible Duration** - Invest for 1 month to 1 year
- **Instant Calculations** - See expected returns before investing
- **Withdraw Anytime** - Access your investments when needed

### 🎨 Design
- **Professional UI** - Inspired by Opay, PalmPay, and modern fintech apps
- **Mobile-First** - Optimized for smartphones and tablets
- **Mature Icons** - Clean SVG icons throughout
- **Smooth Animations** - Delightful user experience
- **Nigerian Naira (₦)** - Local currency support

## 🚀 Quick Start

### Deploy to Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/flexbank)

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/flexbank.git
cd flexbank
```

2. Open `index.html` in your browser:
```bash
# On Mac
open index.html

# On Windows
start index.html

# Or use a local server
python -m http.server 8000
# Then visit http://localhost:8000
```

## 📱 How to Use

### Getting Started
1. **Deposit** - Click "Deposit Money" and add at least ₦1,000
2. **Borrow** - Now you can borrow up to 50% of your deposits
3. **Invest** - Put your money to work at 18% annual returns
4. **Track** - View all your stats on the Account page

### Borrowing Rules
- ✅ Deposit minimum ₦1,000 first
- ✅ Borrow up to 50% of total deposits
- ✅ Maximum loan: ₦100,000
- ✅ Repay active loan before borrowing again
- ✅ Zero interest, zero hidden fees

### Investment Guide
- Choose amount from your available balance
- Select duration (30, 90, 180, or 365 days)
- View expected returns before confirming
- Money grows daily with compound interest
- Withdraw anytime with full earnings

## 🛠️ Technical Details

### Built With
- **HTML5** - Structure
- **CSS3** - Styling with CSS Variables
- **Vanilla JavaScript** - No frameworks needed
- **LocalStorage** - Data persistence
- **SVG Icons** - Professional, scalable icons

### Browser Support
- ✅ Chrome (recommended)
- ✅ Safari
- ✅ Firefox
- ✅ Edge
- ✅ Mobile browsers

## 📊 Data Storage

All data is stored locally in your browser using `localStorage`:
- Account balance
- Loan history
- Investment records
- Total deposits and borrowings

**Note:** Clearing browser data will reset your account.

## 🎯 Key Metrics

| Feature | Specification |
|---------|--------------|
| Minimum Deposit | ₦1,000 |
| Maximum Borrow | ₦100,000 or 50% of deposits |
| Loan Interest | 0% |
| Investment Rate | 18% annually |
| Loan Terms | 30-120 days |
| Investment Terms | 30-365 days |

## 🔄 Account Reset

Need to start fresh?
1. Go to **Account** tab
2. Scroll to bottom
3. Click **Reset Account**
4. Confirm to clear all data

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

Created with ❤️ by Xela

## 🌟 Support

If you like this project, please give it a ⭐️ on GitHub!

---

**Live Demo:** [Coming Soon]

**Need Help?** Open an issue on GitHub
