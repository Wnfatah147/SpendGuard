SpendGuard — Rule-Based Budget & Daily Allowance Helper for Students
Course: ICT602 Mobile Technology and Development
Assessment: Individual Assignment (Open Theme Mobile Utility Application — Financial Health & Budgeting)
Platform: Native Android (Kotlin, Minimum SDK API 24)
1. Overview & Problem Statement
Students and young adults receiving monthly allowances or limited stipends often struggle to pace their daily expenses, frequently overspending during the first few weeks of the month and experiencing financial stress before the next disbursement.
SpendGuard solves this problem by accepting a user's total monthly budget, fixed committed expenses (e.g., rent, bills, subscriptions), remaining days in the period, and desired spending pace mode. It applies transparent, rule-based calculations to determine a safe daily allowance, net spendable pool, budget health classification, and actionable financial guidance.
2. Key Features & Rubric Alignment
•
Flexible Input Controls (TextInputEditText, Spinner): Allows students to enter numerical monthly budget, fixed bills, remaining period days (1–31), and select spending pace strategies (Conservative, Balanced, Flexible).
•
Rule-Based Calculation Engine (BudgetCalculator in BudgetEngine.kt):
i.
Net Spendable Pool Calculation: Computes available pool $\text{NetSpendable} = \max(0, \text{MonthlyBudget} - \text{FixedExpenses})$.
ii.
Daily Allowance Pacing: Calculates safe daily limit $\text{SafeDaily} = \frac{\text{NetSpendable}}{\text{DaysRemaining}} \times \text{PaceFactor}$, where $\text{Conservative} = 0.85$, $\text{Balanced} = 1.00$, and $\text{Flexible} = 1.10$.
iii.
Health Tier & Guidance: Classifies financial status into Over-Committed / Deficit ($\text{RawNet} \le 0$), Healthy Daily Buffer ($\ge \text{RM } 35$), Moderate / Watch Pace ($\ge \text{RM } 15$), or Tight Daily Limit ($< \text{RM } 15$) with customized actionable advice.
•
Input Validation & Crash Prevention: Rejects empty values, non-numeric inputs, negative amounts, out-of-range days (1–31), or out-of-range budgets ($>\text{RM } 100,000$) with inline error messages.
•
Multi-Activity Mobile Navigation:
◦
Main Activity: Interactive input form, rule-based calculation results card, share trigger, and navigation buttons.
◦
Saved Result Activity: Retrieves and displays the latest saved budget calculation plan automatically via SharedPreferences (BudgetStorage).
◦
About Activity: Displays student identity details, course metadata, utility disclaimer, and clickable GitHub repository link.
•
Privacy-Safe Sharing (Intent.ACTION_SEND): Shares a formatted text summary of the calculated budget plan without exposing personal credentials or device data.
3. Setup & Installation Instructions
1.
Prerequisites:
◦
Android Studio (Ladybug / Meerkat or newer)
◦
JDK 17+
◦
Android SDK with Minimum API 24 (Android 7.0) and Target API 35
2.
Clone the Repository:
git clone https://github.com/YOUR_USERNAME/SpendGuard.git
3.
Open & Sync in Android Studio:
◦
Launch Android Studio and select Open, then navigate to the cloned SpendGuard folder.
◦
Allow Gradle to download dependencies and complete project sync.
4.
Run the Application:
◦
Connect an Android device via USB Debugging or start an Android Virtual Device (AVD) emulator (API 24+).
◦
Click Run (▶) in the toolbar.
4. Known Limitations
•
Local-Only Persistence: Budget records are saved locally using SharedPreferences; uninstalling the app clears saved data and there is no cross-device cloud sync.
•
Utility Estimates Only: Safe daily allowance and health tiers are rule-based educational estimates for general budgeting and do not replace professional financial advice.
•
Single Active Plan: BudgetStorage holds the most recently calculated budget plan summary.
5. Author & Academic Details
•
Student Name: WAN ABDUL FATAH B. WAN MARZUKI
•
Student Number: 2025228536
•
Group: T5CS2703B1
•
Programme Code: CS270
•
Course: ICT602 Mobile Technology and Development
