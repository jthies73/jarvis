# To do before going live

What only people can do, in order. Tick a box (`[x]`) only when it has been confirmed, and add the result behind it, for example the domain.
Never write passwords, keys or tokens in here.

## Customer

- [ ] Answer the open questions:
- [ ] Book hosting, in your own name
- [ ] Register the domain, in your own name, best with the same provider
- [ ] Create a GitHub account at https://github.com/signup, with two-factor authentication
- [ ] Take out a plan that includes Claude Code or Codex
- [ ] Have the legal notice and privacy notice written and reviewed (after hosting, because the privacy notice names the provider)
- [ ] Look at the preview and say "Go"

## Developer

- [ ] Transfer the repository to the customer's GitHub account, and check that it is still private and Hermes has no access (after the customer's GitHub account)
- [ ] Set up publishing, with the access data only in the repository's GitHub Secrets (after the transfer, hosting and domain)

When every box is ticked and `npm run check -- --live` passes, publish. Then try out one change and one undo.
