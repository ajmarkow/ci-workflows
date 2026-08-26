# ci-workflows

Reusable GitHub Actions workflows shared across my repos.

This repo is **public** by necessity. GitHub resolves a reusable workflow using
the *caller's* token, so a public repo cannot call a reusable workflow that
lives in a private one. These workflows were originally in the private
`ajmarkow/utilities`, which worked for the private config repos but failed at
parse time from public `nix-components`:

```
failed to parse workflow: error parsing called workflow
"ajmarkow/utilities/.github/workflows/telegram-notify.yml@main"
: workflow was not found
```

Nothing here is sensitive. Secrets are always passed in by the caller.

## `telegram-notify.yml`

Sends a Telegram message with a success/failure GIF.

```yaml
notify:
  needs: build
  if: always()
  uses: ajmarkow/ci-workflows/.github/workflows/telegram-notify.yml@main
  with:
    status: ${{ needs.build.result }}
  secrets:
    TELEGRAM_TOKEN: ${{ secrets.INFISICAL_AJ_ALERTS_TELEGRAM_TOKEN }}
    TELEGRAM_CHAT_ID: ${{ secrets.INFISICAL_TELEGRAM_CHAT_ID }}
```

`status` takes `needs.<job>.result`. With a matrix, that aggregates — it is
`success` only when every leg passed.

Both secrets are required. If either is empty the job fails early and names the
cause, rather than emitting a bare `Can't add secret mask for empty string`
annotation and failing further down.

### Callers

- `nix-components` — `.github/workflows/check.yml`
- `nix-mac` — `.github/workflows/check.yml`
- `nix-pixelbook` — `.github/workflows/check.yml`
- `nix-server` — `.github/workflows/deploy.yml`
