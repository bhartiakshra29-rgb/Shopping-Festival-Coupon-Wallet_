# Shopping Festival Coupon Wallet (P220)

A console-based C++ Object-Oriented Programming project that
demonstrates how festival coupons can be applied to a shopping bill. The
program uses constant data members, static members, const member
functions, function chaining, and exception handling.

## Project Details

  Item                        Details
  --------------------------- ---------------------------------
  Project ID                  P220
  Project Title               Shopping Festival Coupon Wallet
  Domain                      E-commerce
  Language                    C++
  Application Type            Console-based
  Difficulty                  Medium
  Estimated Completion Time   5--6 hours

## Problem Statement

Manage festival coupons in a shopping checkout system. Each coupon has a
fixed discount value and an expiry month and year. The program tracks
the total number of redeemed coupons using static members. It allows
multiple coupons to be applied in one statement through function
chaining. Const member functions check coupon validity, while exceptions
handle expired, reused, or invalid coupons.

## Project Objectives

-   Create coupon objects with fixed discount values and expiry
    information.
-   Count successful coupon redemptions using a static data member.
-   Apply multiple coupons through function chaining using `this`.
-   Check coupon validity using const member functions.
-   Handle invalid, expired, and already-used coupons with exceptions.
-   Display the original amount, total discount, and final payable
    amount.

## OOP Concepts Used

  -----------------------------------------------------------------------
  Concept                             Use in the Project
  ----------------------------------- -----------------------------------
  Classes and Objects                 `Coupon` and `Wallet` classes model
                                      coupons and the customer's wallet.

  Constructors                        Initialize coupon and wallet
                                      objects.

  Constant Data Members               Keep each coupon's discount and
                                      expiry month/year fixed.

  Static Data Member                  `totalRedemptions` stores the
                                      number of successful redemptions.

  Static Member Function              `showTotalRedemptions()` displays
                                      the redemption count.

  Const Member Function               `isValid()` and `showCheckout()` do
                                      not modify object data.

  Friend Class                        `Wallet` accesses private coupon
                                      details through
                                      `friend class Wallet`.

  `this` Pointer                      `applyCoupon()` returns `*this` to
                                      support chaining.

  Function Chaining                   Multiple `applyCoupon()` calls are
                                      written in one statement.

  Exception Handling                  `try`, `throw`, and `catch` handle
                                      coupon errors.
  -----------------------------------------------------------------------

## Classes

### 1. `Coupon`

Stores the coupon ID, fixed discount, expiry month and year, and whether
the coupon has already been used.

Main members: - `isValid()` --- checks whether the coupon is unused and
has not expired. - `showTotalRedemptions()` --- displays the static
redemption counter.

### 2. `Wallet`

Stores the original shopping amount and accumulated discount.

Main members: - `applyCoupon()` --- validates and applies a coupon,
updates the redemption count, handles exceptions, and returns `*this`. -
`showCheckout()` --- displays the checkout receipt.

## How the Program Works

1.  The user enters the current month and year.
2.  The program validates the entered month and year.
3.  Three coupon objects are created:
    -   `FEST500` --- ₹500 discount
    -   `DIWALI300` --- ₹300 discount
    -   `EXTRA200` --- ₹200 discount
4.  A wallet is created with an original shopping amount of ₹5,000.
5.  The program applies the coupons using function chaining.
6.  Each coupon is checked for expiry and previous use before it is
    applied.
7.  The checkout receipt and total number of successful redemptions are
    displayed.

## Sample Output

For an entered month of `12` and year of `2026`, the output is:

``` text
===== SHOPPING FESTIVAL COUPON WALLET =====
Enter current month (1-12): 12
Enter current year: 2026

Applying Coupons:
FEST500 applied successfully! Discount: Rs. 500
DIWALI300 applied successfully! Discount: Rs. 300
EXTRA200 applied successfully! Discount: Rs. 200

========== CHECKOUT RECEIPT ==========
Original Amount : Rs. 5000
Total Discount  : Rs. 1000
Final Amount    : Rs. 4000
======================================

Total Coupons Redeemed: 3
```

## Requirements

-   A C++ compiler such as GCC or the compiler included with Dev-C++.
-   Dev-C++, Visual Studio Code with a C++ compiler, or another C++ IDE.


### Using GCC

Open a terminal in the folder containing the source file and run:

``` bash
g++ Shopping_Coupon_Wallet.cpp -o Shopping_Coupon_Wallet
./Shopping_Coupon_Wallet
```

On Windows, run the generated executable:

``` bash
Shopping_Coupon_Wallet.exe
```

## Important Notes and Limitations

-   Coupon expiry is checked using month and year only; the program does
    not check an exact day.
-   The three coupons and the shopping amount are predefined in
    `main()`.
-   The redemption counter tracks successful coupon applications during
    the current program run only.
-   A coupon object can be redeemed only once during that run.
-   The program prevents the total discount from exceeding the remaining
    payable amount.

## Expected Deliverable

A working C++ console application that demonstrates coupon validation,
discount application, redemption counting, exception handling, and a
final checkout receipt.

------------------------------------------------------------------------

**Project:** P220 -- Shopping Festival Coupon Wallet\
**Course:** Object Oriented Programming Lab
