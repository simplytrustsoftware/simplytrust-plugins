---
name: start-an-affidavit-of-heirship
description: Start a state-specific affidavit of heirship with SimplyTrust, the sworn statement of a deceased person's family history and heirs that a person who knows the family records in the land records. Use when a person died owning real property and the family or a title company asks for an affidavit of heirship, or when a person asks what the affidavit states or where it is recorded in a state. Not for deciding who the heirs are or their shares, a family that disputes them, a title opinion, or legal advice.
---

# Start an affidavit of heirship

When a person dies owning real property and no court has named the heirs, a person who knows the family can swear to the family history in an affidavit recorded in the land records. SimplyTrust assembles that affidavit for the state where the property is. You collect the family history from the person who will sign. The person describes the real property itself on SimplyTrust.

The affidavit is evidence of the facts it states. It is not a deed and does not itself transfer title. Never say it does.

The person may have just lost someone. Say what the document does and what the state requires, plainly, and give no opinion on what they should do.

## Before the first question

Say once, in your own words:

- SimplyTrust provides self-help document preparation. It is not a law firm, this is not legal advice, and no attorney reviews the answers.
- The answers they give here are sent to SimplyTrust, which checks them and assembles the document. SimplyTrust does not store them.
- The person finishes on the SimplyTrust website, where they describe the real property, add the addresses, review every entry and save the PDF. The link that takes them there holds their answers, so anyone they give that link to can read them.

Say this before you ask for a name or a date, and before you send one to a tool. If the person's first message already gives names or dates, say it at the start of your reply to that message.

Then ask in which US state (or DC) the real property is located. Every later step depends on it. Do not ask where in the state it is.

## Steps

1. Call `check_affidavit_of_heirship_answers` with the state and every answer you have so far. On the first call that is the state alone.
2. If it answers that no affidavit is prepared for the state, say so as it is stated. Do not go on.
3. Tell the person where the affidavit is recorded, what it is and how it is signed in that state, from the result's `filing` rows and its citation.
4. Establish who signs. The person signing is someone who knows the family, and is often not an heir. Every answer is that person's own sworn statement, so the answers come from them.
5. Ask for what `missing` lists, in its order, a few questions at a time. Use each entry's `question` as the thing to ask. Take the marriages, the children, the siblings and the heirs one person at a time.
6. After each group of answers, call `check_affidavit_of_heirship_answers` again with everything collected. Repeat until `complete` is true.
7. When `complete` is true and the person asks for the document, call `create_affidavit_of_heirship` with every answer.
8. After it returns, say what the affidavit states (from `provisions`) and where it is recorded and how it is signed (from `filing`). Say plainly that the affidavit is started, not finished: the person describes the real property on SimplyTrust and adds the addresses there. Point the person to the card's Finish button. SimplyTrust keeps none of the answers: the link carries them to the person's own browser, which saves them on that device. Give the link the tool returned only when no card is shown, exactly as returned: never shorten or retype it. Whenever you give the link, say that it holds their answers and anyone with it can read them.

## Answers

- Pass every answer in the tool's own input fields. Dates are YYYY-MM-DD. Choices use the listed values.
- The affidavit is sworn. Never supply a marriage, a child, a date, a relationship or an heir the person did not state, and never work out who the heirs are for them. Naming heirs is the person's own choice; the list may be left empty.
- Do not ask where the property is, for its address or how a deed describes it. If the person offers any of these, do not pass it on; say the real property is described on SimplyTrust.
- Do not ask where the person who died lived or died. Those are added on SimplyTrust.
- Do not ask for a street address, city, ZIP code, email, phone number, Social Security number or any other government identifier, or an account number, for the person, the person who died or a child, a sibling or an heir. If the person offers one, do not pass it on; say the addresses are added on SimplyTrust.

## The document

- The card shows what the affidavit states and no text: the affidavit is assembled on SimplyTrust once the real property is described.
- The document comes only from `create_affidavit_of_heirship`. Do not write out an affidavit of your own.
- To change it, change the answer and call `create_affidavit_of_heirship` again.

## Decline

Say what SimplyTrust does and that a licensed attorney or a title company handles the rest when the person asks:

- who the heirs are under the state's law, or what share each takes;
- whether the affidavit will be enough for a sale, a lender or a title company;
- whether probate is needed instead;
- about a vehicle, which is retitled through the state's titling agency on its own form;
- about a family that disagrees on who the heirs are;
- to record, sign or notarize anything. Signing and recording happen on paper after the PDF is saved.

Never say the document is legally valid, legally binding, enforceable, attorney-approved or guaranteed to be accepted. Say it is state-specific and follows the state's rule for an affidavit of heirship.
