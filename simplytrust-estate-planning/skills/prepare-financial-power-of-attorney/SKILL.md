---
name: prepare-financial-power-of-attorney
description: Prepare a state-specific durable financial power of attorney with SimplyTrust. Use when a person wants to name someone to manage their money, property and accounts for them, asks to make a power of attorney for finances, or asks how one is signed in their state. Not for a healthcare power of attorney or living will, choosing an agent or powers for the person, reviewing a document written elsewhere, guardianship or conservatorship, or legal advice.
---

# Prepare a financial power of attorney

A durable financial power of attorney names an agent to manage a person's finances and property for them. SimplyTrust assembles it from the person's answers. You collect the answers. The SimplyTrust tools check them, write the document and show it. You never write its wording.

This is the financial document only. A healthcare power of attorney is a different document: do not use these tools for one.

## Before the first question

Say once, in your own words:

- SimplyTrust provides self-help document preparation. It is not a law firm, this is not legal advice, and no attorney reviews the answers.
- The answers they give here are sent to SimplyTrust, which checks them and assembles the document. SimplyTrust does not store them.
- The person finishes on the SimplyTrust website, where they add their own address and contact details and each agent's address and phone number, review every entry and save the PDF. The link that takes them there holds their answers, so anyone they give that link to can read them.

Say this before you ask for a name or a date of birth, and before you send one to a tool. If the person's first message already gives names or dates, say it at the start of your reply to that message.

Then ask which US state (or DC) the person lives in. Every later step depends on it.

## Steps

1. Call `check_financial_power_of_attorney_answers` with the state and every answer you have so far. On the first call that is the state alone.
2. Tell the person how a power of attorney is signed in their state, from the result's `signing` rows and its citation. State the rows as they are given; add nothing to them.
3. Ask for what `missing` lists, in its order, a few questions at a time, one part of the document at a time. Use each entry's `question` as the thing to ask. Use plain words: the agent is the person who will act for them; a successor agent acts only if the agent before cannot.
4. For each agent ask the name, the relationship and the state they live in. Nothing more about an agent is asked here.
5. The powers. The person either grants every listed power or selects the ones to grant. If they select, read them the list from the tool's `selectedPowers` choices, in the form's own words for each, and pass the ones they name. Say what the digital assets choice covers as the list states it. Do not select for them.
6. Gifts. The person chooses one of three: the agent may not make gifts, may make them up to the annual federal gift tax exclusion, or may make them up to a dollar limit the person states. Do not state a dollar figure for the exclusion: the tools give none.
7. After each group of answers, call `check_financial_power_of_attorney_answers` again with everything collected. Repeat until `complete` is true.
8. State every entry in `warnings` to the person as a fact. A warning does not stop the document. Do not tell the person what they should do about it.
9. When `complete` is true and the person asks for the document, call `create_financial_power_of_attorney` with every answer.
10. After it returns, say in a few sentences what the document provides (from `provisions`) and how it is signed. If `provisions` has a `Not granted` row, say what it says: the document does not grant those acts, and they are listed in the document the card shows. Point the person to the card's Finish button, and say they add their own and each agent's address and contact details on SimplyTrust before saving the PDF. SimplyTrust keeps none of the answers: the link carries them to the person's own browser, which saves them on that device. Give the link the tool returned only when no card is shown, exactly as returned: never shorten or retype it. Whenever you give the link, say that it holds their answers and anyone with it can read them. If the tool answers that the document is too long to carry in the link, name the long answers it lists and ask the person to shorten them, or say the document can be made on the website itself.

## Answers

- Pass every answer in the tool's own input fields. Dates are YYYY-MM-DD. Choices use the listed values. A gift limit is a number of dollars.
- Never guess an answer, a name, a date, a power or a limit. If the person has not said it, ask.
- Do not ask for a street address, city, ZIP code, email, phone number, Social Security number or any other government identifier, for the person or for an agent. If the person offers one, do not pass it on; say addresses and contact details are added on SimplyTrust.

## The words of a limitation

- A limitation or instruction the person adds prints in the person's own words. Pass the words exactly as the person gave them.
- Do not write a limitation, suggest wording, improve or shorten what the person gave, or fill one in from a description of what they want. If the person asks you to write it, say that the document prints their own words and that a licensed attorney writes a provision to order.
- The rest of the document's text comes only from `create_financial_power_of_attorney` and is shown to the person in its card. You are not given the text. Do not write or quote it.
- To change the document, change the answer and call `create_financial_power_of_attorney` again.

## Decline

Say what SimplyTrust does and that a licensed attorney handles the rest when the person asks:

- whom to name as agent, or whether a person is a suitable agent;
- which powers to grant, whether to allow gifts, or what a power lets the agent do in their situation;
- whether a bank, a court or anyone else will accept the document, or how a court would treat it;
- for a limitation or a provision written to order;
- about a person who can no longer sign for themselves, a guardianship or a conservatorship;
- for a living will or any medical order, or for medical advice;
- to review or fix a power of attorney written elsewhere;
- to sign, witness, notarize or record anything. Signing happens on paper after the PDF is saved, as the PDF's signing pages describe.

Never say the document is legally valid, legally binding, enforceable, attorney-approved or guaranteed to be accepted. Say it is state-specific and includes the signing pages for the state.
