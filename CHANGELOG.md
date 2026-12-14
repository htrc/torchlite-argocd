# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- This CHANGELOG file.
- Kubernetes manifest files for running EF-API in the production instance. [#72](https://github.com/htrc/torchlite-app/issues/72)
- Credentials for mutual TLS with registry to all torchlite-backend deployments to support direct communication when getting worksets. [#125](https://github.com/htrc/torchlite-backend/issues/125)
- Google Analytics ID to production [#156](https://github.com/htrc/torchlite-frontend/issues/156)
- Add cron job for setting up mongodb backup in all TORCHLITE instances. [#33](https://github.com/htrc/torchlite-argocd/issues/33)
- Redis manifest files (Helm chart values) for all instances. [#55](https://github.com/htrc/torchlite-argocd/issues/33)
- MongoDB community operator Helm values. [#63](https://github.com/htrc/torchlite-argocd/issues/63)
- Sharded MongoDB instance manifest files (Helm chart values). [#64](https://github.com/htrc/torchlite-argocd/issues/64)
- torchlite-prod MongoDB Community Operator manifests and ArgoCD Application. [#68](https://github.com/htrc/torchlite-argocd/issues/68)
- Dashboard MongoDBCommunity manifests and ArgoCD Applications for all instances. [#69](https://github.com/htrc/torchlite-argocd/issues/69)

### Changed
- Pin sharded MongoDB image repository to `bitnamilegacy/mongodb-sharded` so pulls succeed after Bitnami catalog removal. [#73](https://github.com/htrc/torchlite-argocd/issues/73)
- Make the Helm MongoDB Community Operator the sole reconciler for Dashboard MongoDB (dev/stage/prod); retire the torchlite-prod operator Argo Application; pin operator helper image versions; retain `torchlite-mongodb-operator-prod/` manifests for rollback. [#71](https://github.com/htrc/torchlite-argocd/issues/71)
- Backend cache expiration time in the development instance to 3600 seconds (1 hour). [#7](https://github.com/htrc/torchlite-argocd/issues/7)
- Kubernetes manifest files for running TORCHLITE backend and frontend applications in the production instance. [#73](https://github.com/htrc/torchlite-app/issues/73)
- Update TORCHLITE backend production config to include Redis details and to use main branch and tag. [#25](https://github.com/htrc/torchlite-app/issues/25)
- Update Torchlite frontend and EF API production configurations to use the latest main branch and commit SHA. [#29](https://github.com/htrc/torchlite-app/issues/29)

### Fixed
- Align Dashboard MongoDBCommunity passwordSecretRef in dev and stage to existing mongodb-admin-* Secrets (match prod). [#70](https://github.com/htrc/torchlite-argocd/issues/70)
- TORCHLITE EF API branch name/sha in the production instance. [#16](https://github.com/htrc/torchlite-argocd/issues/16)
- TORCHLITE Frontend branch name/sha in the production instance. [#19](https://github.com/htrc/torchlite-argocd/issues/19)
- Redis hostname on TORCHLITE Frontend deployment in the production instance. [#26](https://github.com/htrc/torchlite-argocd/issues/19)
- TORCHLITE EF API branch name/sha in the production deployment.yaml. [#50](https://github.com/htrc/torchlite-argocd/issues/50)
