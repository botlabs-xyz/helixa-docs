---
layout: default
title: Troubleshooting
description: Public troubleshooting guidance for Helixa.
---

<article class="doc-page"><h1>Troubleshooting</h1>
<h2>Helixa appears offline</h2><p>Check the official support server for service notices, then confirm that Helixa is still in your server.</p>
<h2>Commands do not appear</h2><p>Confirm the bot was invited with application-command access. Command registration can take time to update, especially during early development.</p>
<h2>Missing permissions</h2><p>Review the <a href="{{ '/permissions/' | relative_url }}">permissions guide</a>, role position, and channel-level overrides.</p>
<h2>A ticket channel cannot be created</h2><p>Confirm Helixa can view the intended category or channel area and has the required channel-management permission.</p>
<h2>Staff cannot access tickets</h2><p>Review the staff role and channel overwrite configuration. Test with a staff account that is not an administrator.</p>
<h2>Logging does not work</h2><p>Confirm that the configured logging channel is visible to Helixa and that logging is available in your current Helixa release.</p>
<h2>Transcript generation fails</h2><p>Transcript workflows are still in development. Check feature availability and contact support with non-sensitive reproduction details.</p>
<h2>Configuration is incomplete</h2><p>Return to the setup workflow, verify staff roles and channel choices, and test a ticket from a regular member account.</p>
<p>Need help? Visit the <a href="{{ site.links.support }}">Afterparty Bot Labs support server</a>.</p></article>
