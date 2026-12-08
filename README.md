<div align="center">

<img src="/screenshots/munafa-pos-banner.svg" alt="Pizza-Cafe-POS animated banner" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=500&size=18&pause=1800&color=EA580C&center=true&vCenter=true&width=640&lines=Fast+order+taking+with+menu+and+cart;Payments%2C+receipts+and+shift+closing;Admin+dashboard+for+complete+control;Works+fully+offline" alt="Typing animation" />

<br/><br/>

![Electron](https://img.shields.io/badge/Electron-2B2E3A?style=for-the-badge&logo=electron&logoColor=9FEAF9)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Mode](https://img.shields.io/badge/Mode-Offline-ea580c?style=flat-square)
![Roles](https://img.shields.io/badge/Roles-Admin%20%7C%20Cashier-16a34a?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20Use-success?style=flat-square)

<br/>

</div>

---

##  Overview

**Munafa-POS** is a desktop Point of Sale application built for Pizza Cafe & Restaurant.

It takes care of everything at the counter, from taking an order to printing the receipt and closing the cashier's shift. It also gives the owner an admin dashboard to manage the menu, staff, customers, suppliers and purchases, all inside one installable app that needs no internet connection.

---

##  Highlights

<table>
  <tr>
    <td align="center" width="25%"><br/><b>Fast Billing</b><br/><sub>Category menu, search and one-tap cart</sub></td>
    <td align="center" width="25%"><br/><b>Flexible Payments</b><br/><sub>Cash, Card, Online, full or partial</sub></td>
    <td align="center" width="25%"><br/><b>Instant Receipts</b><br/><sub>Token number and itemised details</sub></td>
    <td align="center" width="25%"><br/><b>100% Offline</b><br/><sub>No internet needed, local database</sub></td>
  </tr>
  <tr>
    <td align="center"><br/><b>Shift Control</b><br/><sub>Opening cash to closing count</sub></td>
    <td align="center"><br/><b>Role Based</b><br/><sub>Separate Admin and Cashier access</sub></td>
    <td align="center"><br/><b>Back Office</b><br/><sub>Suppliers, purchases and payments</sub></td>
    <td align="center"><br/><b>Business Insight</b><br/><sub>Sales and shift summaries</sub></td>
  </tr>
</table>

---

##  User Roles

| Capability |  Cashier |  Admin |
| --- | :---: | :---: |
| Take orders (menu and cart) | ✅ | ✅ |
| Receive payments and print receipts | ✅ | ✅ |
| Open and close shifts | ✅ | ✅ |
| Manage menu and staff | ❌ | ✅ |
| Customers, suppliers, purchases and payments | ❌ | ✅ |
| Sales reports and shift review | ❌ | ✅ |

---


##  Workflow

```mermaid
flowchart LR
    A[Login] --> B[Open Shift]
    B --> C[Register: Menu and Cart]
    C --> D{Payment}
    D -->|Pay now| E[Charge]
    D -->|Pay later| F[Save Unpaid]
    F --> G[Pending Orders]
    G --> E
    E --> H[Print Receipt]
    H --> I[Close Shift]
```

### Order Status

```mermaid
stateDiagram-v2
    [*] --> Unpaid: Save Unpaid
    [*] --> Paid: Charge in full
    Unpaid --> Partial: Partial payment
    Unpaid --> Paid: Full payment
    Partial --> Paid: Remaining balance received
    Paid --> [*]
```

---

##  Features

###  Cashier

| Feature | Description |
| --- | --- |
| **Register** | Category-wise menu, instant search and one-tap add to cart |
| **Order types** | Dine In (with table selection), Takeaway and Delivery (with customer name and phone) |
| **Discount** | Apply an order-level discount percentage |
| **Pending orders** | Save an order as unpaid and collect payment later |
| **Payments** | Full or partial payment by Cash, Card or Online |
| **Receipts** | Printable receipt with token number, order ID, items and totals |
| **Shifts** | Opening cash, daily summary, expected cash and closing cash count |

###  Admin Dashboard

| Module | Purpose |
| --- | --- |
| Menu Management | Categories, products, prices and stock status |
| Staff & Users | Staff accounts, roles and password reset |
| Sales Reports | Sales and order tracking |
| Shift Management | Review cashier shifts and closing details |
| Customers | Customer details and receivable balances |
| Suppliers | Supplier accounts and payable balances |
| Purchases | Stock purchase records with date and supplier filters |
| Payments | Payments made to suppliers |

---

##  Screenshots

###  Admin|Cashier

<table>
  <tr>
    <td align="center"><b>Login</b><br/><img src="/screenshots/login.png" alt="Login" /></td>
    <td align="center"><b>Register</b><br/><img src="/screenshots/register.png" alt="Register" /></td>
  </tr>
  <tr>
    <td align="center"><b>Pending Orders</b><br/><img src="/screenshots/pending.png" alt="Pending Orders" /></td>
    <td align="center"><b>Receipt</b><br/><img src="/screenshots/receipt.png" alt="Receipt" /></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Shift</b><br/><img src="/screenshots/shift.png" alt="Shift" width="50%" /></td>
  </tr>
</table>

###  Admin

<table>
  <tr>
    <td align="center" colspan="2"><b>Admin Dashboard</b><br/><img src="/screenshots/admindashboard.png" alt="Admin Dashboard" width="70%" /></td>
  </tr>
  <tr>
    <td align="center"><b>Menu Management</b><br/><img src="/screenshots/menumanagement.png" alt="Menu Management" /></td>
    <td align="center"><b>Staff Management</b><br/><img src="/screenshots/staffmanagement.png" alt="Staff Management" /></td>
  </tr>
</table>

<details>
<summary><b>More admin modules</b></summary>

<br/>

<table>
  <tr>
   <tr>
    <td align="center"><b>Customers</b><br/><img src="/screenshots/customer.png" alt="Customers" /></td>
    <td align="center"><b>Suppliers</b><br/><img src="/screenshots/supplier.png" alt="Suppliers" /></td>
  </tr>
  <tr>
    <td align="center"><b>Purchases</b><br/><img src="/screenshots/purchases.png" alt="Purchases" /></td>
    <td align="center"><b>Payments</b><br/><img src="/screenshots/payment.png" alt="Payments" /></td>
  </tr>
</tr>
  <tr>
      <tr>
    <td align="center" colspan="2"><b>Shift Management</b><br/><img src="/screenshots/shiftmanagement.png" alt="Shift Management" width="50%" /></td>
        <tr> <td align="center"><b>Sales Report</b><br/><img src="/screenshots/sales.png" alt="salesreport" /></td></tr>
  </tr>
  </tr>
</table>

</details>

---

##  Architecture

```mermaid
flowchart TB
    subgraph Desktop["Electron Desktop App (main.js)"]
        UI["React Frontend"]
        API["Express Backend"]
        DB[("SQLite Database")]
        UI -->|HTTP requests| API
        API -->|SQL queries| DB
    end
    Cashier(["Cashier"]) --> UI
    Admin(["Admin"]) --> UI
```

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Desktop shell | Electron | Packages the app as a Windows desktop program |
| Frontend | React | Register, payments, shifts and admin screens |
| Backend | Express.js | Local API for orders, payments, users and reports |
| Database | SQLite | Embedded offline storage, no server required |

---

##  Getting Started

**Prerequisites:** [Node.js](https://nodejs.org/) 18 or later and npm.

```bash
# Clone the repository
git clone https://github.com/Halima144/Demo-POS.git
cd Pizza-Cafe-POS

# Install dependencies
npm install

# Run the app
npm start
```

> Check the `scripts` section of `package.json` for the exact run command.

> **Security note:** change the default admin password and PINs from **Admin → Staff & Users** before using the app in production.

---

##  Project Structure

```
Pizza-Cafe-POS/
├── backend/         # Express API and SQLite database
├── frontend/        # React UI
├── screenshots/     # README images
├── main.js          # Electron main process
└── package.json
```

---

##  Roadmap

- [ ] Detailed sales reports with charts and export
- [ ] Kitchen order ticket (KOT) printing
- [ ] Tax and service charge settings
- [ ] Database backup and restore

---

---

## Note

This repository contains a demo version of Munafa POS, created to showcase its features and functionality.

For viewing the actual source code, please contact me:

<p>
  <a href="https://www.linkedin.com/in/syeda-halima-sadia/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:halimasa144@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
<div align="center">


<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ea580c,60:7c2d12,100:1c1410&height=100&section=footer" alt="" width="100%" />

</div>
