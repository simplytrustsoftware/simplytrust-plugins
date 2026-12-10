# SimplyTrust Estate Planning

SimplyTrust prepares an estate planning document for your state from the answers you give in a Claude conversation. You finish the document on simplytrust.com.

## What it does

- Prepare a last will and testament for any US state or DC
- Prepare a codicil that changes a will you have already signed
- Prepare a pour-over will that leaves your estate to your living trust
- Prepare a durable financial power of attorney that names your agent
- Prepare a healthcare power of attorney that names your agent and records your treatment wishes
- Start a transfer on death deed that names who takes your real property at your death
- Check what a document still needs before it can be prepared
- State how each document is signed in your state, with the citation

In a conversation it asks for the answers a document needs, checks each answer against the form's rules, states how the document is signed in your state (witnesses, notary, minimum age) with the citation, and shows the assembled document in the conversation. A link then opens the document on simplytrust.com, where you add your address and contact details, review every entry and download the PDF with the signing pages for your state.

Each document's wording is fixed by SimplyTrust and assembled from your answers. Nothing is written to order.

## What it connects to and what it sends

The plugin has one connector, the SimplyTrust server at https://simplytrust.com/mcp/planning/claude. It needs no account and no sign-in. It runs no code on your computer and reads no files.

The answers you give for a document are sent to that server, which checks them and assembles the document. SimplyTrust does not store them. The plugin does not ask for a street address, an email address, a phone number or any person's government identifier. Where a will names a charity, it can carry the charity's EIN if you give or confirm one; SimplyTrust prints it as given and does not check it.

The link you are given to finish on simplytrust.com carries your answers in readable form. Anyone who has the link can read them.

A healthcare power of attorney records health care wishes: your choices about life-sustaining treatment, mental health treatment and organ donation, and who may see your medical records. Before any of those questions the plugin tells you that those answers are sent to SimplyTrust, are not stored and travel in the finishing link, and asks whether you agree. It asks nothing about your health, your diagnoses or your care, gives no medical advice, and does not prepare a living will or a medical order.

Anthropic handles your conversation under its own terms and privacy policy.

## What it is not

SimplyTrust is not a law firm. This is self-help document preparation, not legal advice, and no attorney reviews your answers. The plugin does not create or review a trust, does not review a document written elsewhere and is not for a contested estate.

## Install

In Claude Code:

```
/plugin install simplytrust-estate-planning --marketplace simplytrustsoftware/simplytrust-plugins
```

In Claude, add it from the plugin directory, then connect the SimplyTrust server on the plugin's Connectors tab.

## Privacy, terms and support

- Privacy policy (Section 2.7 covers this plugin): https://simplytrust.com/privacy/
- Terms of service: https://simplytrust.com/terms/
- Contact: https://simplytrust.com/contact/
