## Summary

<what changed and why>

## Scope

<affected images or scripts, and risk>

## Testing

<tests run and evidence, for example image build output or ShellSpec results>

## Linked Work

<DTSRE ticket link>

## Base Image Update

<!-- Complete this section if the PR changes an upstream FROM version or digest in images/*/Dockerfile, otherwise delete it. Repeat the fields for each image track updated. See docs/CONTRIBUTING.md for the full process. -->

Base image updates require approval from a `@sky-uk/dt-sre` code owner.

- Image track: <for example node-24>
- Upstream image version: <for example node:24.22.3-alpine>
- Upstream image digest: <sha256:...>
- Upstream publication timestamp (UTC): <for example 2026-11-11T23:39:38Z>
- 48-hour threshold (UTC): <publication timestamp + 48 hours, for example 2026-11-13T23:39:38Z>
- Publication evidence: <link, screenshot or command output showing when the upstream image was published>

- [ ] The upstream image has been available for at least 48 hours: the threshold above had passed when this PR was raised for review (leave unticked only if the Emergency Override below is completed)
- [ ] The pinned image resolves through `registry.cloud.sky/docker.io`, and the digest matches the upstream digest above

### Emergency Override

<!-- Complete this only if an urgent security update cannot wait for the 48-hour threshold, otherwise delete it. Do not edit or remove this after approval, so the override stays visible in the PR history. -->

- Reason for override: <the vulnerability or incident being addressed, with links, and why waiting 48 hours is not acceptable>
- Override approver: <@github-handle of the `@sky-uk/dt-sre` member approving the override, who is not the PR author>

- [ ] The override approver has approved this PR with a review comment that explicitly approves the override

## Checklist

- [ ] Documentation updated (if required)
- [ ] ShellSpec coverage added for any `scripts/` changes
- [ ] CODEOWNERS updated (if ownership changed)
