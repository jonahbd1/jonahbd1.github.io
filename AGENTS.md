# Public website

Public GitHub Pages website sources. This repository is a deployment target,
not the authority for candidate facts, CV content, or publication metadata.

Do not add private profile files, CV sources, or rendered CV PDFs to this public
repository.

## Runtime

The current website is static and requires no Python project runtime. Keep any
future build instructions repository-local rather than referring to an absolute
path on one machine.

The publications list is fetched from INSPIRE in the browser. Edit the static
fallback inside `<ul id="publications">` only to keep it in step with INSPIRE.
Talks mirror the CV in the private applications repository; update them from
the CV rather than from other sources.
