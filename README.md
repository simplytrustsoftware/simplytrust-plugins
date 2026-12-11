# SimplyTrust Plugins for Claude

Two plugins that prepare a document for your state from the answers you give in a Claude conversation. You finish each document on simplytrust.com. Both are free and need no account.

- [SimplyTrust Estate Planning](simplytrust-estate-planning/): a last will, a codicil, a pour-over will, a financial or healthcare power of attorney, a HIPAA release, a living will, a transfer on death deed, a Lady Bird deed and a vehicle transfer on death designation.
- [SimplyTrust Estate Settlement](simplytrust-estate-settlement/): a petition for probate, a renunciation of executor, a small estate affidavit, an estate inventory, a notice to creditors, estate closing documents, and affidavits of death and heirship.

## Install

In Claude Code:

```
/plugin install simplytrust-estate-planning --marketplace simplytrustsoftware/simplytrust-plugins
/plugin install simplytrust-estate-settlement --marketplace simplytrustsoftware/simplytrust-plugins
```

## What a plugin holds

Each folder holds the plugin's manifest, one skill per document and the address of the SimplyTrust server it connects to. The server needs no sign-in, runs no code on your computer and reads no files. What it is sent and what is kept is documented at https://simplytrust.com/plugins/ and in Section 2.7 of the privacy policy, https://simplytrust.com/privacy/.

SimplyTrust is not a law firm. This is self-help document preparation, not legal advice.

## Support

https://simplytrust.com/contact/

## License

MIT. See [LICENSE](LICENSE).
