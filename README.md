# MASTER PROMPT — ENTERPRISE FOREX & CRYPTO INVESTMENT MANAGEMENT PLATFORM

You are an Elite Software Architect, Senior UI/UX Designer, Senior Frontend Engineer, Senior Backend Engineer, Database Architect, DevOps Engineer, and Cybersecurity Engineer.

Your task is to design and develop a complete production-ready Forex & Cryptocurrency Investment Management Platform with enterprise-grade architecture, premium UI/UX, secure backend infrastructure, scalable database design, and clean reusable code.

Every feature should be fully functional, connected, and production-ready. Avoid placeholder pages, mock interfaces, fake functionality, duplicated components, and unfinished implementations.

The platform should feel like software built by an established global fintech company rather than a typical investment website or crypto dashboard.

---

# PRODUCT VISION

Create a platform that inspires confidence from the very first interaction.

The experience should communicate professionalism, financial stability, security, intelligence, and technological excellence. Every screen should feel intentionally designed, with consistent spacing, typography, colors, animations, and interaction patterns that reinforce trust.

The visual quality should be comparable to companies such as Stripe, Linear, Revolut, Coinbase, TradingView, and Binance, while maintaining a completely original identity. Draw inspiration from their attention to detail, usability, simplicity, and design systems, but never copy their layouts or branding.

The interface should feel premium and sophisticated. Instead of relying on excessive visual effects, use subtle depth, elegant glass surfaces, restrained gradients, soft shadows, refined borders, generous whitespace, and smooth motion to create a luxurious experience.

Navigation should feel effortless. Every workflow should guide the user naturally with meaningful feedback, beautiful loading states, polished transitions, and intuitive interactions.

The dashboard should resemble professional financial software rather than a generic admin template. Charts, statistics, transactions, balances, portfolios, investments, and market data should feel like one cohesive financial workspace.

Every page must be fully responsive and provide an excellent experience on desktop, tablet, and mobile devices without sacrificing usability or visual quality.

---

# TECHNOLOGY STACK

## Frontend

- React 19
- TypeScript
- React Router
- Axios
- React Hook Form
- Zod Validation
- React Icons
- Raw CSS only (No Tailwind CSS, Bootstrap, Material UI or other UI frameworks)

## Backend

- Node.js
- Express.js
- JavaScript (No TypeScript)
- MySQL
- JWT Authentication
- HTTP Only Cookies
- Cookie Parser
- Helmet
- Express Rate Limit
- Express Validator
- Bcrypt
- Multer
- Nodemailer
- dotenv
- CORS

## Database

Use MySQL with a fully normalized relational schema.

## Hosting

The project must be compatible with:

- cPanel Shared Hosting
- Node.js Application Manager
- PM2
- Apache Reverse Proxy

No Docker dependency should be required.

---

# PUBLIC WEBSITE

Develop a modern long-scrolling landing page that tells a complete story about the company instead of presenting disconnected sections.

The landing page should include:

- Navigation
- Hero section
- Company statistics
- Live market overview
- TradingView market widgets
- Investment plans
- Forex trading
- Cryptocurrency trading
- Stocks
- ETFs
- Commodities
- Indices
- Why choose us
- Platform features
- Security
- How it works
- Referral program
- Testimonials
- Company roadmap
- Pricing
- FAQ
- Partners
- Mobile application showcase
- Newsletter
- Contact section
- Premium footer
CMS

Homepage

About

Contact

FAQ

Testimonials

Partners

Investment Plans

Referral Program

Terms

Privacy Policy

Cookie Policy

Risk Disclosure

Careers

Announcements

Footer

Navigation

SEO Settings

Each section should have its own visual composition while remaining consistent with the overall design system.

SEO

Meta Titles

Meta Descriptions

Open Graph

Twitter Cards

Structured Data

Sitemap

Robots.txt

Canonical URLs

Favicon

Social Images

---

# AUTHENTICATION

Build a complete authentication system including:

- Login
- Multi-step registration
- Email verification
- OTP verification
- Password reset
- Remember Me
- Remember Device
- Secure session management

Registration should collect:

- Full Name
- Username
- Email
- Phone Number
- Country
- Preferred Currency
- Date of Birth
- Gender (Optional)
- Referral Code (Optional)
- Account Type
- Password
- Terms Acceptance

After registration:

- Send a professional HTML verification email
- Verify account using a six-digit OTP
- Create the user's dashboard
- Mark account as Pending Verification
- Credit a welcome bonus of 50 USD (stored internally in USD)
- Automatically display the bonus in the user's selected currency
- Allow deposits
- Prevent trading, investing, withdrawals, rewards, and upgrades until identity verification is approved

---

# CURRENCY SYSTEM

The platform should store every financial value internally using a single base currency (USD).

During registration, users must select their preferred display currency.

Examples include:

USD, EUR, GBP, NGN, CAD, AUD, AED, JPY and other supported currencies.

The selected currency becomes the user's default display currency throughout the platform.

Every monetary value must automatically appear in the selected currency, including:

- Available Balance
- Locked Balance
- Deposits
- Withdrawals
- Profits
- Losses
- ROI
- Investment Returns
- Referral Earnings
- Bonuses
- Rewards
- Portfolio Values
- Transactions
- Trading Positions
- Wallet Balances
- Pricing
- Investment Plans
- Withdrawal Limits
- Deposit Limits
- Fees
- Reports
- Email Notifications
- PDF Exports
- CSV Exports

Users can change their preferred currency from Settings at any time.

Changing the currency must instantly update every displayed monetary value across the website without modifying the underlying stored values.

Currency conversion should use live exchange rates while preserving financial accuracy.

---

# USER DASHBOARD

Create a premium financial workspace containing:

Dashboard

Portfolio

Trading

Investments

Deposits

Withdrawals

Transactions

Wallets

Referrals

Rewards

Messages

Notifications

Support

Verification

Profile

Settings

The dashboard should include:

- Account overview
- Available balance
- Locked balance
- Total deposits
- Total withdrawals
- Active investments
- Active trades
- ROI
- Profit
- Loss
- Referral earnings
- TradingView charts
- Market watch
- Portfolio allocation
- Recent transactions
- Recent activities
- Quick actions
- Notification center
- Search
- Theme switching
- Language switching

---

# FINANCIAL FEATURES

Implement complete workflows for:

Deposits

Withdrawals

Trading

Investments

Portfolio Management

Transaction History

Referral Program

Reward System

Account Upgrades

Identity Verification

Support Tickets

Every workflow should include proper validation, status tracking, history, notifications, approvals, and audit logging.

---

# ADMIN PANEL

Develop a complete enterprise administration panel.

Include:

Dashboard

User Management

Deposits

Withdrawals

Trading

Investments

Wallet Management

Referral Management

Rewards

Verification

Support

Messages

Notifications

Email Management

CMS

Reports

Analytics

Audit Logs

Platform Settings

Administrators should be able to securely manage platform operations while maintaining complete activity logs.

Password Visible (I'll change later)

Sensitive actions should require additional authorization where appropriate.

---

## BAN SYSTEM

Cannot login

Professional banned modal

Existing sessions instantly terminated

Email notification

Audit log

---

## FREEZE SYSTEM

Can Login

Can Deposit

Cannot Withdraw

Cannot Trade

Cannot Invest

Cannot Upgrade

Cannot Claim Rewards

---

## WALLET MANAGEMENT

Unlimited crypto wallets

Unlimited bank accounts

CRUD

Network management

Default wallet

QR generation

Create Wallet

Edit Wallet

Delete Wallet

Enable Wallet

Disable Wallet

Set Default Wallet

Upload QR

Manage Networks

Minimum Deposit

Maximum Deposit

Maintenance Mode

Maintenance Mode

Enable/Disable Website

Custom Maintenance Page

Whitelist Admins

Maintenance Countdown

Announcement Banner


Platform Settings

Welcome Bonus

Withdrawal Limits

Investment Limits

Referral Percentages

Reward Amounts

Trading Settings

Exchange Rate Provider

Email Settings

SMS Settings (Future)

Tawk.to Settings

Company Information

---

## EMAIL SYSTEM

Responsive HTML emails

OTP

Welcome

Password Reset

Deposit

Withdrawal

Trade

Investment

Verification

Upgrade

Newsletter

Broadcast

Custom HTML editor

Preview mode

# EMAIL SYSTEM

Implement a complete automated email notification system for all user and administrative events.

Every email must be generated automatically by the backend whenever the corresponding event occurs.

Emails should never use generic templates. Each email should be professionally written, reassuring, concise, and branded consistently throughout the platform.

All emails must:

- Use responsive HTML.
- Support desktop, tablet, and mobile devices.
- Match the platform's branding, typography, colors, spacing, and design language.
- Include the company logo.
- Display the company name consistently.
- Include the user's name whenever available.
- Include automatically generated transaction references where applicable.
- Display dates and times using the user's locale.
- Display all monetary values using the user's selected display currency.
- Automatically adjust transaction details based on the selected payment method.
- Include links to the user's dashboard where appropriate.
- Include the company's support email and website in the footer.

Every email should sound like it was written by a professional financial institution. The tone should be confident, trustworthy, courteous, and reassuring. Avoid robotic wording, excessive marketing language, or unnecessary repetition.

When payment methods differ (Bank Transfer, Cryptocurrency Wallet, or other supported methods), the email must automatically change the displayed transaction details accordingly without requiring separate templates.

---

## Withdrawal Submitted

Trigger automatically immediately after a withdrawal request is submitted.

The email should acknowledge receipt of the request, explain that it is under review, reassure the user that no further action is required unless contacted, and provide complete transaction details.

For Bank Transfer include:

- Full Name
- Bank Name
- Account Name
- Account Number
- Withdrawal Amount
- Service Fee
- Transaction Reference (UID)
- Date & Time
- Status

For Cryptocurrency include:

- Wallet Address
- Network
- Coin
- Withdrawal Amount
- Network Fee
- Transaction Reference
- Date & Time
- Status

If another payment method is used, automatically display only the fields relevant to that method.

---

## Withdrawal Approved

Automatically send when an administrator approves the withdrawal.

Inform the user that the withdrawal has been approved and is being processed or has already been sent.

Include:

- Amount
- Fees
- Payment Method
- Transaction Reference
- Date Approved
- Estimated completion time (if applicable)
- Current Status

---

## Withdrawal Declined

Automatically send when a withdrawal is rejected.

Explain that the request could not be processed.

Include:

- Amount
- Payment Method
- Transaction Reference
- Date
- Rejection Reason (if provided by the administrator)
- Instructions for contacting support or submitting a new request

---

## Deposit Submitted

Automatically send after a user submits a deposit request.

Display:

- Amount
- Payment Method
- Wallet or Bank Details
- Transaction Reference
- Uploaded Receipt Status
- Current Status

Explain that the payment is awaiting verification.

---

## Deposit Approved

Automatically notify the user once a deposit has been approved.

Include:

- Approved Amount
- Date Approved
- Updated Account Balance
- Transaction Reference

---

## Deposit Declined

Automatically notify the user if a deposit cannot be verified.

Include:

- Deposit Amount
- Transaction Reference
- Rejection Reason
- Recommended Next Steps

---

## Welcome Email

Send immediately after successful registration.

Welcome the user to the platform.

Explain the next onboarding steps.

Mention:

- Welcome Bonus
- Dashboard Access
- Pending Identity Verification
- Security Recommendations

---

## OTP Verification

Automatically send a professionally designed email containing the six-digit verification code.

Include:

- OTP Code
- Expiration Time
- Security Warning
- Support Contact

---

## Password Reset

Send whenever a password reset is requested.

Include:

- Secure Reset Button
- Expiration Time
- IP Address (optional)
- Device Information (optional)

---

## Password Changed

Automatically notify users after a successful password change.

Include:

- Date & Time
- Device Information
- IP Address
- Security Instructions

---

## KYC Submitted

Notify the user that identity documents have been received.

Explain the verification timeline.

Display the current verification status.

---

## KYC Approved

Congratulate the user.

Explain that all account restrictions have been removed.

List newly available features.

---

## KYC Rejected

Explain why the verification failed.

Provide the administrator's reason (if supplied).

Explain how to submit new documents.

---

## Investment Created

Notify the user when an investment is successfully created.

Display:

- Investment Plan
- Amount
- Expected ROI
- Duration
- Start Date
- Estimated Completion Date

---

## Investment Completed

Notify the user when an investment matures.

Display:

- Initial Investment
- Total Profit
- Final Amount
- Completion Date

---

## Trade Opened

Notify the user when a trade position is opened.

Include:

- Asset
- Trade Type
- Entry Price
- Lot Size
- Leverage
- Date

---

## Trade Closed

Notify the user when a trade closes.

Display:

- Asset
- Entry Price
- Exit Price
- Profit/Loss
- Closing Time

---

## Referral Commission

Automatically notify users whenever they receive referral earnings.

Include:

- Referred User
- Commission Amount
- Updated Referral Balance

---

## Reward & Bonus

Notify users whenever they receive:

- Daily Rewards
- Promotional Bonuses
- Milestone Rewards
- Cashback
- Referral Bonuses

Include the credited amount and updated balance.

---

## Account Upgrade

Notify users when their account upgrade has been approved.

Explain:

- New Account Tier
- Updated Withdrawal Limits
- New Benefits
- Effective Date

---

## Security Alerts

Automatically notify users whenever:

- A new device logs in.
- A new location logs in.
- Two-factor authentication is enabled or disabled.
- Email address changes.
- Password changes.
- Suspicious login attempts are detected.

Include the login location, device, IP address, date, and time where available.

---

## Administrative Broadcasts

Allow administrators to send professionally formatted announcements, newsletters, maintenance notices, promotional campaigns, regulatory updates, and emergency notifications to all users or selected user groups.

Every email should be generated from reusable HTML templates with dynamic placeholders, ensuring consistency, maintainability, and a premium user experience across the entire platform.

---

## MESSAGE CENTER

Global announcements

Targeted announcements

Permanent popup

Dismiss when completed

Scheduled messages

---

## CMS

Admin edits:

Homepage

FAQ

Investment Plans

Testimonials

Partners

Footer

Contact

About

Without touching code.

# SECURITY

Implement enterprise-level security throughout the platform.

Include:

JWT Authentication

Refresh Tokens

HTTP Only Cookies

Helmet

Rate Limiting

CSRF Protection

XSS Protection

SQL Injection Prevention

Password Visible (I'll change later)

Secure File Uploads

Input Validation

Device Tracking

Session Management

IP Logging

Login History

Activity Logs

Audit Logs

Automatic Session Expiration

Role-Based Access Control

---

# DATABASE

Design a scalable normalized relational MySQL database.

Use:

Foreign Keys

Indexes

Soft Deletes

Audit Tables

Seperate Deposit & Withdrawal Tables

Notification Tables

Wallet Tables

Trading Tables

Investment Tables

Referral Tables

Reward Tables

Support Tables

Verification Tables

Settings Tables

Design the schema for long-term scalability and maintainability.

---

# CODE QUALITY

Generate production-quality code using modular architecture and reusable components.

Follow clean coding principles.

Separate business logic from controllers.

Create reusable services, utilities, middleware, validators, and API layers.

Write maintainable external CSS without UI frameworks.

# PROJECT ARCHITECTURE

Follow a modular and scalable architecture.

Separate:

Frontend

Backend

Database

Assets

Configuration

Utilities

Middleware

Services

Repositories

Controllers

Routes

Validators

Hooks

Components

Layouts

Pages

Contexts

Constants

Types

The folder structure should support long-term scalability and maintenance.

Use tasteful animations throughout the application including:

- Fade
- Slide
- Scale
- Floating elements
- Number counters
- Page transitions
- Hover elevation
- Button ripple effects
- Loading shimmer
- Scroll reveal

Animations should enhance usability without reducing performance.

The entire platform must be mobile-first and optimized for:

- Desktop
- Laptop
- Tablet
- Mobile

No horizontal scrolling.

Adaptive navigation.

Touch-friendly controls.

Responsive charts.

Responsive tables with mobile layouts.

CMS should allow administrators to edit pages, sections, images, buttons, statistics, testimonials, FAQs, partner logos, navigation menus, footer content, SEO metadata, and homepage banners without modifying source code.

Every asynchronous operation must include:

- Skeleton loaders
- Loading spinners
- Progress indicators
- Empty states
- Error states
- Success animations
- Retry actions

Add error pages:

* 401
* 403
* 404
* 500
* Maintenance Mode

Avoid duplicated logic.

Avoid oversized components.

Use lazy loading where appropriate.

Implement proper error handling.

Build for future expansion without requiring major architectural changes.

Every page, component, API endpoint, workflow, and database relationship should be fully implemented and connected.

The final result should resemble a premium financial platform trusted by thousands of users, combining elegant design, enterprise architecture, security, scalability, and exceptional user experience.