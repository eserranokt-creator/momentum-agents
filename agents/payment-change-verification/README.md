# Payment Change Verification Agent

![Payment Scam Check: Hold or pay? Check before money moves](../../images/agents/payment-change-verification.png)

Stops one of the most expensive scams in business: the email, text, or call that says "our bank details changed" or "send this payment now". It tells you to hold or go, walks you through checking it, and gives you a plan if the money already left.

**Good for:** anyone who pays bills, runs payroll, or answers email for someone who does. It works for home buyers wiring a down payment, too.

## If you already sent the money

**Don't set up an agent first.** Call your bank's fraud line now, using the number on your card or in your banking app, and ask them to recall the payment. Then report it at [ic3.gov](https://www.ic3.gov).

## Set it up

1. Create a new Claude Project named "Payment Check".
2. Copy everything in [SKILL.md](SKILL.md) into the project's instructions.
3. Run all three tests in [practice.md](practice.md).
4. Fill in [fill-in-callback-list.md](fill-in-callback-list.md) and add it. **This is the part that protects you,** even if you never open the agent again.

New to this? [GET-STARTED.md](../../GET-STARTED.md) walks through each step.

## Try asking

- "This vendor says they changed banks. Is it real?"
- "An employee emailed me to change their direct deposit. What do I do?"
- "Write a one-page payment rule for my team."

## Credit

Created by [atg06](https://github.com/atg06/security-skills) and shared under the [Apache License 2.0](LICENSE). We changed `SKILL.md` for US small businesses and wrote the other guides. The author isn't connected to Momentum Sessions and hasn't endorsed this version.

This lowers your risk. It can't catch every scam, and it isn't legal advice.
