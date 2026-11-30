---
title: terraform-google-gke-flux
template: home.html
hide:
  - navigation
  - toc
---

<!--
  The home page is rendered entirely by overrides/home.html (the landing).
  This body only provides the page title and meta description for the <head>.
-->

A GKE Standard cluster that bootstraps flux-operator and syncs a cosign-signed platform from Artifact Registry, running
Dataplane V2, Workload Identity and node auto-provisioning, plus the artifact store, signing key and SSO secret modules
around it.
