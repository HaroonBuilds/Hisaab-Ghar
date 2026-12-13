# Hisaab Ghar: MVP Plan

## What is Hisaab Ghar?
Hisaab Ghar ("Account House") is a web app that keeps records for hawala money transfers from Dubai to Pakistan.

Today, the people who run this work keep their records in a paper register and send slips on WhatsApp. This causes mistakes and fraud, for example, the same slip can be used to collect money twice. Hisaab Ghar puts all records in one safe place so that every transfer can be paid only once, and the owner can see the full picture at any time.

## How the work happens today
1. A customer in Dubai gives money (in dirhams) to the Dubai agent, called the **owner**.
2. The owner writes down the customer's name, the date, the amount, and the name and phone number of the person who will receive the money in Pakistan.
3. The owner writes a paper slip (called a *parchi*). It shows two numbers: the dirhams the customer paid, and the rupees the receiver will get.
4. The slip is sent on WhatsApp to the customer's relative and also to a Pakistan agent.
5. The receiver goes to a Pakistan agent, who checks the slip and pays the money.
6. The agent takes the receiver's ID information and sends it to the owner.
7. Every night, the agent sends the owner a list of the people who were paid that day.

## Who uses the app
- **Owner (in Dubai):** The main user. Owns all the records.
- **Pakistan agent:** Pays the receivers. One or many agents can work for one owner. Agents are paid a fixed salary, so the app does not track commission.

## Goal of the MVP
MVP means "Minimum Viable Product": the smallest version of the app that can really be used for real work.

**The MVP is ready when the owner and agents can run a full working day using only this app instead of the register and WhatsApp slips.**

## MVP features
Each feature is written as: *"As a [user], I want to [do something] so that [reason]."*

1. **Login:** As an owner or an agent, I want to log in so that I only see what I need. Only the owner can create agent accounts.
2. **Rate:** As the owner, I want to set the current rate so that rupees are worked out automatically. The app keeps a history of every rate change.
3. **Create a transfer:** As the owner, I want to enter a transfer (who paid, date, dirhams, receiver's name and phone) so that the rupees are calculated and the transfer gets its own unique token.
4. **Find a transfer and record a payment:** As an agent, I want to find a transfer by its token or the receiver's phone number and record a payment (amount paid, the receiver's real name, ID number) so that the app shows how much is left and does not let me pay more than that.
5. **Money given to agents:** As the owner, I want to record how much money I gave to each agent so that I always know how much cash each agent should be holding.
6. **Reports:** As the owner, I want a daily report (how many people were paid, with their names and ID numbers) and a monthly report (how many transactions were done) so that I can check the work.

## Decisions already made
- The owner sets one rate. Each transfer saves the rate it was created with, so later rate changes do not change old transfers.
- A transfer is never deleted. It can only be **cancelled**, with a reason. A transfer cannot be cancelled after a payment has been made.
- A payment can never be edited or deleted. If there is a mistake, a new correcting entry is added.
- A large transfer can be paid in parts (partial payments). The app always shows how much is left.
- Agents cannot see a list of all transfers. They can only search by token or receiver's phone number.
- Every payment must include an ID number (13 digits, checked by the app). ID card photos are not stored.
- Version 1 works online only.

## Rules for money in the code
- Store money as whole numbers in the smallest unit (for example fils for dirhams), never as decimals.
- Every record stores who created it and when.
- Nothing is deleted or overwritten. History is always kept.

## Not in the MVP (for later)
- Offline mode (planned for version 2)
- Sending tokens automatically by WhatsApp or SMS
- Storing ID card photos
- Charts, and Excel or PDF export
- Mobile app
- Multiple operators on one system
- Urdu language interface
- Login with a one-time code (OTP)

## Open questions
- Is the rate the same for every customer on a given day, or can it differ for some customers? (To confirm with the operator.)
- About how many Pakistan agents will use the system?

## Words used in this project
| Word | Meaning |
|---|---|
| Hawala | An informal way of sending money where it is paid out locally instead of being transferred between banks |
| Parchi | The paper slip given to the customer as proof of the transfer |
| Owner | The Dubai-side person who owns the records |
| Agent | The Pakistan-side person who pays the receiver |
| Token | A unique code that identifies one transfer |
| Rate | How many rupees are given for one dirham |
