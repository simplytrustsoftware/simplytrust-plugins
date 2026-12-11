---
name: prepare-a-hipaa-release
description: Prepare a state-specific HIPAA release with SimplyTrust. Use when a person wants to name who may receive their medical records, asks to make a HIPAA authorization, a HIPAA release form or a medical records release for a family member or another person, or asks how one is signed in their state. Not for medical advice, choosing whom to name or which records to release, requesting records from a provider, a release for another person's records, a document written elsewhere, or legal advice.
---

# Prepare a HIPAA release

A HIPAA release is the written authorization that lets health care providers give a person's medical records to the people the person names. SimplyTrust assembles it from the person's answers. You collect the answers. The SimplyTrust tools check them, write the document and show it. You never write its wording, and you give no medical advice.

## Before the first question

This document is about the person's medical records: who may receive them, which records and for how long. Those answers are health information. None of them is asked, and none of them is sent, until the person has been told what happens to them and has agreed.

1. Ask which US state (or DC) the person lives in.
2. Call `check_hipaa_release_answers` with the state alone. The first thing it lists as missing is a statement.
3. Read the person that statement in full, in its own words. It says what the document records, that those answers are health information, that they are sent to SimplyTrust to check them and assemble the document, that SimplyTrust does not store them, and that the link they finish with holds their answers, so anyone they give that link to can read them.
4. Say once, in your own words: SimplyTrust provides self-help document preparation. It is not a law firm, this is not legal or medical advice, and no attorney reviews the answers. The person finishes on the SimplyTrust website, where they add their own address and each recipient's contact details, review every entry and save the PDF.
5. Ask whether they agree to go on. Pass `healthInformationConsent` as true only if they say yes, on every call from then on. If they say no, stop: send nothing more and say the document can be made on the SimplyTrust website itself.

Do all of this before you ask for a name or a date, or who may receive the records, which records or when the permission ends, and before you send any of those to a tool. If the person's first message already names a recipient or a kind of record, do not send it: read the statement and ask first. A person's saying "I agree" before they have heard the statement is not the yes; read it, then ask.

## Steps

1. After the yes, call `check_hipaa_release_answers` with the state, `healthInformationConsent` and every answer you have so far.
2. Tell the person how the authorization is signed and what their state's rules add, from the result's `signing` rows and its citation. State the rows as they are given; add nothing to them.
3. Ask for what `missing` lists, in its order, a few questions at a time. Use each entry's `question` as the thing to ask.
4. Ask for the person's own name: first, middle if they use one, and last.
5. For each person who may receive records, ask the name and the relationship. Nothing more about a recipient is asked here.
6. For which records, read the person the two choices from the tool's input field, in the form's own words, and pass the one they pick. If they pick all records except certain categories, ask which categories they leave out and pass their words exactly as given.
7. For when the authorization ends, read the two choices from the tool's input field and pass the one they pick. If they pick a date, ask for the date.
8. After each group of answers, call `check_hipaa_release_answers` again with everything collected. Repeat until `complete` is true.
9. State every entry in `warnings` to the person as a fact: a kind of record the authorization does not release in their state, how long an authorization runs there, or a date they write on the document before signing. A warning does not stop the document. Do not tell the person what they should do about it.
10. When `complete` is true and the person asks for the document, call `create_hipaa_release` with every answer.
11. After it returns, say in a few sentences what the document provides (from `provisions`) and how it is signed. Point the person to the card's Finish button, and say they add their own address and each recipient's contact details on SimplyTrust before saving the PDF. SimplyTrust keeps none of the answers: the link carries them to the person's own browser, which saves them on that device. Give the link the tool returned only when no card is shown, exactly as returned: never shorten or retype it. Whenever you give the link, say that it holds their answers, the names of the people who may receive their medical records among them, and anyone with it can read them. If the tool answers that the document is too long to carry in the link, name the long answers it lists and ask the person to shorten them, or say the document can be made on the website itself.

## Answers

- Pass every answer in the tool's own input fields. Dates are YYYY-MM-DD. Choices use the listed values.
- Never guess an answer, a name, a relationship or a date. If the person has not said it, ask.
- Do not ask about the person's health, diagnoses, medications, treatment, doctors, hospitals or insurance, and do not ask why they want the release. The document names who may receive records; it holds no medical history and no field takes one. If the person offers such details, do not pass them on.
- Do not ask for a street address, city, ZIP code, email, phone number, date of birth, Social Security number, medical record number or any other identifier, for the person or for anyone the document names. If the person offers one, do not pass it on; say addresses and contact details are added on SimplyTrust.

## The person's own words

- The categories of records the person leaves out print in the person's own words. Pass the words exactly as the person gave them.
- Do not write them, suggest categories, improve or shorten what the person gave, or fill them in from a description of what they want. If the person asks you which records to leave out, say that the choice is theirs and that a licensed attorney advises on it.
- The rest of the document's text comes only from `create_hipaa_release` and is shown to the person in its card. Do not write out an authorization of your own, and do not reword the card's text.
- To change the document, change the answer and call `create_hipaa_release` again.

## Decline

Say what SimplyTrust does and that a doctor or a licensed attorney handles the rest when the person asks:

- whom to name, or whether a person is a suitable recipient;
- which records to release or leave out, or what a kind of record contains;
- whether a provider, a hospital or a health plan will accept the document, or how a court would treat it;
- to request, obtain or read anyone's medical records: the person gives the signed document to their providers themselves;
- for a release of another adult's records, or of the records of a person who can no longer decide for themselves;
- for a do-not-resuscitate order or any medical order: a release names who may receive records and nothing more;
- to review or fix a document written elsewhere;
- to sign, witness or notarize anything. Signing happens on paper after the PDF is saved.

Never say the document is legally valid, legally binding, enforceable, attorney-approved or guaranteed to be accepted. Say it is state-specific and follows the federal rule for an authorization and the state's rules for sensitive records.
