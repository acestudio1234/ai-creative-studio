# Launch a task-first AI creative studio

<!-- adc-guide-date=2026-12-19 -->

A homepage full of model names makes newcomers assemble their own workflow. This guide adapts [Ace Data Cloud’s article on building a branded creative studio](https://platform.acedata.cloud/blog/turn-ai-tools-into-your-own-creative-studio?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_creative_studio_readme_source_blog) into a setup and acceptance test for one audience and one task. The example is a small newsletter team that needs a reviewed article draft and a matching illustration.

## 1. Configure one journey on the system-assigned address

**Prerequisites:** a Studio subsite you can administer, a non-admin test account, and a browser with a private window. If you want a custom hostname, you also need access to its DNS settings. The command-line check below uses `curl` and makes only unauthenticated page requests.

Start on the system-assigned address. Set the site name, logo, favicon, and customer-support entry. In the homepage scenario settings, put one task above the model catalog:

| Setting | Example |
| --- | --- |
| Scenario name | Create a newsletter article and illustration |
| Description | Draft a short story, review it, then create a matching hero image. |
| Recommended tools | One enabled writing tool and one enabled image tool |
| Display order | Put this scenario first; hide unrelated capabilities if they distract from the task. |

Hiding a capability controls what the site displays; it is not an API authorization rule. Before sharing the site, inspect the displayed prices for both recommended tools. Individual service pricing overrides the site-wide markup. A markup of `0` means no markup, not free usage.

### Example brief and manual acceptance test

Use this fictional brief: **Write a 150-word newsletter item introducing a community seed swap. Use a welcoming tone. Mark the date and venue as TBD instead of inventing details.** For the matching image: **Make a landscape editorial illustration of labeled seed packets on a community table. Use soft green and cream tones; do not generate readable text.**

1. Open a private window. From the homepage, locate the scenario without searching for a model name. Its description should tell you what you will produce.
2. Open the scenario and find both recommended tools. Confirm that each tool’s price and the support link are easy to find. Stop before submitting either prompt for a no-cost walkthrough.
3. Sign in with a non-admin account. Check that the login flow sends you back to the intended Studio site. Refresh the scenario page and repeat the navigation on a mobile viewport.
4. If you later authorize a live test, check the quoted cost first. Review the draft for unsupported details, check that the illustration matches the brief, and reconcile the delivered assets with the usage record. The example prompts are inputs, not verified outputs.

**Expected result:** a visitor can reach the writing and image tools from the named scenario, see prices before submitting, and find help without using an admin session.

## 2. Add a custom domain and check it without generating anything

In the Studio domain settings, enter your full hostname and copy the CNAME target shown for your site into your DNS provider. Do not copy a target from another site or from an example. DNS resolution and HTTPS certificate issuance are separate checks. Start with the system-assigned address if you need to isolate a failure.

Replace `studio.example.com` and `/your-scenario-path` with the actual hostname and path you opened in the browser. Run this against a site you administer:

```sh
export STUDIO_HOST='studio.example.com'
export STUDIO_PATH='/your-scenario-path'

for path in / "$STUDIO_PATH"; do
  curl -q --silent --show-error --fail --location --max-redirs 5 \
    --max-time 15 --proto '=https' --proto-redir '=https' \
    --output /dev/null --write-out '%{http_code} %{url_effective}\n' \
    "https://${STUDIO_HOST}${path}" || exit 1
done
```

For public pages, expect `200` and a final URL on your intended hostname and route. A `200` from a login page or a fallback homepage does not prove that the scenario route works. If a route requires sign-in, verify it in the non-admin browser session instead. This command checks reachability with normal certificate validation; it does not check page content, branding, or login return behavior. A custom hostname is a branded entry point, not an independent deployment: the underlying account, balance, and services still use the platform.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| System address works, custom hostname does not | Compare the DNS record with the target shown in Studio. If DNS is correct but TLS still fails, check certificate status separately; do not bypass certificate validation. |
| The homepage opens but a saved scenario URL fails on refresh | Reopen the scenario from the homepage in a private window and compare the final URL. Check whether the route requires sign-in. |
| Sign-in returns to the wrong site | Record the hostname where login started and the URL it returned to. Check the enabled login method and redirect configuration. |
| A recommended tool is missing, or its price differs from the catalog | Verify the current subsite, tool visibility, and service-specific override before changing the site-wide markup. |
| A live generation times out or appears to charge without delivering | Inspect the original task and usage record before submitting again. For support, provide the timestamp, expected behavior, and a shareable request ID if available. Omit credentials and payment details. |

Change one setting at a time and rerun the failing check. Do not treat an admin save confirmation as a customer-facing launch check.

## Sources

- Ace Data Cloud — [Run AI tools as your own creative studio](https://platform.acedata.cloud/blog/turn-ai-tools-into-your-own-creative-studio?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_creative_studio_readme_source_blog)
- Ace Data Cloud — [Launch and Troubleshooting](https://platform.acedata.cloud/documents/earning-whitelabel-unbrand?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_creative_studio_readme_docs)
