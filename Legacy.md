Leftover from the old Home page:


# TODOs:

- [ ] Define list of important [[Features|docs/Features]]
- [ ] List [[Data Sources|docs/Data-Sources]] required for project and how to extract/use data
- [ ] Write [[Project Proposal|docs/Project-Proposal]]
- [ ] Decide on [[Tech Stack|docs/Tech-Stack]] that we want to use


# Renovate

Outdated components are one major source of vulnerabilities in modern applications.
OWASP Top 10 2021 include this topic as risk number 6 - https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/

In order to help you keep your software up to date we have integrated Renovate bot. This bot will create merge requests with updates to your used libraries.
If you want to use it in your project, please create an issue asking for the activation of renovate-bot and assign it to @heimo.stranner.

# GitLab CI

You can use GitLab-CI to test your project. You can find more information and examples to get started on [CI](https://reset.inso.tuwien.ac.at/repo/pub/instructions/-/wikis/CI).


# Kubernetes integration

Continuous Delivery (ADVANCED variant) using Kubernetes is configured for your project.
You can find more information at [k8s](https://reset.inso.tuwien.ac.at/repo/pub/instructions/-/wikis/k8s-ADVANCED).

Your k8s namespace is 24ws-ase-pr-qse-08