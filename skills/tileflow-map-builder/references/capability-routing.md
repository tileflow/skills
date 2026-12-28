# Capability routing

Use the guide for the task. For status or evidence, read the matching entry in
[the release manifest](https://tileflow.dev/docs-manifest.json). Keep capability lists there.

1. Match the request against `capabilities[].userIntents` and `environments`, then read the pages in
   `locations.markdown`.
2. Use `maturity`:
   - `current`: documented for this release. Check the environment and access separately.
   - `experimental`: usable; tell the user it may change.
   - `planned` or `unsupported`: not available in this release.
3. Use `implementationMode`:
   - `native`: Tileflow directly owns the path.
   - `composite`: follow only the documented Tileflow-plus-application recipe.
   - `external`: name the separately owned service; do not imply Tileflow supplies it.
   - `manual`: tell the user about the required human step.
   - `unavailable`: not an implementation path.
4. Treat `evidenceGap` as what remains unproven, and tell the user if it affects the request.

If the guide and release evidence disagree, report the discrepancy. Installed types and
a local check can confirm an SDK call. Neither a published package nor a guide proves that
a hosted feature is available to this team. Keep an existing integration when its replacement
is unverified. Complete independent local work where possible.

Examples: prefer snippets classified `executable-verified`. Treat `syntax-checked` and
`copyable-unverified` as starting points that you must run. `illustrative` snippets are not
instructions.

Select the environment deliberately. Keep browser code free of server credentials, and distinguish a
trusted-server capability from an unauthenticated browser request.
