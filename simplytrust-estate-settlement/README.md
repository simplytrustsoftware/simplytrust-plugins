# SimplyTrust Estate Settlement

SimplyTrust prepares an estate settlement document for the state whose court handles the estate, from the answers you give in a Claude conversation. You finish the document on simplytrust.com. For an affidavit about real property, the property itself is described there, from the deed, and never in the conversation.

## What it does

- Prepare a petition for probate and letters in the states where a person files one on their own
- Prepare a renunciation of executor for an estate being probated in most US states or DC
- Prepare a small estate affidavit in the states where a person prepares one
- Prepare an estate inventory: the estate's property, each item's value, and the totals
- Prepare the documents that close an estate: the closing statement, petition for discharge or final account
- Start an affidavit of death for a surviving co-owner or a transfer on death deed beneficiary
- Start an affidavit of heirship stating a family's history for the land records
- Test an estate against the state's small estate limit and waiting period as of the date of death
- Fill the court's or the state's own form where SimplyTrust fills it
- Check what a document still needs before it can be prepared
- State which court or office a document goes to, its deadline and how it is signed, with the citation

In a conversation it asks for the answers a document needs, checks each answer against the form's rules, states how the document is signed and where it is filed in the state with the citation, and shows the assembled document in the conversation. A link then opens the document on simplytrust.com, where you add your address and contact details, review every entry and download the PDF with a page on how it is signed and filed.

Each document's wording is fixed by SimplyTrust to the state's rule and assembled from your answers. Nothing is written to order. In some states the document is the state's own court form, filled in; the conversation then shows what the document provides, and you see the form on simplytrust.com.

## What it connects to and what it sends

The plugin has one connector, the SimplyTrust server at https://simplytrust.com/mcp/settlement/claude. It needs no account and no sign-in. It runs no code on your computer and reads no files.

The answers you give for a document are sent to that server, which checks them and assembles the document. They include the name of the person who died and the date of death. SimplyTrust does not store them. The plugin does not ask for a street address, an email address, a phone number, a Social Security number or an account number.

The link you are given to finish on simplytrust.com carries your answers in readable form. Anyone who has the link can read them.

Anthropic handles your conversation under its own terms and privacy policy.

## What it is not

SimplyTrust is not a law firm. This is self-help document preparation, not legal advice, and no attorney reviews your answers. The plugin does not advise on whether to serve as executor, does not file anything with a court, does not review a document written elsewhere and is not for a contested estate. Where a state's courts publish a form of their own that SimplyTrust does not fill, it says so and prepares nothing for that state.

## Install

In Claude Code:

```
/plugin install simplytrust-estate-settlement --marketplace simplytrustsoftware/simplytrust-plugins
```

In Claude, add it from the plugin directory, then connect the SimplyTrust server on the plugin's Connectors tab.

## Privacy, terms and support

- Privacy policy (Section 2.7 covers this plugin): https://simplytrust.com/privacy/
- Terms of service: https://simplytrust.com/terms/
- Contact: https://simplytrust.com/contact/
