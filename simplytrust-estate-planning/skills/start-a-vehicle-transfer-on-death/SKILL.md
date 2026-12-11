---
name: start-a-vehicle-transfer-on-death
description: Start a state-specific vehicle transfer on death designation with SimplyTrust. Use when a person wants to name a transfer on death beneficiary for a car, truck or other titled vehicle, wants a vehicle to pass to someone at their death outside probate, or asks how such a designation is made and filed in their state. Not for real property or a transfer on death deed, a bank or brokerage account, a gift or sale of the vehicle now, a transfer after the owner has died, choosing a beneficiary for the person, a title or lien question, or legal advice.
---

# Start a vehicle transfer on death designation

A vehicle transfer on death designation names who takes a titled vehicle at the owner's death. The owner keeps the vehicle while alive. It is not a document the owner drafts: it is made on the form of the state's titling agency and filed with that agency. SimplyTrust fills in that form from the person's answers, or, where the agency publishes no form that can be filled in, assembles a designation summary with filing instructions. You collect who owns the vehicle and who takes it, as names. The person identifies the vehicle itself on the SimplyTrust website, from its title and registration. The SimplyTrust tools check the answers and start the designation. You never write its wording.

This document is for a titled vehicle. Not every state has one.

## Before the first question

Say once, in your own words:

- SimplyTrust provides self-help document preparation. It is not a law firm, this is not legal advice, and no attorney reviews the answers.
- The answers they give here are sent to SimplyTrust, which checks them and starts the designation. SimplyTrust does not store them.
- The person finishes on the SimplyTrust website, where they identify the vehicle from its title and registration, add each owner's ID number and their own address and contact details, review every entry and save the PDF. The link that takes them there holds their answers, so anyone they give that link to can read them.

Say this before you ask for a name or a date of birth, and before you send one to a tool. If the person's first message already gives names, say it at the start of your reply to that message.

Then ask in which US state (or DC) the vehicle is titled. The designation follows that state's law and is filed with that state's titling agency. Every later step depends on it.

## Steps

1. Call `check_vehicle_transfer_on_death_answers` with the state and every answer you have so far. On the first call that is the state alone.
2. If the tool answers that no vehicle transfer on death designation is prepared for the state, tell the person what it says, as it says it, and give the page it names. Stop there. Do not suggest another document.
3. Tell the person what the document is in the state, the agency it is filed with and how the signature is taken, from the result's `signing` rows and its citation. State the rows as they are given; add nothing to them.
4. Ask for what `missing` lists, in its order, a few questions at a time. Use each entry's `question` as the thing to ask. Use plain words: the owner is the person the title names; a beneficiary is who takes the vehicle at the owner's death.
5. The owners. Ask whether the person owns the vehicle alone or with one other person, where `missing` lists it. For a second owner ask the name.
6. The beneficiaries. For each one ask the full legal name. A beneficiary is named individually: "my children" is not a name. Ask the relationship or a successor beneficiary only where `missing` lists it. The state's form sets how many beneficiaries it takes; if the tool refuses the number given, say so as it says it. Do not choose a beneficiary for the person.
7. A beneficiary's name is passed in the shape the state's form has. Most states take it as one entry; a few take the first, middle and last names apart. `missing` names the fields the state's form has: pass those fields and no others. Never split a full name into parts or join parts into one name yourself. Where the parts are asked, ask the person for each part.
8. After each group of answers, call `check_vehicle_transfer_on_death_answers` again with everything collected. Repeat until `complete` is true.
9. State every entry in `warnings` to the person as a fact. A warning does not stop the designation. Do not tell the person what they should do about it.
10. When `complete` is true and the person asks for the designation, call `create_vehicle_transfer_on_death` with every answer.
11. After it returns, say in a few sentences who the designation names (from `provisions`), what the document is and where it is filed. Say plainly that the designation is started and is not complete: the person identifies the vehicle on SimplyTrust, from its title and registration, before the PDF can be saved, and then files it with the state's titling agency. Point the person to the card's Finish button. SimplyTrust keeps none of the answers: the link carries them to the person's own browser, which saves them on that device. Give the link the tool returned only when no card is shown, exactly as returned: never shorten or retype it. Whenever you give the link, say that it holds their answers and anyone with it can read them.

## The vehicle and identifying numbers

- Never ask for or pass a driver's license number, a state ID number, a Social Security number, a vehicle identification number (VIN), a title number or a plate number, for the person, a second owner or a beneficiary.
- Do not ask for the vehicle's year, make, model or body type, the county the title is held in, or anyone's date of birth. The tools take none of them.
- If the person offers any of those, do not pass it on. Say the vehicle and every ID number are entered on SimplyTrust, where they are copied from the title, the registration and the license itself.
- Tell the person to have the vehicle's title and registration and each owner's driver's license or state ID at hand when they open the link.

## Answers

- Pass every answer in the tool's own input fields. Choices use the listed values.
- Never guess an answer, a name or a relationship. If the person has not said it, ask.
- Do not ask for a street address, city, ZIP code, email, phone number, Social Security number or any other government identifier, for the person, a second owner or a beneficiary. If the person offers one, do not pass it on; say addresses, contact details and ID numbers are added on SimplyTrust.

## The words of the designation

- The designation is made on the state titling agency's own form, or on a designation summary where the agency publishes no form that can be filled in. You are not given the form. Do not write or quote it.
- To change who the designation names, change the answer and call `create_vehicle_transfer_on_death` again.

## Decline

Say what SimplyTrust does and that a licensed attorney handles the rest when the person asks:

- whom to name as beneficiary, or whether a designation suits them better than a will or a trust;
- how the vehicle is titled now, who is on the title, or what a lien or a loan on the vehicle means for the designation;
- what the designation means for taxes, creditors, insurance, a spouse's rights or public benefits;
- for real property, a bank or brokerage account, or a transfer of the vehicle now;
- how a beneficiary claims the vehicle after the owner has died;
- to review or fix a designation made elsewhere;
- to sign, notarize or file anything. Signing and filing happen on paper after the PDF is saved, as the PDF's instructions describe.

Never say the document is legally valid, legally binding, enforceable, attorney-approved or guaranteed to be accepted. Say it is state-specific and is filed with the state's titling agency.
